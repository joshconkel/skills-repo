# Microservices Mode

Use this when the input is a **set of services** (multiple repos, or a monorepo with clearly separated service directories) rather than a single monolithic codebase. The core element-scanning workflow (step 3 in SKILL.md) still applies **per service** — this file covers what changes when you have more than one.

## What's different from a single repo

1. You must discover inter-service edges, not just intra-service ones — these live outside any single service's source and usually in infra/config, not application code.
2. Trust-boundary defaults change — by default, **each service is its own trust boundary** (check #5, privilege/process boundary, almost always fires between services even under the same org), unless there's explicit evidence they share a boundary (e.g., same k8s namespace with no network policy separating them, or documented as intentionally same-trust).
3. Diagram scale becomes a real problem — a single flowchart with every internal detail of every service becomes an unreadable hairball past roughly 5-6 services. Produce a layered set of diagrams instead of one giant one.

## Step-by-step

### 1. Inventory the services

Get a list of service directories/repos. If not given explicitly, look for:
- A monorepo root with clear per-service folders (`services/*`, `apps/*`)
- `docker-compose.yml` (service list under `services:`)
- Kubernetes manifests (one Deployment/Service pair typically = one microservice)
- A service registry or API gateway config listing upstreams

Confirm the list with the user before scanning everything if it's ambiguous or very large (20+ services) — ask whether to scan all of them or a specific subset relevant to the current threat-modeling exercise.

### 2. Check for existing per-service artifacts before scanning

Before running the normal per-repo scan on a service, check whether it already has a `docs/threat-model/dfd-*.md` artifact from a previous run of this skill (per `references/mermaid-artifact-output.md`). If one exists:

- Parse its YAML frontmatter and compare `scanned_commit` against the service's current HEAD.
- **If unchanged**: treat its `external_interfaces` and `boundary_crossings` as authoritative for this service's Level 0 representation — skip re-scanning that service's internals entirely. This is the fast path and should be preferred.
- **If the service has moved on since `scanned_commit`**: say so explicitly ("`dfd-cartservice.md` was generated at commit `abc123`, current HEAD is `def456`") and offer to re-scan rather than silently trusting stale metadata.

Only fall through to a full per-service scan (step 3 below) for services with no existing artifact, or with a stale one the user asks to refresh. On a large system this can turn an N-service scan into "read N frontmatter blocks + fully scan the 2 that changed," which is the whole point of committing the artifact in the first place.

### 3. Scan each remaining service independently

Run the normal per-repo workflow (steps 2-3 from SKILL.md: read that service's own docs, scan for its own entry points/processes/data stores) treating each service as if it were the whole codebase. Produce an internal element list per service before looking at how they connect — this keeps each service's diagram accurate on its own even if inter-service discovery is incomplete.

### 4. Discover inter-service edges

This is the part that doesn't live inside any single service's code. Look in, roughly in order of reliability:

- **Infra-as-code / orchestration manifests**: Kubernetes `Service` + `Ingress`/`Gateway` objects, `docker-compose.yml` `depends_on` and network definitions, Terraform for service mesh or API gateway routing. These are ground truth for what's *allowed* to talk to what.
- **Service discovery / env vars**: env vars or config values that look like other services' hostnames (`ORDERS_SERVICE_URL`, `AUTH_SERVICE_HOST`, Consul/Eureka lookups). These show what a service *actually* calls, which may be broader or narrower than what infra allows — flag any mismatch between the two as a finding.
- **Shared message brokers/topics**: Kafka topics, SQS/SNS, RabbitMQ exchanges referenced by more than one service — these are data stores shared across services and deserve their own node rather than being duplicated per-service.
- **API contracts**: OpenAPI/Swagger specs, gRPC `.proto` files, GraphQL schemas — useful for confirming what data actually crosses the wire between two services, more precise than guessing from hostnames alone.

Cross-reference all of these against each service's own project `.md` doc, same as the single-repo workflow — docs claim an architecture, code and infra confirm or contradict it.

### 5. Apply trust boundaries between services

Run the five-check heuristic (`trust-boundaries.md`) on every inter-service edge, same as any other edge, but note the microservices-specific default:

- **Privilege/process boundary (#5) defaults to "yes, crosses"** between any two services unless you find explicit evidence otherwise (shared deployment unit, no network isolation, documented shared-trust zone). Different services are different processes/containers by definition — don't assume same-trust just because they're in the same org's monorepo.
- Still check the other four normally — a same-org, same-cluster service call might pass checks 1-4 (same network, same ownership, consistent auth, no classification change) while #5 still marks it as a boundary. That's fine and expected — mark it as a **lighter-weight boundary** (thin subgraph line) versus a **hard boundary** (thick `==>`, per legend) reserved for edges that also fail one of checks 1-4 (e.g., it also crosses to a different auth context or leaves the network).
- A useful practical split: use `==>` (hard boundary style) only when check #5 fires **together with** at least one of checks 1-4. Use a plain `-->` but still place the two services in separate `subgraph` blocks when only #5 fires alone. This keeps the diagram from becoming all-thick-arrows in a system where every edge is inter-service.

### 6. Produce layered output, not one hairball

For more than ~5-6 services, generate two (or three) levels rather than one diagram:

**Level 0 — System context diagram**: one node per service (rectangle) plus external entities (users, third-party APIs, shared brokers as data stores). Only inter-service and external edges. This is the diagram most reviewers want first — and the one that benefits most from step 2's artifact reuse, since its inputs are exactly each service's `external_interfaces`/`boundary_crossings`, which a fresh artifact already has pre-computed.

**Level 1 — Per-service detail diagrams**: one diagram per service, showing that service's internal processes/data stores plus its inbound/outbound edges to other services (drawn as a single boundary node — "Orders Service" — rather than expanding its internals). Generate these only for services the user asks about, or all of them if the request is broad and the user confirms.

**Optional Level 2**: for a single service the user wants to drill into deeply, the internal diagram from the standard single-repo workflow.

Always lead with Level 0 and offer to drill into specific services rather than generating every level unprompted — a full multi-level dump for a 15-service system is more output than most reviewers want in one pass.

### 7. Legend and tagging stay the same

Use the same node shapes, edge styles, and classification tags from `legend.md` at every level. At Level 0, the legend should additionally clarify that a service rectangle represents "everything inside this service" without expanding its internals — worth a one-line note under the legend block when producing a system context diagram.
