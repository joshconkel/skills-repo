# Diagram Legend Convention

Every generated diagram should use this same convention so reviewers across the org can scan any diagram the same way, without re-learning notation each time. Include the legend block (below) at the top of every generated diagram.

## Node shape → role (Yourdon-DeMarco notation)

This skill follows classic Yourdon-DeMarco DFD notation, not the generic flowchart shapes used in earlier drafts of this skill. Yourdon-DeMarco is one of the two standard DFD notations (the other, Gane-Sarson, uses rounded rectangles for processes instead) — its hallmark is the **circle/bubble for processes**, which is what distinguishes a Yourdon-DeMarco diagram at a glance.

| Element | Shape | Mermaid syntax | Notes |
|---|---|---|---|
| External entity | Square-cornered rectangle | `[Name]` | Source or sink outside the system boundary. Same entity appearing more than once in a diagram (to avoid crossing lines) should carry a duplication mark — append `*` to the label, e.g. `[Payment Gateway*]`. |
| Process | Circle / bubble | `((N.0 Name))` | Numbered hierarchically: `0` for the single process on a context diagram, `1.0`, `2.0`, `3.0`... at level 1, `1.1`, `1.2`... when a level-1 process is decomposed further. Put the number on its own line above the name: `((1.0<br/>Validate Order))`. |
| Data store | Open-ended rectangle (two horizontal lines, open sides) | `[[D1 Name]]` in plain Mermaid text (closest built-in shape); when producing the interactive HTML output, apply the `.store` CSS override in `references/interactive-html-output.md` to render the authentic open-sided look | Labeled `D1`, `D2`, `D3`... in the order first introduced, per Yourdon-DeMarco convention. |
| Data flow | Directed arrow | `-->` etc. (see edge styles below) | Always labeled with the data/document name, never left blank. |

Processes are the one place this notation diverges hardest from the generic flowchart look this skill used previously — every process must be a circle, numbered, not a rectangle. Keep numbering consistent across a decomposition: if `2.0 Authorize Payment` is later broken into a Level 2 diagram, its children are `2.1`, `2.2`, `2.3`, not a fresh top-level sequence.

**Trust boundaries are a security-specific overlay, not part of standard Yourdon-DeMarco notation.** Classic DFDs don't have a built-in boundary concept — this skill adds `subgraph Name["..."]` groupings on top of the notation specifically for threat-modeling purposes, per `trust-boundaries.md`. Keep this addition visually distinct (a labeled dashed-border cluster) so it doesn't get confused with a native DFD element by someone trained on classic notation.


## Edge style → mechanism of transfer

The mechanism matters for threat modeling because interception/replay/tampering risk differs by mechanism.

| Style | Mermaid syntax | Meaning |
|---|---|---|
| Solid arrow | `-->` | Synchronous call (HTTP request/response, direct function call, RPC) |
| Dashed arrow | `-.->` | Asynchronous / event-driven (message queue, pub/sub, fire-and-forget) |
| Dotted, no arrowhead | `-.-` | Read-only reference or config/credential lookup |
| Thick arrow | `==>` | **Crosses a trust boundary** (per the five checks in `trust-boundaries.md`) — use regardless of sync/async; this overrides the solid/dashed distinction visually because the boundary crossing is the higher-priority signal |

### Read vs. write on data stores and config

A data store or config file has two directions that matter differently for threat modeling: who can **read** it, and who can **write/modify** it. Don't collapse these into one arrow — a component that only reads a policy file is a very different risk than one that can change it.

- **Read**: dotted, no arrowhead (`-.-`), pointing from the store to the consumer, as above.
- **Write/modify**: solid arrow (`-->`) pointing **into** the store, tagged `[WRITE]` alongside whatever else is relevant, e.g. `-->|"[WRITE][AUTH] policy change via PR"|`.

Always ask specifically who can write to security-relevant config (gate/policy files, IAM policies, feature flags that affect auth) — this is frequently a bigger finding than the read-path, since write access controls what the system *considers safe* going forward, not just what it does today. If the write path isn't visible in the code (e.g., it happens via a PR merge or a separate admin panel), still draw it — labeled from whichever external entity/process actually holds merge or admin rights — rather than omitting it because it's "not in scope."

## Edge label → data classification, not just description

Don't just describe the data (`"order data"`) — prefix with a classification tag so sensitivity is visible without reading every line of the diagram. Format: `|[TAG] short description|`.

Standard tags (extend per org, but keep this core set consistent):

| Tag | Meaning | Examples |
|---|---|---|
| `[SECRET]` | Credentials, keys, tokens, passwords | API keys, DB passwords, session tokens |
| `[PII]` | Personally identifiable information | Names, emails, DOB, SSN, addresses |
| `[PAYMENT]` | Payment/financial instrument data | Card numbers, bank routing info |
| `[CODE]` | Source code or proprietary IP | Source snippets, diffs, file contents |
| `[AUTH]` | Auth state / identity assertions | JWTs, session state, role claims |
| `[FINDING]` | Security finding / vulnerability detail | Scan results, CVE detail, exploit detail |
| `[PUBLIC]` | Non-sensitive, safe to expose | Health checks, public config, version strings |

If a flow carries multiple classifications, list the highest-sensitivity tag first: `|[SECRET][CODE] api_key + source snippet|`.

## Node color → architectural layer (classDef)

Separate dimension from shape and boundary grouping — shape says "what kind of DFD element is this," color says "where does it sit architecturally." Apply exactly this palette so every diagram this skill produces reads the same way at a glance:

| Layer | Color | classDef | Applies to |
|---|---|---|---|
| `api` | blue `#4a9eff` | `classDef api fill:#4a9eff,stroke:#1e5a99,color:#000` | External-facing entry points: API gateways, webhook handlers, public route handlers, CLI/hook entry points |
| `service` | green `#4ade80` | `classDef service fill:#4ade80,stroke:#1e8f4a,color:#000` | Internal business-logic processes not directly exposed externally |
| `database` | orange `#fbbf24` | `classDef database fill:#fbbf24,stroke:#a86f00,color:#000` | Data stores **and** external/third-party systems — grouped together deliberately, since both are terminal leaf nodes from the perspective of the system being diagrammed |
| `async` | purple `#c084fc` | `classDef async fill:#c084fc,stroke:#7c3aed,color:#000` | Message queues, pub/sub topics, background job boundaries |

Apply with `class NodeId layerName;` after declaring each node. Every node gets exactly one layer class. External entities that are third-party systems (per `trust-boundaries.md` check #2) are always `database`-layer colored even though their shape is a stadium, not a cylinder — shape says "external entity," color says "terminal, no further tracing past this point," same treatment as an internal data store.

## Legend block to include in every diagram

```mermaid
flowchart LR
    subgraph Legend["Legend"]
        direction LR
        L1[External Entity]
        L2((1.0<br/>Process))
        L3[[D1 Data Store]]
        L1 ==>|"[TAG] sync, crosses boundary"| L2
        L2 -.->|"async / event"| L3
        L2 -.-|"config / read-only"| L3
    end
    classDef api fill:#4a9eff,stroke:#1e5a99,color:#000
    classDef service fill:#4ade80,stroke:#1e8f4a,color:#000
    classDef database fill:#fbbf24,stroke:#a86f00,color:#000
    classDef async fill:#c084fc,stroke:#7c3aed,color:#000
    class L1 database;
    class L2 service;
    class L3 database;
```

## Quick scan priority for reviewers

Tell reviewers to look in this order: thick (`==>`) edges first, then any edge labeled `[SECRET]`, `[PII]`, `[PAYMENT]`, or `[AUTH]`, then everything else. This is the practical payoff of the convention — it turns "read the whole diagram" into "check the flagged edges first."
