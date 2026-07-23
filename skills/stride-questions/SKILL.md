---
name: stride-questions
description: Generate a draft list of STRIDE-categorized threat-modeling questions with tentative, code-grounded answers, given a DFD Markdown artifact (produced by the dfd-threat-model skill) and the corresponding codebase. Use whenever the user asks to prep for a threat-modeling session, build a STRIDE questionnaire, generate threat-model discussion questions, or wants draft answers to security questions grounded in code before a review meeting. Trigger even if phrased as "help me prep for the threat model review," "what should we ask about this system," or "get me ready for a threat modeling session" without naming STRIDE or DFD explicitly.
---

# STRIDE Question Generator

Takes a `dfd-*.md` artifact (from the `dfd-threat-model` skill) plus the codebase it describes, and produces a draft list of STRIDE-categorized questions a human threat-modeling session should walk through — each with a tentative, code-grounded answer where the code actually shows one, and an honest "unknown, ask a human" where it doesn't. This is **prep material for a live session, not a finished threat model** — say so in your output.

This skill is designed to compose with `dfd-threat-model`: it consumes that skill's structured frontmatter (`trust_zones`, `external_interfaces`, `boundary_crossings`, `nodes`) instead of re-deriving the system's structure from scratch, the same way `dfd-threat-model`'s microservices mode reads a prior run's artifact instead of re-scanning.

## Workflow

### 1. Locate and validate the input DFD artifact

- Require a `dfd-*.md` artifact as input. If none is provided but a codebase is, tell the user this skill expects the `dfd-threat-model` skill's output as input, and offer to run that skill first rather than guessing at system structure from scratch.
- Parse the YAML frontmatter: `trust_zones`, `external_interfaces`, `boundary_crossings`, `nodes`, `assumptions`, `open_questions`, `scanned_commit`.
- Compare `scanned_commit` against the codebase's current HEAD (same check as `dfd-threat-model`'s microservices mode). If they differ, say so explicitly and ask whether to proceed against the possibly-stale artifact or regenerate it first — don't silently treat stale structure as current.

### 2. Apply the STRIDE-per-element mapping

Not every STRIDE category applies to every DFD element type. Use the standard mapping in `references/stride-element-mapping.md` (from classical DFD-based threat modeling methodology) rather than asking all six categories about everything — that produces a bloated, unfocused list. Processes get all six categories; external entities get Spoofing and Repudiation; data stores get Tampering, Repudiation (if no independent audit trail), Information Disclosure, and Denial of Service; data flows/boundary crossings get Tampering, Information Disclosure, and Denial of Service.

### 3. Prioritize by classification tag severity

Work through elements in this order, not file order or alphabetical order:
1. Boundary-crossing edges tagged `[SECRET]`, `[PAYMENT]`, or `[WRITE]` in the source artifact
2. Boundary-crossing edges tagged `[PII]` or `[AUTH]`
3. Remaining boundary crossings
4. Internal-only nodes not involved in any boundary crossing

This mirrors the "quick scan priority" convention from `dfd-threat-model`'s legend — a reviewer's limited session time should hit the highest-consequence questions first.

### 4. Generate specific questions, not generic ones

For each (element, applicable STRIDE category) pair, write a question specific to that element — never a templated generic one. Use `references/question-bank.md` for phrasing patterns per category, but always substitute in the actual node/edge name, file, and classification tag rather than leaving a generic placeholder question. A question like "Could tampering occur?" is useless in a session; "Can `gate_policy.txt` be modified by anyone with general repo write access, or only through the `promote_staged.py` review path?" is usable.

### 5. Attempt a draft answer for every question — grounded, never fabricated

For each question, scan the codebase (starting from the `file`/`line` evidence already in the artifact's `nodes`/`boundary_crossings`, then broadening as needed) for the specific pattern that category asks about:
- **Spoofing** → authentication mechanisms, identity verification, mTLS/cert pinning
- **Tampering** → input validation, integrity checks, checksums, immutability, write-access controls
- **Repudiation** → audit logging, request/action tracing, non-repudiation signing
- **Information Disclosure** → encryption in transit/at rest, access controls, data classification handling
- **Denial of Service** → rate limiting, timeouts, circuit breakers, resource quotas
- **Elevation of Privilege** → least-privilege enforcement, role/permission boundaries, privilege escalation paths

Mark every answer with one of three confidence levels — never present a guess as a finding:
- **Answered** — code evidence directly supports the answer; cite `file:line`.
- **Partial** — some evidence exists but doesn't fully resolve the question; cite what was found and state what's still unclear.
- **Unknown** — no code evidence either way; say so plainly and route it to the live session rather than inventing a plausible-sounding answer.

### 6. Assemble the output document

Structure by STRIDE category (S, T, R, I, D, E) as top-level sections — this matches how threat-modeling sessions are usually run, working category by category rather than element by element. Within each category, list questions in the priority order from step 3. See `references/output-format.md` for the exact template, including the frontmatter block that links back to the source DFD artifact and summarizes how many questions landed in each confidence tier.

Write the result as `dfd-<name>-stride-questions.md`, to whatever output/working location your environment provides for deliverables. This is meant to be read alongside the source `dfd-<name>.md` in the same `docs/threat-model/` folder, not as a standalone document.

Always state alongside the output:
- How many questions are Answered vs. Partial vs. Unknown, so the reader knows how much live-session time this actually saves versus how much is still open
- That this is draft prep material for a human-led session, not a finished threat model or a compliance artifact
