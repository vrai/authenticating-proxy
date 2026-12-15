---
name: authenticating-proxy
description: Builds a small async REST proxy that stands in front of a third-party service (a self-hosted app or a cloud API), holds that service's credentials, and gives callers their own revocable bearer tokens instead. Also builds the matching OpenClaw skill so agents can call the proxy. Use when the user wants agents or scripts to reach a service without ever seeing its real password, API key or session token, e.g. "make an authenticating proxy for X".
---

# Authenticating proxy + OpenClaw skill

You will build two things:

1. **A proxy**: a Python project that logs in to an upstream service with
   credentials only it holds. It exposes a small REST API protected by its own
   bearer tokens.
2. **An OpenClaw skill**: a `SKILL.md` and a standard-library Python script
   that let agents call the proxy. The skill reads the proxy URL and token
   from a `.env` file in the skill's own folder.

## Requirements

Every proxy built with this skill must meet all of these. Treat them as a
checklist.

### Security

1. **Never expose upstream credentials.** Callers must never receive or be
   able to obtain the upstream password, API key, master token, session token
   or JWT. That covers response bodies, error messages, headers and logs.
2. **Use the proxy's own token mechanism.**
   - Tokens are random (`secrets.token_urlsafe(32)`) and sent as
     `Authorization: Bearer <token>`.
   - Only their SHA-256 hashes are stored, in a TOML file (`tokens.toml`).
     Each entry has a unique `name`, a `sha256` and a list of `scopes`.
   - Compare hashes with `hmac.compare_digest`, checking every entry so that
     timing doesn't reveal which one matched.
   - A `gen-token` CLI command prints the bare raw token on its own line to
     stderr and the `[[tokens]]` TOML block (with a leading `\n`, TOML-escaped
     `name` via `json.dumps`, and deduplicated `scopes`) to stdout, so
     `>> tokens.toml` appends safely even without a trailing newline. Reject
     blank `--name` or invalid `--scopes` cleanly via `sys.exit(...)`.
   - To revoke a token, delete its block and restart the proxy.
   - An upstream token must never work as a proxy token. Write a test for it.
3. **Scopes:** use `read` and, only if the proxy writes, `write` (plus a
   narrow extra scope such as `collections` only when a distinct risk boundary
   warrants it). A read-only proxy keeps the `scopes` field, with `read` as
   its only value, so all token files share one format.
4. **Allowlist, don't forward.**
   - Every route maps to a fixed upstream path chosen in code. Never build an
     upstream URL from caller-supplied path segments, and never offer a
     generic pass-through.
   - Validate IDs with a strict type (a UUID, an int or a regex `Path`
     pattern) so values like `../users` can't reach the upstream. Also
     allowlist filter/sort/enum query parameters (`StrEnum`/`Literal`/regex)
     rather than forwarding arbitrary strings.
   - When an upstream endpoint is polymorphic or the upstream key has broad
     or admin rights (e.g. `DELETE /Items/{id}`), verify the target's type
     and visibility before mutating (404 otherwise). Also verify parent/target
     IDs exist on nested reads and before writes (404 otherwise).
   - **Sanitize only what leaks:** if the upstream exposes host filesystem
     paths, download/tracking hashes, or internal image/URL fields, strip them
     and use key allowlists on nested free-form dicts (e.g. `history.data`,
     `command.body`) rather than relying only on a flat denylist. Otherwise
     pass safe upstream objects through as-is.
   - If free-text fields may contain URLs with passkeys, scrub any RFC 3986
     scheme down to `scheme://host/…` with `try/except ValueError` around
     `urlsplit`.
   - Leave out user accounts, admin, sharing, billing and credential
     endpoints unless the user explicitly asks for them.
5. **Read-only means read-only.** If the proxy is read-only, it sends no
   upstream request other than `GET` and the login call (or allowlisted
   read-only RPC methods for JSON-RPC-over-POST upstreams), and any other
   method from callers gets 405. Test both.
6. **Don't leak upstream errors.**
   - Upstream 404 becomes 404.
   - Upstream 403 for objects owned by someone else also becomes 404, so the
     proxy doesn't reveal that the object exists.
   - Unreachable upstream, upstream 5xx, invalid JSON, or a wrong top-level
     JSON type becomes 502 with a fixed, generic message. Never include
     upstream response bodies.
   - Coerce JSON `null` to `[]` only where the upstream uses `null` for empty
     lists.
   - Use fixed/sanitized messages for 400/422 and 409 too. Where an upstream
     signals conflicts or validation errors with `400`, map duplicates to
     `ConflictError` (409) and validation rejections to 422.
7. **Logs:** log one line per request with the method, path, status and
   **token name**, never the token. Never log credentials. Quiet chatty
   client loggers (`httpx`, `httpcore`, and `urllib3` for sync SDKs) to
   `WARNING` unless running in debug mode.

### Stack

8. **Async Python 3.12+ with canonical libraries only:**
   - FastAPI for the app.
   - uvicorn as the server.
   - pydantic-settings for configuration.
   - httpx (`AsyncClient`) for upstream HTTP.
   - pytest for tests.
   - The standard library (`tomllib`, `hashlib`, `hmac`, `secrets`,
     `argparse`) for everything else.

   If the upstream only has a synchronous SDK, run each call with
   `asyncio.to_thread` while holding one `asyncio.Lock`. If caching state to
   disk, write atomically (`tempfile.mkstemp` in the same directory,
   `os.chmod(..., 0o600)`, `os.replace`), fall back to a full sync if the
   cache is corrupt, and sync *before* rendering mutation responses. Add other
   dependencies only when there's no reasonable alternative, and say why.
9. **REST API:**
   - Versioned under `/v1`, with JSON responses.
   - `GET /healthz` needs no token.
   - Interactive docs at `/docs` come free from FastAPI. Give routes `tags`,
     `summary`, stable `operation_id`s and Pydantic `response_model`s (e.g. a
     `Page` model for paginated lists).
   - Reshape upstream responses only where it helps callers. When using
     `{items, total, page, next_page}`, apply it consistently across list
     endpoints (unpaginated lists use `page: 1, next_page: null`), rewrite
     upstream links to proxy paths and drop JSON-LD `@context`. Otherwise
     pass objects through as-is.
10. **Upstream sessions:**
    - Log in at startup. Rejected credentials are fatal. An unreachable
      upstream only logs a warning, and the proxy logs in on the first
      request (upstream containers often start later).
    - **Expiring sessions/JWTs:** cache the token, renew before expiry (from
      an explicit expiry field like `expiresAt` or a JWT's `exp`, with a
      margin), and on upstream `401` renew once and retry.
    - **Static API keys:** verify once at startup; on `401` clear cached
      state/user ID and raise `UpstreamError` rather than retrying.
    - **Locking & late failures:** serialise logins/verifications with a lock
      using double-checked locking (re-check readiness inside the lock, and
      verify the cached token/session hasn't already changed before renewing
      on `401`/`409`). Subclass `LoginRejectedError` from `UpstreamError` (or
      catch it on lazy request-time login) so late rejections return 502, not
      500.

### Running and packaging

11. **Runnable from the command line with uv.** The CLI is
    `<name>-proxy serve [--host] [--port] [--log-level]` and
    `<name>-proxy gen-token --name NAME [--scopes read,write]`, using
    `argparse`. `--scopes` is comma-separated (default `"read"`);
    `--log-level` defaults to `"info"` (`debug`, `info`, `warning`, `error`)
    and configures `logging.basicConfig(..., format="%(asctime)s %(levelname)s %(name)s: %(message)s")`.
    Defer `uvicorn`/`create_app` imports inside `_serve` so `gen-token` and
    `--help` stay fast, and catch `LoginRejectedError`, `TokenConfigError`,
    and `ValidationError` in `_serve` to exit 1 without a traceback.
12. **Configuration comes from env vars or `.env`.**
    - Upstream settings (`<SERVICE>_URL` as `AnyHttpUrl`, `<SERVICE>_USERNAME`,
      `<SERVICE>_PASSWORD` / `_API_KEY`, `<SERVICE>_VERIFY_TLS`). Keep required
      upstream settings without empty defaults (`min_length=1` where needed),
      and normalize empty/whitespace optional `SecretStr` values to `None`.
    - `TOKENS_FILE`, `UPSTREAM_TIMEOUT`, `HOST` (default `127.0.0.1`) and
      `PORT` (default `8000`).
    - Hold secrets in `SecretStr`. Ship a commented `.env.example` and a
      commented-out `tokens.example.toml` template (showing the `[[tokens]]`
      format and scopes without registering a live or invalid hash).
13. **Docker:**
    - The `Dockerfile` only builds the image: `python:3.12-slim`, uv copied
      from `ghcr.io/astral-sh/uv`, `ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy UV_NO_DEV=1`,
      `uv sync --locked --no-install-project` (with `pyproject.toml`, `uv.lock`,
      `README.md`) then `COPY src ./src` and `uv sync --locked`, a non-root
      user (`useradd --system --uid 10001`), `ENV PATH="/app/.venv/bin:$PATH"`,
      and `CMD ["<name>-proxy", "serve"]`.
    - `docker-compose.yml` runs it with `restart: unless-stopped`, uses
      `env_file: .env`, forces `HOST=0.0.0.0`, `PORT=8000` and
      `TOKENS_FILE=/app/tokens.toml` inside the container, and publishes
      `"${HOST:-127.0.0.1}:${PORT:-8000}:8000"`.
    - It bind-mounts `./tokens.toml` read-only and adds a named volume (e.g.
      `/data`, `chown`ed to the non-root user in `Dockerfile`, with
      `STATE_FILE=/data/...` in `docker-compose.yml`) only if the proxy keeps
      state.
    - `.dockerignore` excludes `.venv`, `.env`, `.env.*`, `tokens.toml`,
      `.git`, `skills`, and `tests`.

### Repository

14. **Secrets never reach git.** `.gitignore` must cover `.env`, `.env.*`
    (with `!.env.example`), `tokens.toml`, `*.pem`, `*.key` and any state or
    cache files that hold upstream data. Unanchored patterns also cover the
    skill's `.env`. Before every commit, run `git status --short --ignored`
    and grep the staged diff for credential-like strings.
15. **Make agent authorship clear.**
    - The README ends with an "Authorship" section saying an AI coding
      agent wrote the project at the owner's direction. Don't claim the
      owner reviewed it unless they said so.
    - Every commit message says the same, and ends with the attribution
      trailer the harness provides.
    - Commit the proxy and the skill separately. Commit only when asked.

## Process

1. **Research the upstream API before writing code.** Read its API docs. If
   the source is public, clone it shallowly into the scratchpad and read the
   route and auth definitions. Work out:
   - the auth flow and token lifetime;
   - the base path, response format and pagination style;
   - which resources and relations exist;
   - how it treats objects the account can't see.

   Don't guess endpoint paths, query parameter names, or login/pagination
   payload shapes—ground both the client and the fake upstream used in tests
   in the upstream's real docs, OpenAPI schema, or source code.
2. **Settle the scope with the user** if it's unclear: read-only or
   read/write, and which resources. Default to read-only and to the user's
   own content, excluding admin and account endpoints.
3. **Build the proxy** with the layout below, then run its tests.
4. **Smoke-test the CLI:** run `gen-token`, then `serve` against an
   unreachable upstream. Check that `/healthz` returns 200, a valid token
   gets 502 and no token gets 401.
5. **Build the image** with `docker build`. If Docker isn't available to
   you, say so plainly instead of claiming it works.
6. **Build the skill**, then exercise every command against the real proxy
   app with the fake upstream injected and served by uvicorn on a spare
   port. Cover `.env` loading and the error paths too.
7. **Report:**
   - what was verified, and against what (fake or real upstream);
   - what wasn't verified;
   - any limits callers should know about.

## Proxy layout

```
<repo-dir>/                 # package & CLI stay <service>_proxy / <service>-proxy (even if dir is <service>_readonly_proxy)
├── pyproject.toml          # uv_build backend; [project.scripts] <service>-proxy = "<service>_proxy.cli:main"
├── uv.lock  .python-version (3.12)
├── README.md               # setup, config, skill setup, startup/rotation, chmod 600, API, status codes, Docker, tests, Authorship
├── .env.example  tokens.example.toml  .gitignore  .dockerignore
├── Dockerfile  docker-compose.yml
├── src/<service>_proxy/
│   ├── __init__.py
│   ├── auth.py             # token loading, hashing, matching, FastAPI dependencies (below)
│   ├── config.py           # Settings(BaseSettings) + lru_cached get_settings()
│   ├── <service>_client.py # upstream session, login/renewal, NotFoundError/UpstreamError/LoginRejectedError
│   ├── routes.py or routes/  # fixed /v1 routes, auth dependency on the router
│   ├── (schemas.py / resources.py)  # response models, reshaping helpers, resource allowlist
│   ├── main.py             # create_app(settings=None, *, client=None, tokens=None)
│   └── cli.py              # serve + gen-token
├── tests/                  # conftest.py with a fake upstream, test_auth.py, test_<feature>.py
└── skills/<skill-name>/    # the OpenClaw skill (below)
```

### `auth.py`

Reuse this module unchanged across proxies. Drop `WRITE` and `RequireWrite`
for read-only proxies.

```python
import hashlib, hmac, secrets, tomllib
from dataclasses import dataclass
from enum import StrEnum
from pathlib import Path
from typing import Annotated
from fastapi import Depends, HTTPException, Request, status
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer

class Scope(StrEnum):
    READ = "read"
    WRITE = "write"

@dataclass(frozen=True)
class TokenEntry:
    name: str
    sha256: str
    scopes: frozenset[Scope]

class TokenConfigError(ValueError): ...

def hash_token(token: str) -> str: return hashlib.sha256(token.encode()).hexdigest()
def generate_token() -> str: return secrets.token_urlsafe(32)

def load_tokens(path: Path) -> list[TokenEntry]:
    # Parse [[tokens]] entries. Raise TokenConfigError for: a missing file or
    # OSError/TOMLDecodeError, invalid types, missing/blank name, empty or
    # unknown scopes, a digest that isn't 64 lowercase hex characters, or a
    # duplicate name.
    ...

def match_token(entries: list[TokenEntry], token: str) -> TokenEntry | None:
    digest, found = hash_token(token), None
    for entry in entries:  # check every entry, for constant timing
        if hmac.compare_digest(entry.sha256, digest):
            found = entry
    return found

_bearer = HTTPBearer(auto_error=False)

def authenticate(request: Request, credentials: Annotated[HTTPAuthorizationCredentials | None, Depends(_bearer)]) -> TokenEntry:
    entry = match_token(request.app.state.tokens, credentials.credentials) if credentials else None
    if entry is None:
        raise HTTPException(401, "Invalid or missing bearer token", headers={"WWW-Authenticate": "Bearer"})
    request.state.token_name = entry.name  # for the request log
    return entry

def require_scope(scope: Scope):
    def dependency(entry: Annotated[TokenEntry, Depends(authenticate)]) -> TokenEntry:
        if scope not in entry.scopes:
            raise HTTPException(status.HTTP_403_FORBIDDEN, f"Token lacks the '{scope}' scope")
        return entry
    return Depends(dependency)

RequireRead = require_scope(Scope.READ)
RequireWrite = require_scope(Scope.WRITE)
```

### `main.py`

- `create_app()` takes optional `client` and `tokens` arguments so tests can
  inject them.
- **Lifespan:**
  - When `client is None`, load settings, load tokens (warning if empty),
    build the upstream client, run startup login/verification (requirement 10),
    and close the client on shutdown.
  - When `client is not None`, skip `get_settings()`, startup login, and
    shutdown close (defaulting `tokens` to `[]` if omitted) so tests calling
    `TestClient(create_app(client=..., tokens=...))` send zero upstream
    requests until a route is called. Test startup `LoginRejectedError` and
    unreachable-startup recovery directly via the client's startup login
    method or helper.
- **Exception handlers:** `NotFoundError` returns 404 `{"detail": "Not found"}`.
  `ConflictError` returns 409 (only include if the proxy has 409 conflicts).
  `UpstreamError` returns 502 with a fixed generic message.
- **`/healthz`:** returns `{"status": "ok"}` with `tags=["health"]`.
- **Middleware:** an HTTP middleware logs
  `"%s %s -> %d [token=%s]"` using `getattr(request.state, "token_name", "-")`.
- **`cli.py serve`:** calls `uvicorn.run(create_app(settings), ...,
  access_log=False)`, because the middleware already logs requests.

### Upstream client

- Use one `httpx.AsyncClient` with `base_url=url.rstrip("/") + "/"` (using
  relative upstream paths without a leading `/` so reverse-proxy subpaths are
  preserved), `follow_redirects=False` (so credentials never leak on redirects),
  `timeout`, `verify` and an optional `transport` argument; tests inject
  `httpx.MockTransport` there.
- Expose narrow methods, such as `get(path, params)` and narrow typed write
  methods (not generic `post`/`delete`). Handle empty `200`/`202` bodies
  cleanly (`{}`). A read-only proxy should have no method that sends anything
  but `GET` and the login.
- Convert `httpx.HTTPError` and unexpected status codes into
  `UpstreamError`, logging only the exception type or status code.

### Routes

Use one `APIRouter` per scope (`dependencies=[RequireRead]`, `[RequireWrite]`,
etc.) so auth cannot be forgotten on a route. When several resources share the
same shape, generate the routes in a loop from a declarative allowlist (e.g. a
`RESOURCES` mapping). Each resource then gets a list route, a get route and a
route per relation, all with fixed paths and typed IDs. When resources differ
a lot, write explicit route modules. Request bodies for writes use pydantic
models with `extra="forbid"`.

### Tests

Use a fake upstream: `httpx.MockTransport` with a small handler class, or the
upstream SDK run offline with its network calls stubbed. Never use real
credentials or the network. Use `fastapi.testclient.TestClient` on
`create_app(client=..., tokens=...)`. Cover at least:

- **Auth:**
  - `/healthz` needs no token.
  - A missing or bad token gets 401 with a `WWW-Authenticate` header, and
    nothing is sent upstream.
  - A token without the needed scope gets 403 (test both `read`-only on
    write routes and `write`-only on `GET` routes; for read-only proxies,
    test an in-memory `TokenEntry(..., frozenset())`).
  - An upstream token (including upstream-style headers/params like
    `X-Api-Key`, `Token ...`, `?apikey=`) is rejected as a proxy token.
  - `load_tokens` accepts valid entries and rejects bad digests, unknown or
    empty scopes, blank/duplicate names, and missing/malformed TOML files.
- **Allowlist:**
  - Unlisted resources and relations get 404.
  - Malformed IDs and disallowed query/enum values get 422.
  - Unsupported HTTP methods get 405 (for both read-only and read/write).
  - None of these send anything upstream.
- **Upstream session:**
  - The token is cached across requests and concurrent logins are serialized.
  - It's renewed before expiry, and again after an upstream 401.
  - A rejected login raises `LoginRejectedError` (fatal at startup, 502 on
    lazy first-request login), and unreachable startup recovers on first request.
- **Errors & logs:**
  - Upstream 403 becomes 404.
  - Upstream 5xx, `ConnectError`, and invalid JSON become 502, with no upstream
    detail in the body.
  - Credentials never appear in any response or log (`caplog` checks
    `[token=<name>]` and absence of tokens/secrets).
- **Reshaping & subpaths:** pagination maps correctly, links are rewritten,
  `base_url` subpaths are preserved, and both response formats are handled
  if the upstream has more than one.
- **OpenAPI:** the schema lists only the expected methods.
- **CLI & skill E2E:** persist automated tests (e.g. `tests/test_skill_e2e.py`)
  for `gen-token`/`serve`, loading `skills/<name>/.env` from disk (and
  env-var precedence), and every skill subcommand against live `uvicorn`
  with the fake upstream.

## OpenClaw skill layout

```
skills/<skill-name>/
├── SKILL.md
├── .env.example        # <NAME>_PROXY_URL=http://127.0.0.1:8000 and an empty <NAME>_PROXY_TOKEN=
└── scripts/<name>.py   # executable, python3 3.7+, standard library only
```

### The script

- `from __future__ import annotations`. Only `argparse`, `json`, `os`,
  `sys`, `urllib.request`, `urllib.parse`, `urllib.error` and `pathlib`.
- `ENV_PATH = Path(__file__).resolve().parent.parent / ".env"`. A minimal
  `load_dotenv` that ignores comments and blank lines, strips matching outer
  quote pairs, and uses `os.environ.setdefault`, so real env vars win.
- One `request()` helper with `timeout=TIMEOUT_SECONDS` (e.g. `60`) on
  `urlopen`:
  - Fails with a message naming the missing variable and `ENV_PATH` if the URL
    or token is unset.
  - Sends the bearer token, handles `204 No Content` cleanly, and parses JSON
    (catching `JSONDecodeError` via `fail()`).
  - On `HTTPError`, extracts JSON `detail` (falling back to `f"HTTP {exc.code}"`,
    never raw HTML/text) and calls `fail(detail, code)`.
  - On `(urllib.error.URLError, TimeoutError)`, calls `fail("Cannot reach ...",
    None)`.
- `fail()` prints `{"error": ..., "status": ...}` to stderr and exits 1.
  Success prints indented JSON to stdout, using `ensure_ascii=False`.
- **Subcommands:** one per user-meaningful operation, plus `health`, which
  sends no token. Use `argparse` `choices` for enumerations, and validate
  IDs and relations locally via `fail(..., None)` (JSON stderr, exit 1) so
  mistakes fail before any request.
- **Booleans:** take `true`/`false` through a `bool_arg` type.
- **Paging:** where it helps, add `--all` with a `--max-pages` cap and return
  `{"items": ..., "total": ..., "truncated": ...}` (preserving list-level
  summary fields like `total_price` if present).
- **Search:** if the upstream has none, add a client-side `find` that scans
  pages (optionally `--within RESOURCE ID RELATION`, matching only against
  an allowlist of text fields—never IDs/IRIs/timestamps), returning
  `{"items": ..., "scanned": <items_scanned>, "truncated": ...}`.

### The skill's SKILL.md

- **Frontmatter:** `name`, plus a `description` that says what it does and
  lists concrete user phrasings that should trigger it.
- **Intro:** names the proxy, says the skill only ever holds a revocable
  proxy token and says whether it's read-only.
- **Credentials:**
  - Lists the two variables, and says the skill's `.env` is gitignored and
    env vars take precedence.
  - Never print, log or echo the token, and never write either value into a
    tracked file.
  - If a value is missing, ask the user; don't guess.
- **How to invoke:** a bash block with one example per subcommand (using
  relative `python3 scripts/<name>.py ...`), then notes on filters, paging,
  the domain's vocabulary (what nests in what, where details live) and IDs.
  IDs always come from earlier output and are never invented; if a name
  matches several objects, ask which one.
- **Output:** example JSON shapes, the stderr error shape and what each
  status code means (including `403` and `null` for unreachable), and say
  which errors are worth one retry (502).
- **Safety:**
  - Which actions are harmless, which explicit user-requested single writes can
    proceed directly, and which need confirmation (deletes, overwrites,
    archiving, bulk/ambiguous edits).
  - What the skill deliberately can't do.
  - A privacy note if the data is personal.

## Final checks

- `uv run pytest` passes.
- The `gen-token` and `serve` smoke test behaves as in step 4.
- Every skill command works against the proxy with the fake upstream,
  including `.env` loading and the 401 and 404 paths.
- `git check-ignore -v .env tokens.toml skills/<skill-name>/.env` shows all
  three ignored.
- No real credentials appear in any tracked file.
- The README covers setup, configuration, OpenClaw skill setup, startup
  credential-check/rotation behavior, `chmod 600 .env` (for admin keys),
  the API, status codes, Docker, tests and authorship.
