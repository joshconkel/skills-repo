# Severity Assignment Method

Every row needs exactly one severity value from a single consistent scale: **Critical, High,
Medium, Low, Informational**. The sources feeding this table express risk in different,
incompatible shapes -- a likelihood/impact pair, a library pattern's generic
`typical_severity`, a confidence tier, a DFD classification tag -- so this method exists to
convert all of them to the same scale rather than mixing scales row to row, which would make
the table impossible to sort or trust.

## From an abuse-case doc (likelihood + impact given per case)

Combine likelihood (Low/Medium/High) and impact (Low/Medium/High) using this matrix, then
apply the adjustment below:

| | Impact: Low | Impact: Medium | Impact: High |
|---|---|---|---|
| **Likelihood: Low** | Informational | Low | Medium |
| **Likelihood: Medium** | Low | Medium | High |
| **Likelihood: High** | Medium | High | Critical |

**Adjustment:** if the case's own text describes a plausible path to Critical impact even at
Low likelihood (e.g., a low-likelihood SSRF that would reach a cloud metadata endpoint), bump
one level above what the matrix gives rather than mechanically applying the table -- the
matrix is a starting point, not a substitute for reading what the case actually says.

**Do not** just copy the library pattern's `typical_severity` field into the table. That field
describes the pattern in the abstract; the case's feature-specific likelihood/impact (which the
abuse-case doc is required to state, not inherit) is what this table's severity should reflect.

## From a STRIDE questionnaire (confidence tier, no explicit likelihood/impact)

STRIDE questions don't come with a likelihood/impact pair, so derive severity from two things
that are usually available:

1. **The confidence tier itself.** An **Unknown** answer to a question about a high-consequence
   category (see below) is inherently more concerning than a **Partial** answer with some
   mitigating evidence already found — an Unknown genuinely could go either way, so treat it as
   at least as severe as a Partial on the same question, not less.
2. **The classification tag on the underlying boundary crossing**, if the STRIDE questionnaire
   or the source DFD tags it: `[SECRET]`, `[PAYMENT]`, or `[WRITE]` → treat as at least High
   by default; `[PII]` or `[AUTH]` → at least Medium by default; untagged or `[PUBLIC]` →
   default Medium for Unknown, Low for Partial, then adjust from there based on what the
   question is actually asking.

## From a DFD's own `stride_notes`/`reviewer_note`

If the DFD artifact already implies a severity through its language (e.g., "the only path that
changes what this tool will ever detect" implies High -- that's describing a high-consequence
write path), use that framing directly rather than re-deriving from scratch. If the DFD gives
no severity signal at all, fall back to the classification-tag method above.

## General principles across all sources

- **Severity is feature-specific, never pattern-generic.** The same mechanism (say, an
  unvalidated third-party API response) might be Low severity on a feature that only affects a
  local dev tool's diagnostic output, and Critical on a feature that pipes the response into a
  financial transaction. Read what this specific feature does with the data before assigning a
  level.
- **When genuinely torn between two adjacent levels, round up, and say why in the Potential
  Issue cell** if there's room -- a table meant for a review board should err toward
  surfacing things prominently rather than underselling them, since the cost of a reviewer
  double-checking a slightly-overrated row is much lower than the cost of a real risk reading
  as routine.
- **Don't leave a row without a severity.** If there's truly not enough information to assign
  one even directionally, that's itself worth surfacing -- write "Unclear -- needs review input"
  in the cell rather than guessing a specific level with no basis, but treat this as a rare
  exception, not a default escape hatch.
