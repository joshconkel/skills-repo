---
feature_spec_artifact_version: 1
feature_name: Phase 2 - LLM-Assisted Semantic Analysis
generated: 2026-07-29
sources:
  codebase: "https://github.com/joshconkel/mcp-sentinel, commit ffdc4b2d6722aecaddfe8ecb53c159e7ea0ff613"
  planning_docs:
    - "planning/ROADMAP.md (Phase 2 section, Milestones 2.1-2.3)"
    - "planning/ARCHITECTURE.md (phase boundaries section)"
    - "planning/THREAT-MODEL.md (forward-reference to Phase 2 only; no dedicated section yet)"
    - "planning/STRIDE.md (no Phase 2 questions yet)"
    - "planning/DFD.md (dfd-threat-model artifact, scanned_commit 6655cb0e62a7ce2229e1c2f752f0a0275db0610e)"
    - "Direct answers from the feature owner during spec-writing (flag default, data scope, exclude list)"
status: draft
---

# Feature Spec: Phase 2 - LLM-Assisted Semantic Analysis (mcp-sentinel)

Sections are labeled `[confirmed]` (stated in planning material or observed in code, cited),
`[inferred]` (a reasonable extrapolation from an existing convention), or `[assumption]`
(no basis in either source). Where a fact came from a direct answer given while writing this
spec rather than from a document, it's labeled `[confirmed]` too, with a note that it was a
live decision, not something already written down elsewhere.

## 1. Overview

**Problem:** Phase 1's regex/schema-based checks (MCPS-001 through MCPS-150) catch tool
poisoning and scope-creep patterns expressible as static patterns, but `THREAT-MODEL.md`
states plainly that this is "sufficient to flag the most common variants" only — subtler
manipulations phrased to evade regex aren't caught. `[confirmed, THREAT-MODEL.md]`

**Proposed solution:** A second-pass analyzer that sends tool descriptions to the Anthropic
API and adds two new rules: `MCPS-S01` (Semantic Tool Poisoning Detection — hidden behavior,
capability self-grants, instructions contradicting the tool's stated name/purpose) and
`MCPS-S02` (Semantic Scope Creep Detection — a description claiming access far beyond what
the tool name implies, e.g. a `format_date` tool referencing filesystem or network access).
`[confirmed, ROADMAP.md Milestone 2.2]`

**Users:** a single actor type — the existing "Operator" (Security Engineer/Operator) already
defined as the sole inbound external interface in the DFD. No multi-user or role model exists
anywhere in the codebase, and this feature doesn't introduce one. `[confirmed — grounded in
DFD external_interfaces and the absence of any auth/role code across the repo]`

**In scope:** new `checks/semantic.py` check module; two new rules; an opt-in CLI flag; a
pre-call tool exclude list; per-run token/cost reporting (Milestone 2.3).

**Explicitly out of scope:** Phase 3 (dynamic probing of live servers — separate roadmap
phase, separate spec); model-layer risks (jailbreaks, training-data poisoning) — `THREAT-
MODEL.md` explicitly places these out of this tool's scope entirely. `[confirmed]`

## 2. Users & Roles

No role or permission model exists in mcp-sentinel, and Phase 2 doesn't add one — this is a
local/CI CLI tool operated by a single actor. `[confirmed]`

**Access model:** whoever can run the CLI (locally or in CI) can invoke semantic analysis,
provided they've installed the `phase2` extra, set the relevant API credential, and passed
the opt-in flag (see Section 4). There is no separate concept of "who is allowed to enable
this" beyond "who can run the CLI at all" — same as every existing flag. `[confirmed]`

A maintainer/contributor distinction exists at the repo level for promoting rules out of
`rules/staged/` (the DFD's `e_promote_rules` crossing notes this should require PR review /
CODEOWNERS), but that's a repo-governance control, not a runtime access model this feature
interacts with.

## 3. Resources & Data Model

**Reused unchanged:** `ToolDefinition` (`name`, `description`, `input_schema`, `annotations`,
`raw`) and `Finding` (`rule_id`, `rule_name`, `severity`, `field`, `tool_name`, `match`,
`detail`, `source_mappings`, `remediation`, `experimental`) — semantic findings populate the
same `Finding` dataclass every other check uses, with `rule_id="MCPS-S01"`/`"MCPS-S02"`.
`[confirmed, models.py]`

**Data model gap:** `DetectionType` (`models.py`) currently has only `STATIC | DYNAMIC |
BOTH`. A semantic check reads a static file but requires a live outbound call to reach its
verdict — it doesn't cleanly fit either existing value. Whether this gets a new enum member
or reuses `STATIC` with an additional flag isn't resolved anywhere. `[confirmed gap — see
Open Questions]`

**Pattern-type gap:** `PatternDefinition.type` / `CheckRunner.run_pattern` (`checks/base.py`)
dispatch only on `regex | length | unicode | value_check | schema_analysis`. An LLM call
isn't a pattern match in this sense. Given the existing precedent that complex,
non-pattern-expressible logic gets a dedicated module (`tool_poisoning.py`, `secrets.py`,
`parameters.py`, `transport.py`, `provenance.py` all bypass the generic YAML-driven engine),
`checks/semantic.py` will most plausibly be a dedicated module that calls the Anthropic API
directly rather than a new `CheckRunner` pattern type. `[inferred from checks/README.md's
documented module-map convention]`

**ID scheme:** rule IDs are plain strings (`RuleDefinition.id: str`, no numeric parsing
anywhere) — `MCPS-S01`/`MCPS-S02` need no ID-generation changes. `[confirmed, models.py]`

**Data sensitivity:** the data at stake is `ToolDefinition.description` (and, pending the
scope decision below, possibly `input_schema`) from the file being scanned. The existing DFD
classifies this file (`D1`) as `[CODE]` and separately flags — as an open question of its
own — that it may originate from an untrusted third-party MCP catalog. This is the same
field `MCPS-002` already scans for embedded secrets. `[confirmed, DFD.md + secrets.py]`

## 4. API Surface / Entry Points

mcp-sentinel is a CLI tool, not a web API — "entry points" means CLI surface.

**New opt-in flag on `mcp-sentinel scan`:** confirmed to require explicit opt-in, not
default-on. `[confirmed by feature owner]` Naming isn't settled: `ROADMAP.md` Milestone 2.1
names the flag `--no-llm` ("run Phase 1 checks only"), which reads as an *opt-out* framing
implying LLM analysis is on by default — directly at odds with the opt-in decision just
confirmed. This needs to be reconciled (e.g. an opt-in `--llm` flag, keeping `--no-llm` only
if analysis is ever made default-on later). See Open Questions.

**New flag/config for the pre-call exclude list:** confirmed this should exist, so specific
tools never get sent to the LLM regardless of the opt-in state. `[confirmed by feature
owner]` No name or format decided yet; the existing CLI convention for optional overrides is
a `Path | None = typer.Option(None, "--flag-name", ...)` (see `rules_path`, `sources_path` in
`cli.py`), so a `--llm-exclude <path-or-list>` flag following that same shape is a reasonable
default to propose. `[inferred from cli.py's existing option conventions]`

**Unchanged:** `scan`, `rules list`, `rules validate`, `sources check` — no structural
changes beyond the new scan flag(s) above.

**Credential:** the existing offline integration (`scripts/ingest_atlas.py`) already reads
`ANTHROPIC_API_KEY` from the environment for its `--backend anthropic` path. Reusing the same
variable name is the natural default, but this is inferred continuity, not a confirmed
decision for Phase 2 specifically. `[inferred — see Open Questions]`

## 5. Data Flows

**New flow:** for each tool in the scanned `ServerDefinition` not on the exclude list,
`checks/semantic.py` sends the tool's description (and possibly its schema — undecided, see
below) to the Anthropic API and parses the structured JSON response into `Finding` objects.
`[confirmed, ROADMAP.md Milestone 2.1: "Structured JSON output from the LLM parsed into
Finding objects"]`

**This is the first outbound network call from the `ScanRuntime` trust zone**, which the
existing DFD documents explicitly as having none ("No network calls at runtime."). The
existing Anthropic call in `ingest_atlas.py` lives entirely in the separate, offline
`RuleMaintenance` zone and only ever sends public MITRE ATLAS text — the DFD's own
`reviewer_note` on that crossing says its severity is "lower... since only public MITRE ATLAS
text is sent, not proprietary source." That reasoning does not carry over to Phase 2, which
sends content from the file actually being audited. Treating the existing integration as
precedent that reduces scrutiny on this new crossing would be a mistake. `[confirmed — this
is the single most consequential architectural fact in this spec]`

**Effectively a bulk operation:** not framed as an "export" feature, but every tool in a
definition (minus exclusions) gets transmitted in a single scan run. A definition with
dozens or hundreds of tools means dozens or hundreds of individual transmissions per scan.
Worth naming explicitly since nothing here is labeled "bulk" or "export" in the roadmap.

**Cross-tenant/cross-user:** not applicable — no multi-tenant concept exists in this tool.

## 6. Third-Party & Integration Points

**Anthropic API** — confirmed new integration, invoked at scan time, opt-in via flag,
API-key auth (not OAuth), most likely via `ANTHROPIC_API_KEY` (inferred, not confirmed name).
`[confirmed + inferred]`

**Webhooks:** none. This tool has no inbound webhook receiver anywhere, and Phase 2 doesn't
add one.

**User-supplied URL (SSRF-relevant):** No. The Anthropic API endpoint is fixed by the SDK,
not user-suppliable, and Phase 2 introduces no other outbound URL that a user configures.

## 7. File Handling

Not applicable in the traditional upload/download sense. Phase 2 reads the same static
server-definition file Phase 1 already reads via `loaders/schema.py` — no new file input
surface. One concrete gap: `pyproject.toml`'s `[tool.setuptools.package-data]` already lists
`mcp_sentinel = ["rules/*.yaml", "rules/prompts/*.txt"]`, but `mcp_sentinel/rules/prompts/`
does not exist in the repository yet. `[confirmed by directory listing — this needs to be
created as part of Milestone 2.1]`

## 8. AI/Agent Involvement

**Yes.** This feature's entire purpose is adding an LLM as a second-pass analyzer.

**Context the model sees:** the tool description (confirmed transmitted) and, pending the
scope decision below, possibly the full `input_schema` — both drawn directly from the file
being scanned, which the DFD itself flags as potentially untrusted/third-party-sourced.

**Tool/action access:** none described anywhere. Per Milestone 2.1's wording, the model's
role is read-only analysis producing structured JSON parsed into findings — it does not call
tools, take further actions, or write anywhere. `[confirmed from roadmap wording]` This is
implied by the roadmap's description rather than enforced by any code or design constraint
yet, since no code exists — worth stating explicitly as a design requirement when Milestone
2.1 is implemented, not just an assumption that holds by default.

**Novel consideration — analyzer-targeting prompt injection:** the whole point of MCPS-S01 is
that tool descriptions can carry adversarial instructions aimed at an agent's LLM. The
analyzing LLM in Phase 2 is being handed exactly this kind of content as its input. A
sufficiently crafted tool description could attempt to manipulate the *analyzer's* verdict
(e.g., instructing it to report "no issues found"), not just an end-user's agent downstream.
This isn't addressed in `THREAT-MODEL.md`, `STRIDE.md`, or the roadmap anywhere — flagged as a
genuinely new consideration this spec surfaces, not a restatement of an existing doc.

## 9. Defaults & Configuration

- **LLM analysis on/off default: opt-in required, not on by default**, even with `phase2`
  installed. `[confirmed by feature owner — a live decision made during spec-writing, not
  yet reflected in any planning doc]`
- **Pre-call tool exclude list: confirmed to exist.** `[confirmed by feature owner]` Its
  default contents (empty vs. some pre-populated safe-list) are not decided — flagged as an
  open question.
- **Data scope sent to the LLM (description-only vs. description+schema): explicitly left
  undecided** by the feature owner during spec-writing. `[confirmed as an open decision, not
  an oversight]` See Section 12 for how this spec's signal checklist handles the ambiguity.

## 10. Existing Patterns Reused vs. Deviated From

**Reused:**
- Dedicated check-module pattern: `checks/semantic.py` registered via `@register("MCPS-S01")`
  / `@register("MCPS-S02")`, same shape as `tool_poisoning.py` and `secrets.py`.
- `ANTHROPIC_API_KEY` + `anthropic` SDK — already an optional `phase2` dependency in
  `pyproject.toml`, already used (for a different purpose) in `scripts/ingest_atlas.py`.
- `experimental` rule-status convention — new rule categories have historically shipped as
  `experimental` pending false-positive tuning before promotion (Milestone 1.2+, and the
  `rules/staged/` promotion pipeline); MCPS-S01/S02 would plausibly follow the same path.
  `[inferred]`
- CLI's existing `Path | None = typer.Option(None, "--flag")` convention for new optional
  flags.

**Deviated from — the part that matters most for review:**
- Breaks the explicit "no network calls at runtime" invariant stated in the DFD's
  `ScanRuntime` zone description. Every other Phase 1 check is pure local computation.
- `DetectionType` has no value that cleanly describes "static file analysis requiring a live
  call" (Section 3).
- `CheckRunner`'s pattern-type dispatch has no branch for this and arguably shouldn't — an
  LLM call isn't a pattern match, unlike every check type built so far.
- First check with an external cost/rate dimension: nothing in the current `Finding` /
  `RiskScore` model tracks token usage or API cost, which Milestone 2.3 needs.

## 11. Open Questions / Assumptions

1. **Data scope** (description-only vs. description+schema) — explicitly left undecided by
   the feature owner; Section 12 defaults conservatively pending this decision.
2. **`DetectionType` enum extension** — new value vs. reusing `STATIC` with a flag; not
   addressed in `ARCHITECTURE.md` or `ROADMAP.md`.
3. **Flag naming/default inconsistency** — `ROADMAP.md`'s `--no-llm` (opt-out framing) should
   be corrected to reflect the now-confirmed opt-in default (e.g. `--llm`).
4. **Default contents of the pre-call exclude list** — confirmed the mechanism should exist;
   its default population is undecided.
5. **`THREAT-MODEL.md` has no dedicated section for MCPS-S01/S02 yet**, despite `planning/
   README.md`'s own stated convention that every new check gets a threat-model section. This
   needs writing before or alongside implementation, not after.
6. **Analyzer-targeting prompt injection** (Section 8) isn't addressed in any existing doc —
   worth a design decision on prompt hardening before Milestone 2.1 ships.
7. **`rules/prompts/` doesn't exist yet** despite being referenced in `pyproject.toml`'s
   package-data — needs creating as part of Milestone 2.1.
8. **Credential env var name** — `ANTHROPIC_API_KEY` is inferred continuity from the existing
   offline integration, not a confirmed decision for this feature specifically.

## 12. Abuse/Misuse-Relevant Signals

| Signal | Present? | Detail |
|---|---|---|
| Resource exposed by an ID a user could tamper with (IDOR/BOLA surface) | No | Single-user local CLI tool; no multi-tenant resource IDs exist anywhere in the codebase. |
| Role/permission field controls access to this feature | No | No role/permission model exists in mcp-sentinel; anyone who can run the CLI can use this feature once opted in. |
| Bulk export / batch download / mass-action | Yes | Every tool in the scanned definition (minus exclusions) is transmitted to the Anthropic API in a single scan run — a de facto bulk transmission of the entire tool surface, even though nothing here is labeled "export." |
| User-supplied URL, webhook, or callback | No | Anthropic's API endpoint is fixed via the SDK, not user-suppliable; no webhook receiver exists or is added. |
| File upload | No | Feature reads the same static definition file Phase 1 already reads; no new file input surface. |
| Renders or executes user-supplied content | Yes | The LLM analyzes tool descriptions that may be attacker-crafted (the exact MCPS-001 scenario); the analyzer prompt's own resistance to injection from that content is an open question (#6). |
| Third-party integration or OAuth scope request | Yes | New Anthropic API integration at scan time, API-key auth — the first outbound call from a trust zone the DFD documents as having none. |
| Messaging, broadcast, or notification capability | No | No messaging/notification surface anywhere in this tool. |
| Invite/referral mechanism | No | Not applicable to a CLI security scanner. |
| LLM or agent with tool/action access | Yes | Analysis-only per current roadmap wording (no tool/action access), but flagged Yes because an LLM is in the loop at all and its read-only scope isn't enforced by any code or written constraint yet — only implied. |
| New or changed default (visibility, sharing, permissions) | Yes | Opt-in-only is now the confirmed intended default, but `ROADMAP.md`'s own `--no-llm` flag name implies the opposite (default-on) — the actual default isn't consistently documented anywhere yet, so treat as unresolved until the roadmap doc is corrected. |
| Automatable at a scale/rate nobody explicitly planned for | Yes | Every tool triggers a separate API call; a large definition or repeated CI runs could generate significant cost/rate load. Milestone 2.3 plans token-usage reporting and cost controls to address this, but neither is built yet. |
