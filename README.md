# authenticating-proxy

An agent skill that generates two paired components: a small async **REST proxy** (FastAPI) that holds real upstream credentials, intended to run within a Docker container, and a matching **Agent skill** that calls the proxy using revocable, scoped bearer tokens.

The goal is to allow agent harness, OpenClaw in particular, to be able to call both self-hosted and Cloud APIs without the harness having access to the target API's access token / login details. A secondary benefit is that it allows only a subset of the target API to be exposed to the agent harness. This allows an API with only simple, coarse ACLs to be used by the agent in a strictly read only manner (by only exposing the read functionality via the proxy).

The proxy is protected by its own access tokens which can be revoked without needing to revoke the target API's authentication details.

## AI Use

This skills was developed using Gemini and Claude, with human direction and review.

## Architecture & Credential Boundaries

The proxy servers are generated as FastAPI / uvicorn Python scripts. The access tokens for the calling agents are held in a `tokens.toml` file. Information about the target service (including the URL, access tokens / login details, etc) are held in a `.env` file. The `authenticating-proxy` skill will generate `tokens.example.toml` and `.env.example` files that can be copied and populated.

Note that the proxy job has functionality built in to generate new client tokens, so it's not necessary to manually populate `tokens.toml`. However the `.env` file will need to be manually populated.

To allow agents to use the proxy, a standard agent skill is also generated. This consists of a typical `SKILL.md` and command line Python tool that contains the necessary logic to call the proxy (including authenticating with it). The `SKILL.md` prompts the agent to use the command line tool, and how to use it.

The `authenticating-proxy` skill will create an `.env.example` file with `PROXY_URL` and `PROXY_TOKEN` parameters that will need to be populated.

All proxies / skills generated with the `authenticating-proxy` skill will have `README.md` files generate containing full instructions on their use.

### Overview of the architecture

```mermaid
flowchart TD
    ClientAgentHarness@{shape: stadium, label: "Client Agent Harness\n(e.g. OpenClaw)"}

    subgraph SkillZone ["Proxy Skill (standard agent skill plus Python CLI)"]
        Skill@{shape: doc, label: "Agent Skill (SKILL.md)"}
        SkillCLI@{shape: rectangle, label: "Python Skill CLI"}
        ClientEnv@{shape: doc, label: "skill .env file\n(PROXY_URL + PROXY_TOKEN)"}
        Skill --> SkillCLI
        SkillCLI --- ClientEnv
    end

    subgraph ProxyDocker ["Authenticating Proxy Docker container"]
      Proxy@{shape: rectangle, label: "Proxy server\n(FastAPI + uvicorn)"}
      Tokens@{shape: doc, label: "tokens.toml (calling client auth tokens)"}
      TargetEnv@{shape: doc, label: "target service .env file\n(target URL, access token, etc)"}
      Proxy --- Tokens
      Proxy --- TargetEnv
    end
    Service@{shape: stadium, label: "Target Service (Self-hosted app or Cloud API)"}

    ClientAgentHarness --> Skill
    SkillCLI -->|"Authorization: Bearer proxy-token"| Proxy
    Proxy -->|"Real credentials / cached session"| Service
```

## Request & Session Flow

```mermaid
sequenceDiagram
    participant C as Calling Client (OpenClaw)
    participant P as Authenticating Proxy
    participant U as Endpoint Server

    Note over P,U: Startup (or first request if upstream was down)
    P->>U: Login with upstream credentials (.env)
    U-->>P: Session / JWT (cached in memory)

    Note over C,U: Client API Call
    C->>P: GET /v1/items/42 (Bearer proxy-token)
    P->>P: Hash token, constant-time match in tokens.toml, check scope
    P->>P: Validate fixed route & typed ID
    P->>U: Upstream request (cached session, auto-renews on expiry/401)
    U-->>P: Upstream response
    P-->>C: Reshaped JSON (403->404, 5xx->generic 502, no secrets)
```

## Who Holds What

| Component | Credentials Held | Storage | Exposure |
| :--- | :--- | :--- | :--- |
| **Calling Client** (e.g. OpenClaw) | Revocable proxy bearer token | `skills/<name>/.env` | Cannot see upstream creds; scoped (`read` / `write`) |
| **Authenticating Proxy** | Upstream password / API key + token hashes | Proxy `.env` (`SecretStr`) + `tokens.toml` (SHA-256) | Terminates proxy tokens; manages upstream session |
| **Endpoint Server** | Real user/service account | Upstream service | Only ever contacted by the proxy |

## Generated Output

Running this skill produces:

1. **`<name>_proxy/`** — Async Python 3.12+ FastAPI service (`serve`, `gen-token` CLI), Docker setup, and `MockTransport`-based pytest suite.
2. **`skills/<skill-name>/`** — Matching OpenClaw `SKILL.md` and zero-dependency Python stdlib CLI reading `<NAME>_PROXY_URL` and `<NAME>_PROXY_TOKEN` from its local `.env`.

See [SKILL.md](SKILL.md) for the full specification and checklist.
