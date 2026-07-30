# Output Format: STRIDE Risk Table

Write as `<feature-name>-stride-table.md`, to whatever output/working location your
environment provides for deliverables.

```markdown
---
stride_risk_table_artifact_version: 1
feature_name: <name>
generated: <ISO date>
sources_used:
  feature_spec: <path, or "not available">
  abuse_case_review: <path, or "not available">
  dfd_artifact: <path, or "not available">
  stride_questionnaire: <path, or "not available">
summary:
  total_rows: <int>
  by_severity: {critical: <int>, high: <int>, medium: <int>, low: <int>, informational: <int>}
status: draft
---

# STRIDE Risk Table: <Feature Name>

Consolidated working table for a design/security review -- not a final sign-off. Rows sourced
from "Unknown"-confidence STRIDE questions are open questions the review still needs to
resolve, not confirmed findings; that distinction matters more than it looks, since an
Unknown-derived row and a code-confirmed row can sit at the same severity level for very
different reasons. Sources used for this table: <list which of the four were available>.

**Summary: <N> rows -- <C> Critical, <H> High, <M> Medium, <L> Low, <I> Informational.**

| STRIDE Area | Potential Issue | Recommendation | Severity |
|---|---|---|---|
| Spoofing | <specific mechanism, named field/endpoint/entity> | <one concrete action> | <level> |
| Tampering | ... | ... | ... |
| Repudiation | ... | ... | ... |
| Information Disclosure | ... | ... | ... |
| Denial of Service | ... | ... | ... |
| Elevation of Privilege | ... | ... | ... |

## Row provenance

Not part of the table itself (the table above is the deliverable meant to stand alone for a
review board), but keep a short mapping from each row back to its source(s) so the work is
auditable and a later re-run of this skill doesn't have to redo the matching from scratch:

| Row | Source(s) |
|---|---|
| <short row label> | <e.g. "MC-008 (abuse-case doc)" or "STRIDE Tampering Q3 (Unknown)" or "DFD edge e_atlas_anthropic"> |
```

## Notes on filling this in well

- **Order rows by STRIDE letter** (S, T, R, I, D, E), and within a letter, by descending
  severity -- a reviewer working top-to-bottom should hit the highest-consequence items first
  within each category they're discussing.
- **One row, one issue.** Don't combine two distinct mechanisms into a single Potential Issue
  cell just to keep the table short — that's what the splitting guidance in
  `stride-category-mapping.md` is for.
- **The Recommendation cell is an action, not a principle.** "Validate input" is not
  actionable; "Validate the Anthropic API's JSON response against an explicit schema before
  constructing `Finding` objects" is.
- **If a source document was not available**, say so once in the frontmatter and the opening
  paragraph rather than repeating it — but don't pad the table with placeholder rows for
  categories a missing source might have covered. An incomplete table from three sources is
  still more useful than a table that pretends to be complete.
- **The "Row provenance" section is for whoever maintains this table over time**, not for the
  review board reading it fresh — keep it terse, one line per row is enough.
