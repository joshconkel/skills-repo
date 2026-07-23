# Determining Trust Boundaries

Don't group components into zones by intuition alone — that produces inconsistent diagrams across different people/repos. For every edge (data flow) found in the codebase, check the five criteria below in order. If **any** of them changes between the source and destination of that edge, it's a trust boundary crossing and the two ends belong in different `subgraph` blocks (or, if already in the same subgraph, the edge should be marked with the boundary-crossing style from `legend.md`).

## The five checks

### 1. Network reachability
Does the edge go from a more-open network context to a more-open one, or vice versa? Concretely: localhost/loopback → private network → public internet.

Detection: look at the hostname/URL in outbound calls. Anything not matching an org-defined internal-hostname allowlist should be **presumed external** (default-deny classification, not default-trust) — if you don't recognize the host, treat it as a boundary until a human says otherwise.

### 2. Ownership / control
Is the destination code and infrastructure your org owns and operates, or a third party's? This is independent of network path — an org-owned service reached over the public internet (e.g., your own API deployed to a cloud region) is still "yours"; a vendor SaaS reached over a VPN is still "theirs."

Detection: SDK imports for named external services (payment processors, LLM APIs, messaging platforms, analytics/telemetry vendors), OAuth client configs for third-party identity providers, hardcoded third-party API hostnames.

### 3. Authentication state change
Does crossing this edge change who (or what) is asserted to be acting? Unauthenticated → authenticated is the classic case, but also: user-scoped token → service-account token, or a lower-privilege role → a higher-privilege/admin role.

Detection: auth middleware/decorators (`@login_required`, `@RequiresAuth`, JWT validation calls), IAM `AssumeRole` / service-account impersonation calls, API gateway auth policies.

### 4. Data classification change
Does data move from a more-restricted store/context to a less-restricted one? This is the check most DFDs skip, and it's frequently where the actual finding lives — e.g., a value from a production database ending up in a log line, a CI console, or an error message.

Detection: trace values written to logs, console/stdout, error responses, or third-party telemetry that originated from a data store, secrets manager, or authenticated request body.

### 5. Privilege / process boundary
Does the edge cross into a different container, VM, cloud account/subscription, or OS-level user/process?

Detection: Dockerfiles and container entrypoints, Kubernetes manifests (different namespaces/service accounts), Terraform workspaces or provider blocks for different cloud accounts, `sudo`/`setuid`/user-switching calls.

## Applying the checks

For each data flow edge found during codebase scanning:
1. Identify source and destination.
2. Run through checks 1–5. Stop at the first one that clearly changes; note which one.
3. If none change, the edge stays inside its current subgraph, drawn as a normal (non-boundary) edge.
4. If one or more change, draw the edge with the boundary-crossing style (see `legend.md`) and add a one-line comment noting which check(s) triggered it — this becomes the seed for the STRIDE annotation later.

Keep the granularity practical: don't create a new subgraph for every single function — group by the zone the check criteria actually produce (e.g., "public internet," "CI/CD pipeline," "internal app tier," "data tier," "third-party vendor X"). If two components pass all five checks identically relative to everything else in the diagram, they belong in the same zone.
