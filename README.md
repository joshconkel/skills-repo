# Skills Library

Internal library of reusable [Agent Skills](https://agentskills.io) — self-contained packages of instructions, templates, and reference material that teach an AI coding/chat agent domain-specific expertise. Each skill lives in its own subfolder under `skills/` and can be consumed independently.

Skills here follow the open Agent Skills standard, so anything added to this repo works, without modification, across Claude, Claude Code, GitHub Copilot, Codex, Glean, Cursor, and other compatible hosts.

## Repository structure

```
.
├── README.md
└── skills/
    └── dfd-threat-model/
        ├── SKILL.md
        └── references/
            ├── interactive-html-output.md
            ├── mermaid-artifact-output.md
            ├── trust-boundaries.md
            ├── legend.md
            ├── example-output.md
            ├── stride-notes.md
            └── microservices.md
```

Each new skill gets its own top-level folder under `skills/` — nothing shared between them beyond this README. A skill folder always contains:

- **`SKILL.md`** (required) — YAML frontmatter with `name` and `description`, followed by the instructions. The `description` is the only part of the skill that's always loaded into an agent's context, and it's what drives whether the skill triggers at all — write it with concrete trigger phrases, not just a summary.
- **`references/`** (optional) — supporting Markdown files loaded only when the skill is actually in use (progressive disclosure). Also commonly seen in other skills: `scripts/` for executable helpers and `assets/` for templates/fonts/binaries the skill's output depends on.

## Skills in this repo

| Skill | Description |
|---|---|
| [`dfd-threat-model`](skills/dfd-threat-model/SKILL.md) | Generates a draft Data Flow Diagram (Yourdon-DeMarco notation) for security threat-modeling, from a codebase or set of microservices plus project docs. Produces an interactive HTML diagram and a portable Mermaid artifact meant to be committed alongside the scanned code. |
| [`stride-questions`](skills/stride-questions/SKILL.md) | Takes a `dfd-threat-model` artifact plus the codebase it describes and generates a draft STRIDE-categorized question list with tentative, code-grounded answers — prep material for a live threat-modeling session, not a finished threat model. Composes directly with `dfd-threat-model`'s output. |
| [`feature-security-review`](skills/feature-security-review/SKILL.md) | Reviews a feature spec/PRD for abuse cases (deliberate misuse) and misuse cases (unintended harm from normal usage) before code exists. Matches against a growing, shared `docs/security/abuse-case-library.yml` inventory, reuses what applies, and stages genuinely new patterns for human review before they become canonical — so review #10 benefits from everything found in reviews #1–9. |

## Adding a new skill

1. Create `skills/<skill-name>/SKILL.md` with YAML frontmatter (`name`, `description`) and the instructions.
2. Add any supporting files under `skills/<skill-name>/references/`, `scripts/`, or `assets/` as needed — keep `SKILL.md` itself under ~500 lines and push detail into reference files.
3. Make the `description` field specific and a little "pushy" about when to trigger — agents tend to under-trigger skills with vague descriptions. Include concrete phrases a user might actually say.
4. Test the skill against a few realistic prompts before committing, ideally with more than one host (a skill that only works in one agent isn't portable) and against at least one no-network sandbox, since some hosts (Glean, some Copilot/Codex cloud sandboxes) run with restricted or no outbound internet access.
5. Update the table above.

## Using a skill from this repo

**Claude / Claude Code**: copy or symlink the skill folder into `.claude/skills/<skill-name>/` in the target repo, or upload the folder as a `.zip`/`.skill` file directly in claude.ai.

**GitHub Copilot**: copy or symlink into `.github/skills/<skill-name>/` (Copilot also auto-detects `.claude/skills/`, so a repo already set up for Claude Code needs no extra work).

**Codex**: copy or symlink into `.agents/skills/<skill-name>/` (project scope, scanned upward to the repo root) or `~/.codex/skills/<skill-name>/` (personal scope).

**Glean**: **Settings → Skills → + Add Skill → Import from GitHub**, then paste a subtree URL pointing at the specific skill, e.g. `https://github.com/<org>/<this-repo>/tree/main/skills/dfd-threat-model`. Use a branch or tag URL, not a commit permalink, so Glean's daily sync can keep pulling updates.

A single skills folder can also be symlinked across multiple tool-specific locations in the same target repo (`.claude/skills`, `.github/skills`, `.agents/skills`) so every tool picks up the same source of truth without duplicating files.

## Notes on portability

- Avoid hardcoding any single host's sandbox paths or tool names in a `SKILL.md` — describe actions generically ("write the output file to wherever your environment provides for deliverables") so the skill works unmodified across hosts with different tool sets and filesystem conventions.
- If a skill's output depends on any external resource (a CDN script, a live API), document a fallback for hosts with no outbound internet access, and say so explicitly in the skill's instructions rather than letting it fail silently.
- Keep skills read-only with respect to the codebases they analyze unless a skill's entire purpose is to make changes — say so explicitly in `SKILL.md` either way.
