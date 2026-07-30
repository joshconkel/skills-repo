# Abuse/Misuse Case Library Schema

The library is a single YAML file, `docs/security/abuse-case-library.yml`, meant to be committed and to grow over time. It has two top-level sections:

```yaml
library_version: 1
last_updated: <ISO date>

patterns:
  # Canonical, human-reviewed patterns. Safe to auto-match against in every run.
  - id: AC-001
    title: <short name>
    type: abuse | misuse
    category: <see taxonomy.md>
    source: <where this pattern originated, e.g. "OWASP API Security Top 10 2023, API1" or "org-discovered, <feature name>" -- always attribute, never leave blank>
    description: >
      Generalized, feature-agnostic description of the pattern -- written so
      it applies to any feature with the right shape, not tied to one
      product's specific field names.
    applicability_signals:
      - <a concrete, checkable feature characteristic>
      - <another one>
    typical_severity: informational | low | medium | high | critical
    typical_mitigations:
      - <generic mitigation approach>
    status: canonical
    first_added: <ISO date>
    last_matched: <ISO date>
    times_matched: <int>
    example_instances:
      - {feature: <name>, repo: <name>, date: <ISO date>}

staged_patterns:
  # Proposed by a run of this skill, not yet reviewed. Do NOT auto-match
  # these against future features until a human promotes them to `patterns`.
  - id: STAGED-<short-slug>
    title: <short name>
    type: abuse | misuse
    category: <see taxonomy.md>
    description: >
      Same format as a canonical pattern -- write it as if it were already
      generalized, since the only thing separating a staged entry from a
      canonical one is human confirmation, not a difference in quality.
    applicability_signals:
      - ...
    typical_severity: ...
    typical_mitigations:
      - ...
    status: staged
    proposed_from: {feature: <name>, repo: <name>, date: <ISO date>}
```

## ID conventions

- Canonical abuse patterns: `AC-NNN` (sequential, never reused even if a pattern is later retired).
- Canonical misuse patterns: `MC-NNN`.
- Staged (unreviewed) patterns: `STAGED-<short-slug>` — no number yet; a number is assigned only at promotion time, so staged entries never collide with canonical numbering.

## Deduplication guidance

Before proposing a new pattern, check it against every existing `patterns` entry (canonical) and every existing `staged_patterns` entry (already-proposed-but-unreviewed) for:

1. **Same underlying mechanism, different wording** — e.g., "exporting another tenant's data via a predictable export-job ID" and "downloading another user's report via a guessable report ID" are the same mechanism (IDOR/BOLA on an export artifact) even though the nouns differ. This is a duplicate, not a new pattern.
2. **Same applicability signals** — if two candidate patterns would trigger on the same feature characteristics, they're likely the same pattern described twice.

When a near-duplicate is found:
- If it matches a **canonical** pattern: don't propose anything new. Instantiate the existing pattern for this feature (per the main workflow, step 3) and add this feature to its `example_instances`, incrementing `times_matched`.
- If it matches an already-**staged** pattern from an earlier run: don't propose a second staged entry. Add this feature as an additional `proposed_from` reference on the existing staged entry instead of duplicating it — this is a useful signal on its own (a pattern proposed independently by two different feature reviews is a stronger candidate for promotion).

Only propose a genuinely new pattern when the mechanism itself — not just the surface details — doesn't match anything already in the library.

## Promotion (human step, not automated by this skill)

This skill only ever writes to `staged_patterns`. Moving an entry from `staged_patterns` to `patterns` (assigning it a real `AC-`/`MC-` number, confirming the generalization holds up across more than one feature) is a deliberate human review step — the same discipline as reviewing a detection-rule draft before it goes live in an automated scanner. Don't skip this by writing directly to `patterns`, even if a staged pattern seems obviously right.
