---
stride_risk_table_artifact_version: 1
feature_name: mcp-sentinel -- Current System + Phase 2 (LLM-Assisted Semantic Analysis) Proposal
generated: 2026-07-30
sources_used:
  feature_spec: "phase2-semantic-analysis-spec.md (available; Phase 2 only)"
  abuse_case_review: "phase2-semantic-analysis-abuse-cases.md + abuse-case-library.yml (available; Phase 2 only)"
  dfd_artifact: "dfd-mcp-sentinel-latest.md (available; scanned_commit 6655cb0e -- covers the current, already-implemented system: Local Scan Runtime + Rule Maintenance Pipeline. Does not model Phase 2, which has no code yet.)"
  stride_questionnaire: "mcp-sentinel_stride-questions.md (available; generated from the same DFD, same scope -- current system only, no Phase 2 questions.)"
summary:
  total_rows: 17
  by_severity: {critical: 1, high: 9, medium: 7, low: 0, informational: 0}
status: draft
---

# STRIDE Risk Table: mcp-sentinel (Current System + Phase 2 Proposal)

Consolidated working table for a design/security review -- not a final sign-off. **This table
now spans two different scopes that a reader should keep distinct:** rows tagged `[Phase 2]`
in the provenance column come from the not-yet-built semantic-analysis feature (spec +
abuse-case review); rows tagged `[Current]` come from code-grounded findings about the system
as it exists today (DFD + STRIDE questionnaire). The `[Current]` rows are more reliable --
they're Answered/Partial/Unknown against real code, not design-time inference -- while the
`[Phase 2]` rows are necessarily more speculative, since that code doesn't exist yet. Neither
the DFD nor the STRIDE questionnaire model Phase 2 itself, so there's no overlap between the
two scopes to deduplicate.

Two STRIDE-questionnaire "Answered" items and one "Answered" item were **excluded** from this
table because the answer confirmed a control genuinely works as intended, per this skill's
rule that a confirmed-good answer is not a finding: the 10MB file-size cap + `yaml.safe_load`
usage on input parsing, the explicit timeouts on the ATLAS-ingest network calls, and the
scan runtime's read-only blast radius. These are worth noting to the review board as positive
findings in passing, even though they don't get table rows.

**Summary: 17 rows -- 1 Critical, 9 High, 7 Medium, 0 Low, 0 Informational.**

Still **zero Spoofing rows**, now confirmed across both scopes -- the two candidate Spoofing
questions in the STRIDE questionnaire (rule-maintainer identity, ATLAS-source authenticity)
were folded into the Elevation of Privilege and Tampering rows below respectively, since they
share the same underlying mechanism as those findings rather than representing independent
threats. This system genuinely has no identity/authentication model anywhere in it.

| STRIDE Area | Potential Issue | Recommendation | Severity |
|---|---|---|---|
| Tampering | `scripts/ingest_atlas.py` fetches `ATLAS.yaml` from an unpinned `main`/`master` branch with no commit hash, checksum, or signature verification before the content shapes generated detection rules. Flagged independently by the DFD's own boundary-crossing note, its open-questions list, and both a Spoofing and a Tampering question in the STRIDE questionnaire -- the single most-corroborated finding across every artifact produced for this repo. | Pin the fetch to a specific, reviewed commit SHA or verify a checksum/signature before the content is allowed to feed rule-drafting logic. | High |
| Tampering | A crafted tool `description` field could embed instructions aimed at the semantic-analysis LLM itself (not just a downstream agent), attempting to make it report a poisoned tool as safe or downgrade its severity -- the same technique MCPS-001 exists to catch, turned against the checker. | Structurally separate the analyzer's instructions from the tool description it analyzes; gate semantic analysis behind MCPS-001's own pattern check as a pre-filter rather than an independent parallel pass. | High |
| Tampering | Tool definitions beyond `MAX_TOOLS = 500` are silently dropped with only a log warning -- a definition with 600 tools where tool #550 contains a real finding produces an incomplete scan result, and a user skimming a PASS summary might not notice the warning. | Make exceeding the tool-count limit a hard error (or a clearly non-PASS status) rather than a silent drop, so an incomplete scan can never be mistaken for a clean one. | High |
| Tampering | The Anthropic API's structured JSON response is planned to be parsed directly into `Finding` objects (Phase 2, Milestone 2.1) with no described schema validation step, so a malformed or unexpectedly-shaped response could produce an invalid or misleading finding with nothing to catch it. | Validate the LLM's JSON response against an explicit schema before constructing `Finding` objects -- a successful API call is not the same claim as trustworthy content. | Medium |
| Repudiation | If a promoted rule later turns out wrong (too broad, too narrow, or actively suppressing a true positive), there's no logging in either `ingest_atlas.py` or `promote_staged.py` beyond stdout progress messages -- git commit history is the only attribution trail. | Add structured logging (actor, timestamp, source commit/run) at both the drafting and promotion steps, rather than relying on git history alone to reconstruct provenance after an incident. | High |
| Repudiation | Nothing describes logging which tools' descriptions were sent to the Anthropic API during Phase 2 semantic analysis, or when -- relevant given mcp-sentinel's Stakeholder persona consumes reports for compliance purposes. | Log which tools/fields were transmitted externally, when, and under which scan invocation, to a record the scan itself can't retroactively edit. | High |
| Repudiation | No durable, tool-owned record of who ran a scan, against which schema file, or with what result exists beyond whatever the operator's own terminal/CI logging retains. | Confirm whether this is an intentional design choice for a local CLI tool or a gap worth closing with an optional durable scan-log output; document the decision either way. | Medium |
| Information Disclosure | Every non-excluded tool in a scanned definition would be transmitted to the Anthropic API in a single Phase 2 run -- a full-surface transmission each scan, potentially including internal system names, endpoint conventions, or accidentally embedded secrets. | Report exactly which tools/fields were sent as part of each scan's output, and consider excluding any tool a same-run MCPS-002 pass already flagged as containing a likely secret, before it's ever transmitted. | High |
| Information Disclosure | Distinct from the row above: Phase 2's *normal, correctly-used* operation itself requires first-party tool content to reach a third-party service -- a data-residency consideration independent of any specific mishandling, not an insider exceeding access. | Document this data flow prominently in user-facing docs, not only the roadmap; consider offering a local/self-hosted model path, mirroring the existing `--backend lmstudio` default. | High |
| Information Disclosure | If a scanned MCP server definition contains sensitive-looking content (a hardcoded credential in an example, an internal hostname), the HTML/JSON scan report likely echoes it back verbatim as finding evidence, and it's unconfirmed whether report distribution/storage is access-controlled equivalently to the original input file. | Confirm and document that generated reports are handled with at least the same access controls as the input they were derived from; consider redacting finding snippets that themselves match a secret-pattern rule. | High |
| Information Disclosure | It's unconfirmed whether the existing `--backend anthropic` path (classified `[SECRET, PUBLIC]`) could ever trigger automatically -- e.g. in an unattended CI context -- rather than strictly via an explicit operator flag, per the DFD's own flagged open question. | Confirm, and if needed add an explicit guard so this backend is only ever reached via a deliberate flag -- never a default or environment-inferred behavior -- since it's the only current path where API-key-bearing traffic leaves the org. | High |
| Information Disclosure | The primary ATLAS-to-Anthropic prompt flow is confirmed to send only public MITRE ATLAS text, but not every prompt-construction code path was traced to rule out local/repo-specific content (e.g. in-progress staged rule drafts) ever being concatenated in. | Trace every code path constructing the Anthropic-backend prompt to confirm no local file content can be appended beyond public ATLAS text; add an explicit test if none exists. | Medium |
| Information Disclosure | The confirmed Phase 2 pre-call exclude list will most plausibly match tools by name; if a tool is renamed between being added to the list and a later scan, the exclusion can silently stop matching, and content the operator intended to keep local gets sent anyway with no error. | Match on a stable identifier where one exists rather than a mutable display name; log or warn when an exclude-list entry matches zero tools in a given run. | Medium |
| Denial of Service | No described cap on the number of tools processed per Phase 2 semantic-analysis scan or per CI run -- a large definition, or repeated CI re-scans, generates a matching, uncapped number of individual Anthropic API calls, with only after-the-fact cost reporting planned. | Enforce a per-run maximum tool count for semantic analysis independent of input file size, with a clear failure mode (skip remaining tools with a warning) when a call budget is exceeded. | Medium |
| Denial of Service | `yaml.safe_load` prevents unsafe object construction but doesn't inherently prevent algorithmic-complexity attacks (deeply nested or anchor-heavy YAML) from causing pathological parse time within the existing 10MB size cap. | Test parsing against a deliberately pathological (but under-10MB) YAML file; add a parse-time budget/timeout if the test reveals a real slowdown. | Medium |
| Elevation of Privilege | `promote_staged.py` writes validated rule entries directly into `rules.yaml` with no runtime identity or authorization check of its own -- protection, if any, is entirely external (branch protection/CODEOWNERS), and it's unconfirmed whether that protection is actually scoped to `rules.yaml` specifically. This is the only path that changes what mcp-sentinel will ever detect. | Confirm (and if absent, add) branch protection/CODEOWNERS specifically scoped to `rules.yaml`; consider a lightweight runtime attestation for promotions rather than relying solely on external repo configuration. | Critical |
| Elevation of Privilege | The Phase 2 analyzer LLM's read-only scope (no tool/action access) is currently implied only by roadmap wording, not enforced by any code or interface boundary -- nothing today prevents a later addition from inadvertently giving the analyzer action capability without a fresh design review. | Make the read-only constraint an explicit, enforced boundary (the analyzer's client simply has no tool-calling capability wired in), documented as a deliberate constraint any future change must consciously revisit. | Medium |

## Row provenance

| Row (short label) | Scope | Source(s) |
|---|---|---|
| ATLAS fetch unpinned/unverified | `[Current]` | DFD edge `e_atlas_github`; STRIDE questionnaire Spoofing Q ("MITRE ATLAS data source") + Tampering Q ("e_atlas_github"), merged -- same underlying mechanism |
| Analyzer-targeted prompt injection | `[Phase 2]` | `STAGED-analyzer-targeted-prompt-injection` (abuse-case doc, `NEW`) |
| Tool-count silent drop (>500) | `[Current]` | STRIDE questionnaire Tampering Q ("D1: Tool count limit") |
| Unvalidated Anthropic API response | `[Phase 2]` | MC-008 (abuse-case doc, reused) |
| No attribution for rule drafting/promotion | `[Current]` | STRIDE questionnaire Repudiation Q ("ATLAS Ingest / Promote Staged") |
| Missing audit logging (Phase 2 transmissions) | `[Phase 2]` | MC-009 (abuse-case doc, reused) |
| No durable scan-run record | `[Current]` | STRIDE questionnaire Repudiation Q ("CLI") |
| Bulk transmission of tool surface | `[Phase 2]` | MC-001 (abuse-case doc, reused) |
| Third-party exposure inherent to design | `[Phase 2]` | `STAGED-third-party-data-exposure-via-analysis-feature` (abuse-case doc, `NEW`) |
| Scan reports may echo sensitive input content | `[Current]` | STRIDE questionnaire Information Disclosure Q ("D3: Scan Reports") |
| `--backend anthropic` opt-in-only unconfirmed | `[Current]` | DFD `e_atlas_anthropic` `reviewer_note` + `open_questions` (not directly asked in the STRIDE questionnaire) |
| ATLAS-to-Anthropic prompt scope not fully traced | `[Current]` | STRIDE questionnaire Information Disclosure Q ("e_atlas_anthropic") |
| Exclude-list staleness | `[Phase 2]` | `STAGED-allowlist-denylist-silent-staleness` (abuse-case doc, `NEW`) |
| Uncapped per-scan API calls (Phase 2) | `[Phase 2]` | MC-004 (abuse-case doc, reused) |
| YAML algorithmic-complexity risk | `[Current]` | STRIDE questionnaire Denial of Service Q ("D1: MCP Server Definition parsing") |
| `promote_staged.py` no auth check on write path | `[Current]` | DFD edge `e_promote_rules`; STRIDE questionnaire Spoofing Q ("Rule Maintainer") + EoP Q ("e_promote_rules: Promote Staged"), merged -- same underlying mechanism |
| Unenforced read-only boundary on Phase 2 analyzer | `[Phase 2]` | Spec Section 8 / Section 12 signal checklist -- not a formal abuse-case doc entry |

**Excluded (confirmed-good, not findings):** D1 10MB cap + `yaml.safe_load` (input-handling control genuinely working); ATLAS-ingest network timeouts (bounded on both ends); scan runtime's read-only blast radius (clean, narrow by design).
