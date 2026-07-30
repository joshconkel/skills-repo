---
name: stride-risk-table
description: Consolidate the outputs of feature-spec-writer, feature-security-review, dfd-threat-model, and/or stride-questions -- in whatever combination is available -- into a single flat STRIDE risk table with exactly four columns -- STRIDE Area, Potential Issue, Recommendation, Severity -- one row per finding. Use whenever the user asks for a STRIDE table, a risk register, a consolidated threat-model table, "STRIDE area/issue/recommendation/severity" in table form, or wants the findings from a spec/abuse-case review/DFD/STRIDE questionnaire pulled into one summary table for a security review or stakeholder handoff. Trigger even without the words "STRIDE" or "table" -- e.g. "can you pull all this into one findings table" or "I need something I can hand to the review board with severity ratings."
---

# STRIDE Risk Table

Consolidates whatever threat-modeling artifacts already exist for a feature -- a spec
(`feature-spec-writer`), an abuse/misuse case review (`feature-security-review`), a DFD
(`dfd-threat-model`), a STRIDE questionnaire (`stride-questions`) -- into one flat table a
review board or stakeholder can scan in a few minutes: **STRIDE Area | Potential Issue |
Recommendation | Severity**, one row per finding. This is the capstone of the pipeline, not a
replacement for any of the documents it draws from -- it doesn't re-derive threats from
scratch, it harvests and normalizes findings that already exist elsewhere.

## Why a fourth skill, not just a bigger stride-questions

Each upstream document is optimized for a different moment: a spec is written to inform a
design discussion, an abuse-case review is written to be discussed case-by-case, a DFD is
drawn for a human to trace visually, and a STRIDE questionnaire is built to be worked through
category-by-category in a live session. None of them is built to be skimmed as a single flat
list ranked by what matters most -- which is exactly what a review board or an executive
stakeholder actually wants. Rather than bolt a table onto one of those documents and distort
its actual purpose, this skill's only job is producing that flat view.

## Workflow

### 1. Gather whatever inputs exist

None of the following are individually required -- take whatever combination is available for
this feature, and say explicitly which ones you used and which weren't found:

- **Feature spec** (`<feature>-spec.md` from `feature-spec-writer`) -- Section 12's
  signal checklist is a useful backstop in step 2.
- **Abuse/misuse case review** (`<feature>-abuse-cases.md` from `feature-security-review`,
  plus the `docs/security/abuse-case-library.yml` it drew from) -- usually the richest single
  source, since each case already has a scenario, likelihood, impact, and mitigation.
- **DFD artifact** (`dfd-<n>.md` from `dfd-threat-model`) -- boundary-crossing edges already
  carry `stride_notes`/`reviewer_note` fields, which are pre-tagged STRIDE-flavored concerns.
- **STRIDE questionnaire** (`dfd-<n>-stride-questions.md` from `stride-questions`) -- already
  organized by STRIDE category with a confidence tier (Answered/Partial/Unknown) per question.

If none of these exist yet, say so and ask whether to run one of the upstream skills first
(usually `feature-security-review`, since it produces the richest per-finding detail) rather
than inventing findings with nothing to ground them in.

### 2. Extract candidate rows from each source available

- **From the abuse-cases doc:** every case (reused-from-library or `NEW`) is a candidate row.
  Its category (from the library pattern's `category` field, or the taxonomy category assigned
  to a `NEW` case) maps to a STRIDE letter via `references/stride-category-mapping.md`.
- **From the STRIDE questionnaire:** every question whose grounded answer reveals an actual or
  unresolved risk is a candidate row -- its STRIDE category is already the section it's filed
  under. A confidently-**Answered** question that confirms a control genuinely is in place is
  not a finding and does not become a row; only include Answered questions when the answer
  itself is the bad news (e.g., "Answered -- no, there is no rate limiting").
- **From the DFD artifact:** every boundary-crossing edge's `stride_notes`/`reviewer_note` is
  itself a pre-tagged concern -- fold it in directly, using whichever STRIDE letter(s) that
  field names.
- **From the feature spec's signal checklist** (if present): cross-check every "Yes" row
  against everything gathered above. A "Yes" signal with no corresponding row anywhere is a
  gap worth a quick look -- either the other sources missed something, or it's genuinely a
  non-issue for this feature once you look closer. Add a row only in the former case.

### 3. Deduplicate across sources

The same underlying issue often surfaces more than once -- an abuse-case doc's reused pattern
and a STRIDE question about the same boundary crossing are frequently the same finding wearing
two hats. Merge into a single row, keep the sharpest scenario description, and combine
citations from both sources rather than producing near-duplicate rows that inflate the count
without adding information.

### 4. Assign one STRIDE category and one severity per row

- **STRIDE category:** use the primary letter from `references/stride-category-mapping.md`. If
  a finding genuinely bundles two independent threat mechanisms (not just an ambiguous
  mapping), split it into two rows instead of forcing one label to cover both.
- **Severity:** derive it using `references/severity-method.md` -- don't copy a library
  pattern's `typical_severity` wholesale, since the same underlying pattern can be low severity
  on one feature and critical on another depending on what's actually exposed here.

### 5. Write each row concretely

- **Potential Issue:** name the actual mechanism (the specific field, endpoint, boundary
  crossing, or code path) -- never a generic restatement of the STRIDE category. "Tampering
  could occur" is not a usable row; "The Anthropic API's JSON response is parsed into `Finding`
  objects with no schema validation" is.
- **Recommendation:** one concrete, actionable step, not a pasted-in generic best-practices
  list. Where multiple sources suggested different mitigations for the same row, use the most
  specific one and fold any others in briefly rather than listing all of them.

### 6. Assemble the table

Exactly four columns, in this order: **STRIDE Area | Potential Issue | Recommendation |
Severity**. Group rows by STRIDE area in the canonical S-T-R-I-D-E order so a reader can scan
by category rather than by whichever source happened to surface each finding first. See
`references/output-format.md` for the exact template, including the short preamble that states
which source documents were available and which weren't.

Write the result as `<feature-name>-stride-table.md`.

Always state alongside the output:

- Which of the four possible upstream documents were actually available and used -- a table
  built only from an abuse-cases doc (no DFD, no STRIDE questionnaire) is less complete than
  one built from all four, and the reader should know which situation they're in.
- That this is a consolidated working table for a design/security review, not a final sign-off,
  and that rows sourced from "Unknown"-confidence STRIDE answers are open questions for the
  review to resolve, not confirmed findings.
