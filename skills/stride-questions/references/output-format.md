# Output Format

## Frontmatter

```yaml
---
stride_questions_artifact_version: 1
source_dfd_artifact: dfd-<name>.md
source_scanned_commit: <commit SHA from the source artifact>
generated: <ISO date>
summary:
  total_questions: <int>
  answered: <int>
  partial: <int>
  unknown: <int>
---
```

## Body template

```markdown
# STRIDE Threat-Model Questions: <Service Name>

Draft prep material for a human-led threat-modeling session, generated from `dfd-<name>.md`
(scanned at commit `<sha>`). Not a finished threat model — every "Answered" item should still
be spot-checked in the session, and every "Unknown" item needs a human answer.

**Summary: <N> total questions — <A> answered from code, <P> partial, <U> unknown.**

## Spoofing

### [element name] (`file:line`)
**Q:** <specific question>
**A:** *Answered* — <finding, with citation> — OR — *Partial* — <what's known, what's not> — OR — *Unknown* — no code evidence either way; needs a human answer.

(repeat per applicable element, highest classification-severity first)

## Tampering

...

## Repudiation

...

## Information Disclosure

...

## Denial of Service

...

## Elevation of Privilege

...
```

## Worked example (excerpt)

```markdown
## Elevation of Privilege

### Promote Staged -> D2 rules.yaml (write) (`scripts/promote_staged.py`)
**Q:** Can the write path into rules.yaml be reached by anyone other than the intended
rule-maintainer role, given that promote_staged.py writes directly to it with no
additional runtime authorization check?
**A:** *Partial* — the script itself performs no auth check (`scripts/promote_staged.py`,
full file) — whatever gates this is entirely outside the script, in repo-level branch
protection / CODEOWNERS. Could not confirm from code whether that protection exists;
needs a human answer from whoever administers the repo.
```

Note the pattern in the example: the answer is honest about what code *can't* tell you (repo settings aren't in the codebase) rather than assuming a safe answer. That's the difference between a genuinely useful draft and a false sense of coverage.
