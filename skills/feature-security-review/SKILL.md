---
name: feature-security-review
description: Review a feature spec/PRD/design doc for security before it ships, by drafting abuse cases (deliberate misuse by an attacker) and misuse cases (unintended harm from normal-looking usage). Matches the feature against a growing, reusable library of abuse/misuse patterns, reuses what applies, and proposes new patterns for anything not yet in the library. Use whenever the user asks to security-review a feature spec, generate abuse cases, think through misuse cases, "what could go wrong with this feature," or prep for a design/security review of a new feature. Trigger even without the words "abuse case" or "misuse case" — "how could someone exploit this" or "red-team this feature idea" both apply.
---

# Feature Security Review

Reviews a feature spec — before code exists, ideally — and drafts **abuse cases** (a malicious actor deliberately misusing the feature) and **misuse cases** (a normal-looking user causing harm through negligence, automation, or an unintended interaction the spec didn't anticipate). This is draft prep for a design/security review, not a finished sign-off — say so in your output.

**The central design goal of this skill is a growing inventory, not a one-off list.** Every run reads an accumulated library of abuse/misuse patterns discovered across past reviews, reuses whichever apply to the current feature, and proposes new patterns for anything genuinely novel — so the tenth feature reviewed benefits from the first nine, and the org builds a real taxonomy of "things our products get abused for" instead of re-deriving it from scratch every time.

## Abuse case vs. misuse case

- **Abuse case**: an actor deliberately exploits the feature for a purpose it wasn't designed for, usually adversarially (e.g., using a password-reset flow to enumerate valid email addresses).
- **Misuse case**: harm from usage that isn't necessarily malicious — automation/scale nobody planned for, a legitimate credential used carelessly, a feature working exactly as designed but with a consequence nobody thought through (e.g., a bulk-export feature routinely used by an insider to exfiltrate more data than their role needs, with no malicious intent required for it to still be a problem).

Both matter. A review that only considers attackers misses the misuse cases that are often more likely to actually happen.

## Workflow

### 1. Gather inputs

- **Feature spec/PRD/design doc** (required). If none is provided, ask for it — don't guess at a feature's mechanics from a one-line description.
- **The abuse/misuse case library** (see step 2) — required for this skill's core value; without it, this degrades into a one-off brainstorm with no accumulation.
- **Optional**: a `dfd-threat-model` artifact and/or `stride-questions` output for the system this feature belongs to, if one exists — useful for grounding which trust zone the feature sits in, but not required, since feature review often happens pre-implementation, before there's code to diagram.

### 2. Load the abuse/misuse case library

Look for `docs/security/abuse-case-library.yml` in the target repo or org. **This is the artifact meant to accumulate across every run of this skill, the same way `dfd-threat-model`'s `.md` artifacts accumulate per-service** — read it back in, don't re-derive from scratch.

- If it exists: parse it per `references/library-schema.md`.
- If it doesn't exist yet: initialize it from `references/seed-library.md` (a starter set of well-known abuse/misuse patterns spanning common categories), and tell the user this is the first run — future runs will build on this.

### 3. Match the feature against existing library patterns

For every `canonical` pattern in the library, check its `applicability_signals` against what the feature spec actually describes (does it expose a resource by ID? accept a user-supplied URL/webhook? support bulk export? have a role/permission field? integrate a third party? involve an LLM/agent with tool access?). Where a pattern applies, instantiate it as a feature-specific case — don't just cite the pattern generically, make it concrete to this feature (per `references/output-format.md`).

### 4. Brainstorm novel cases specific to this feature

After exhausting library matches, think through the feature's actual mechanics for anything the library doesn't cover — new interaction patterns, new data flows, anything specific to what this feature uniquely does. Use the category list in `references/taxonomy.md` as a checklist to make sure common angles (authz, data exposure, resource abuse, trust-boundary/input, third-party/webhook, social/anti-abuse, AI/agent-specific) aren't skipped, but don't force a case into a category it doesn't fit.

### 5. Deduplicate before proposing new library entries

Before treating a novel case as a new pattern, check it against existing library entries for near-duplication (same underlying mechanism, different surface wording) per `references/library-schema.md`'s dedup guidance. If it's a variant of an existing pattern, bump that pattern's `times_matched`/`example_instances` instead of creating a duplicate — an inventory that fills up with near-identical entries stops being useful. Only genuinely new mechanisms become new proposed patterns.

### 6. Assemble both outputs

Every run produces **two** files:

1. **Feature-specific review document** (`<feature-name>-abuse-cases.md`) — the draft list of abuse/misuse cases for this specific feature, each citing which library pattern it came from (or flagged `NEW`), with a draft severity/likelihood and mitigation suggestion. Per `references/output-format.md`.
2. **Updated library file** (`docs/security/abuse-case-library.yml`) — existing canonical patterns with `times_matched`/`example_instances` updated for anything matched in this run, plus any genuinely new patterns appended under `staged_patterns`, **not** `patterns` — new entries need a human to confirm the generalization is right before they become canonical, the same review-before-merge discipline as a rules-staging pipeline for any other detection library. Don't self-promote new entries into canonical status.

Always state alongside the output:
- How many cases were reused from the library vs. newly proposed, so the user can see the library's payoff growing over runs
- That this is draft prep for a design/security review, not a finished sign-off
- That any `staged_patterns` need human review before they're merged into `patterns` for future runs to benefit from
