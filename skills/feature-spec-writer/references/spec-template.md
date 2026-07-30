# Output Format: Feature Spec Document

Write as `<feature-name>-spec.md`, to whatever output/working location your environment provides for deliverables.

```markdown
---
feature_spec_artifact_version: 1
feature_name: <name>
generated: <ISO date>
sources:
  codebase: <repo path/name, or "none provided">
  planning_docs: [<short description of each source used, e.g. "Jira TICKET-123", "meeting notes 2026-07-14">]
status: draft
---

# Feature Spec: <Feature Name>

Draft spec for design/security review. Sections are labeled [confirmed] (stated directly in
planning material or observed in code, with a citation), [inferred] (a reasonable
extrapolation from an observed convention -- e.g. "likely uses UUIDs because every other
resource in this codebase does"), or [assumption] (no basis in either source; flagged here
and repeated in Open Questions). Don't blend these silently into unlabeled prose.

## 1. Overview
- Problem statement / user need
- Proposed solution summary
- Primary users / roles involved
- In scope / explicitly out of scope

## 2. Users & Roles
- Roles/permission levels that interact with this feature (existing roles found in the
  codebase, plus any new ones this feature introduces)
- Access model: who can do what, and which existing auth mechanism enforces it (name the
  actual middleware/decorator/helper, e.g. "gated by the existing `requireRole('editor')`
  middleware used on `routes/documents.js`")

## 3. Resources & Data Model
- New or modified resources/entities (name actual model/table names from the codebase
  where the feature touches existing ones)
- ID scheme for each resource (sequential integer, UUID, slug, short token -- state the
  actual convention, don't just say "an ID")
- Data sensitivity (PII, financial, credentials, none) for each resource

## 4. API Surface / Entry Points
- Each endpoint (method + path) or UI action the feature adds or modifies
- For each: auth requirement, who owns/can access the underlying resource, request/response
  shape at a level of detail sufficient to reason about authorization (not full schemas)

## 5. Data Flows
- Where data moves: client -> service -> storage -> any downstream consumer
- Cross-tenant / cross-user data flows called out explicitly (does this feature ever let
  one user's action touch another user's or tenant's data, even legitimately?)
- Bulk operations (export, batch download, mass-action) -- state presence or explicit absence

## 6. Third-Party & Integration Points
- External services, webhooks, callback URLs, OAuth scopes requested
- User-supplied URLs (relevant to SSRF) -- state presence or explicit absence, don't omit
  the line just because the answer is "no"

## 7. File Handling
- Uploads/downloads: file types accepted, storage location, validation/scanning -- or state
  "not applicable" if the feature has no file handling

## 8. AI/Agent Involvement
- Does the feature involve an LLM or autonomous agent? If yes: what context does it see
  (including any user-supplied content), and what tools/actions can it invoke unassisted?
  If no: say so explicitly -- this line saves a downstream reviewer from having to check.

## 9. Defaults & Configuration
- Default visibility/sharing/permission state for any new resource
- Any other security-relevant setting and its default, and whether that default was a
  deliberate decision in the planning material or an inference from codebase convention

## 10. Existing Patterns Reused vs. Deviated From
- Where this feature follows existing codebase conventions (auth, ID generation, rate
  limiting, upload handling) vs. where it introduces something new -- deviations are where
  new risk most often enters, so call them out even if they seem minor

## 11. Open Questions / Assumptions
- Anything planning material left unspecified and the codebase didn't resolve either --
  list it here plainly rather than silently picking an answer. Include enough detail that
  the feature owner can answer with a sentence.

## 12. Abuse/Misuse-Relevant Signals

For use by a downstream security review (e.g. `feature-security-review`) -- each signal is
answered explicitly so the reviewer doesn't have to infer it from prose. Fill in every row;
"No" is a valid and useful answer.

| Signal | Present? | Detail |
|---|---|---|
| Resource exposed by an ID a user could tamper with (IDOR/BOLA surface) | Yes/No | |
| Role/permission field controls access to this feature | Yes/No | |
| Bulk export / batch download / mass-action | Yes/No | |
| User-supplied URL, webhook, or callback | Yes/No | |
| File upload | Yes/No | |
| Renders or executes user-supplied content | Yes/No | |
| Third-party integration or OAuth scope request | Yes/No | |
| Messaging, broadcast, or notification capability | Yes/No | |
| Invite/referral mechanism | Yes/No | |
| LLM or agent with tool/action access | Yes/No | |
| New or changed default (visibility, sharing, permissions) | Yes/No | |
| Automatable at a scale/rate nobody explicitly planned for | Yes/No | |
```

## Notes on filling this in well

- Prefer a specific, checkable fact over a general description everywhere. "Authorization is
  checked" is not useful; "the endpoint calls `assertOwner(reportId, req.user)` before
  returning the report body" is.
- Section 12's table is not a summary of the prose above it -- it's a lookup table a
  reviewer should be able to scan on its own. If a "Yes" row's detail column is empty, go
  back and find the specific mechanism in the sections above rather than leaving it thin.
- Every row in Section 12 is Yes or No -- never "unclear," "TBD," or blank. If a row would
  otherwise be unclear, that's what step 4 of the workflow (asking the user) is for. If it's
  still unresolved after asking, default the row to "Yes" (signal present) rather than "No,"
  since the cost of a reviewer double-checking a non-issue is much lower than the cost of a
  real signal never getting checked at all -- and say why it's uncertain in the Detail column.
- If the codebase wasn't available at all, say so once at the top of the document (in the
  frontmatter's `sources.codebase` field is enough) rather than repeating "no codebase
  provided" in every section -- but every section's confidence label should still reflect
  that everything in it is inference or assumption, not confirmed fact.
- Where an answer came from asking the user directly (rather than from planning material or
  code), label it `[confirmed]` too -- it's now a stated fact -- but note in the prose that it
  came from a direct answer during spec-writing, e.g. "confirmed with feature owner: export
  is scoped to the requester's own data only," so a later reader can tell it wasn't already
  written down anywhere.
