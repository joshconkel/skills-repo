# Example Output (Yourdon-DeMarco notation)

Given a simple web app (public API, internal worker, Postgres, Redis cache, Stripe integration):

```mermaid
flowchart TD
    User[End User]
    Stripe[Stripe API<br/>third-party*]

    subgraph DMZ["DMZ / Edge"]
        GW((0<br/>API Gateway))
    end

    subgraph App["Internal App Tier"]
        API((1.0<br/>Handle Order))
        Worker((2.0<br/>Process Payment))
    end

    subgraph Data["Data Tier"]
        DB[[D1 Orders/Users]]
        Cache[[D2 Session Cache]]
    end

    User -->|"[AUTH] HTTPS request"| GW
    GW -->|"[AUTH] authenticated request"| API
    API -.-|"[AUTH] session token"| Cache
    API -->|"[PII] order data"| DB
    API -->|"[PAYMENT] payment job"| Worker
    Worker ==>|"[SECRET][PAYMENT] charge request + card token"| Stripe
    Worker -->|"[FINDING] payment status"| DB

    classDef api fill:#4a9eff,stroke:#1e5a99,color:#000
    classDef service fill:#4ade80,stroke:#1e8f4a,color:#000
    classDef database fill:#fbbf24,stroke:#a86f00,color:#000
    class GW api;
    class API,Worker service;
    class DB,Cache,Stripe database;

    %% Trust boundary crossings of note:
    %% User -> GW: public internet to DMZ
    %% Worker -> Stripe: internal to third-party, carries payment token (checks: ownership, network, auth)
```

Notes on this example:
- Processes are numbered circles: `0` reserved for a context-level process if this were the top diagram; `1.0`/`2.0` at this level, since this is already a Level 1 decomposition.
- Data stores are `D1`, `D2` in order of first appearance, rendered as open-ended rectangles (via the `.store` CSS class) in the interactive HTML output — the `[[...]]` double-bracket syntax is the closest plain-Mermaid approximation.
- `Stripe*` carries the duplication mark since, in a fuller diagram, it might also appear near a refunds process elsewhere — the `*` signals "same entity, drawn twice to avoid a long crossing line," per Yourdon-DeMarco convention.

## Assumptions made
- Assumed Redis is only used for session cache based on import name `session_store`; verify no PII is cached there.
- Assumed Stripe is called only from the payment process, not directly from the API gateway — verify no client-side Stripe calls bypass this.

## Items for reviewer to verify
- Confirm API Gateway enforces auth before requests reach the order-handling process (vs. the process doing its own auth).
- Confirm whether the payment process has direct DB write access or goes through the order process only.
