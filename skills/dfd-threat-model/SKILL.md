---
name: dfd-threat-model
description: Generate a draft Data Flow Diagram (DFD) for security threat-modeling / prep activities, given a codebase (or a set of microservices/repos) and a project documentation .md file. Produces two files every time — an interactive, clickable HTML diagram for review, and a portable Mermaid Markdown artifact meant to be committed into the repo. Use whenever the user asks to threat model a system, build a DFD, map trust boundaries, prep for a security review, do STRIDE analysis, or generate an architecture/data-flow diagram from a repo or a microservices architecture. Trigger even if the user just says "diagram this codebase for security," "map our services," or "help me prep threat modeling docs" without naming DFD, Mermaid, or HTML explicitly.
---

# DFD Threat Model Generator

Produces a draft Level-1 Data Flow Diagram from a codebase + a markdown doc describing the project, in Yourdon-DeMarco notation, annotated with trust boundaries and STRIDE-relevant notes. Every run outputs **two files**: an interactive, clickable HTML diagram for review, and a portable Mermaid Markdown artifact meant to be committed into the repo (see step 6). This is a **first draft for a human security reviewer to correct**, not a final artifact — always say so in your output.

## Workflow

### 1. Gather inputs
- Codebase path (directory to scan) — if this is **a set of services** (multiple repos, or a monorepo with per-service directories) rather than one monolithic codebase, switch to `references/microservices.md` after this step and follow its workflow instead of treating it as a single codebase.
- Project `.md` file (architecture doc, README, design doc — whatever's provided)
- If either is missing, ask for it before proceeding — don't guess at a codebase location.

### 2. Read the markdown doc first
Extract stated architecture claims: what components exist, what talks to what, what's "external" vs "internal," any named integrations or third parties, any auth model description. Treat this as a hypothesis to verify against the code, not ground truth — docs drift from reality.

### 3. Scan the codebase for DFD elements
Look for these four DFD element types:

- **External entities** (users, third-party APIs, other services): inbound webhook handlers, outbound HTTP clients, SDK imports for third-party services (Stripe, Auth0, Twilio, etc.), OAuth/SSO config
- **Processes** (things that transform data): API route handlers, controllers, background job workers, message queue consumers/producers, scheduled tasks
- **Data stores**: DB connection strings/ORMs, cache clients (Redis, Memcached), object storage (S3 buckets), local file writes, config/secrets stores (Vault, env files, Parameter Store)
- **Data flows**: what moves between the above — look at function signatures, request/response bodies, message payloads, especially anything carrying PII, credentials, tokens, or payment data

Search strategies (adapt to language/framework in use):
```bash
grep -rEi "route|@app\.|@RestController|handler|endpoint" --include="*.{py,js,ts,java,go,rb}" .
grep -rEi "SELECT|INSERT|\.query\(|Model\.|Repository" .
grep -rEi "redis|memcache|s3|blob|bucket" .
grep -rEi "requests\.|axios|fetch\(|httpClient|http\.Client" .
grep -rEi "SECRET|API_KEY|TOKEN|\.env" --include="*.{py,js,ts,go,yaml,yml}" .
```
These commands illustrate *what to look for*, not a hard dependency on a bash tool specifically — if your environment reads code through a different mechanism (a code-search connector, a GitHub integration, a repository browser), use that instead and apply the same search terms and file-type patterns. Don't rely on grep alone — open the actual entry-point files (main/app/index/server) and trace imports to build a real picture.

### 4. Identify trust boundaries

Don't group into zones by intuition — run every data-flow edge through the five-check heuristic in `references/trust-boundaries.md` (network reachability, ownership/control, auth state change, data classification change, privilege/process boundary). An edge crosses a boundary if any check changes between source and destination; group components into `subgraph` zones based on what the checks actually produce (e.g., "public internet," "CI/CD pipeline," "internal app tier," "data tier," "third-party vendor X"), not an arbitrary preset list.

Every boundary-crossing edge is a candidate finding — flag it, and note which of the five checks triggered it (this seeds the STRIDE annotation in step 6).

### 5. Generate the diagram in Yourdon-DeMarco notation

Follow classic Yourdon-DeMarco DFD notation (per `references/legend.md`), not generic flowchart shapes:
- **Processes are circles**, numbered hierarchically (`((1.0<br/>Name))`, `((2.0<br/>Name))`, decomposed children as `1.1`, `1.2`...) — this is the notation's defining feature, don't substitute a rectangle here.
- **External entities are square rectangles** (`[Name]`), duplicated occurrences marked with `*`.
- **Data stores are open-ended rectangles**, labeled `D1`, `D2`... in order of first appearance — approximated as `[[D1 Name]]` in plain Mermaid, rendered with the authentic open-sided look via the `.store` CSS override when producing the interactive HTML output.
- **Trust boundaries remain a security-specific overlay** (`subgraph` groupings) on top of the standard notation — not part of classic Yourdon-DeMarco, added by this skill for threat-modeling purposes.
- Node color: still apply the `api`/`service`/`database`/`async` classDef palette from `references/legend.md` on top of the shape.
- Edge style: `-->` sync call, `-.->` async/event, `-.-` read-only/config, `==>` **trust boundary crossing**.
- Edge labels: classification-tagged — `|[TAG] short description|` per `references/legend.md`.
- Include the legend block from `references/legend.md` at the top of the diagram output, every time.

See `references/example-output.md` for a worked example, `references/stride-notes.md` for STRIDE annotation guidance, and `references/interactive-html-output.md` for how this Mermaid source becomes the final clickable deliverable.

### 6. Assemble node/edge metadata and produce both deliverables

Don't hand back a bare Mermaid block as the final deliverable. Every run of this skill produces **two** files, built from the same underlying node/edge metadata:

1. **Interactive HTML** (`references/interactive-html-output.md`) — self-contained, clickable, for a human reviewing in a session. Written as `dfd-<name>.html`.
2. **Portable Mermaid artifact** (`references/mermaid-artifact-output.md`) — a Markdown file meant to be committed into the scanned repo (suggested path `docs/threat-model/dfd-<name>.md`), containing a structured YAML frontmatter block plus the Mermaid diagram plus prose. This is the one designed to be **read back in by a later run of this skill** — e.g. when composing a Level 0 microservices system-context diagram, per `references/microservices.md` — so a later composite run doesn't have to re-derive this service's external interfaces and boundary crossings from scratch. Written as `dfd-<name>.md`.

Write both files to whatever output/working location your environment provides for deliverables (a file-creation sandbox, a canvas, an attachment mechanism — whatever the host offers), then make both available to the user. Build the node/edge metadata once (file/line evidence, trust zone, role, layer, description, classification tags, checks triggered, STRIDE notes, reviewer notes), then render it into both templates. Tell the user where the Markdown artifact is meant to live in their repo.

**If the environment rendering the HTML has no external internet access** (per `references/interactive-html-output.md` — this includes some fully offline agent sandboxes), the HTML's diagram area won't draw, since it loads Mermaid.js from a public CDN. In that case, lead with the Markdown artifact as the primary deliverable and say plainly that the HTML needs a normal internet-connected browser to render.

Always state alongside the output:
- A short list of assumptions made where the code was ambiguous
- A short list of things a human reviewer should verify or correct (these should also be the `reviewerNote` fields in the edge metadata and the `open_questions` in the artifact frontmatter, not just prose)
- Explicitly that this is a draft for threat-modeling prep, not a substitute for a reviewed architecture diagram

## Notes on scaling across an org

- Keep this skill's grep patterns generic; if your org standardizes on specific frameworks, add a `references/<framework>.md` file with framework-specific entry-point/data-store patterns rather than bloating this file.
- For a set of microservices rather than a single repo, see `references/microservices.md` — it covers inter-service discovery, per-service vs. system-context diagrams, how trust-boundary defaults shift when every edge is inter-process by construction, and how to read a service's already-committed `docs/threat-model/dfd-*.md` artifact instead of re-scanning it from scratch.
- This skill is intentionally read-only — it should never modify the codebase, only read and diagram it.
- Two files, two purposes: the interactive HTML is for a human clicking through in a review session; the Mermaid Markdown artifact is what actually gets versioned — diffable, readable in a PR, and re-readable by a later run of this skill per `references/mermaid-artifact-output.md`. Encourage teams to commit the `.md` artifact into their repo's `/docs/threat-model/` folder; the `.html` is a one-off review aid, not something to check in.
