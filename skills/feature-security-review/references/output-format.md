# Output Format: Feature-Specific Review Document

Write as `<feature-name>-abuse-cases.md`, to whatever output/working location your environment provides for deliverables.

```markdown
---
feature_review_artifact_version: 1
feature_name: <name>
library_version_used: <library_version from the library file at time of review>
generated: <ISO date>
summary:
  total_cases: <int>
  reused_from_library: <int>
  newly_proposed: <int>
---

# Feature Security Review: <Feature Name>

Draft abuse/misuse case list for a design/security review. Not a finished sign-off --
every case here should be discussed, and every `NEW` case needs human confirmation
before it's promoted into the shared library for future reviews to benefit from.

**Summary: <N> cases -- <R> reused from the existing library, <P> newly proposed.**

## Abuse Cases

### [AC-001] IDOR via predictable resource identifier
**Scenario:** <feature-specific instantiation -- name the actual resource, actual ID
scheme, actual endpoint from the spec, not a generic restatement of the pattern>
**Likelihood:** <low|medium|high, feature-specific judgment>
**Impact:** <what's actually exposed/altered for this feature specifically>
**Mitigation:** <specific to this feature, informed by the pattern's typical_mitigations>
**Library reference:** AC-001 (reused; times_matched incremented)

### [NEW] <short title>
**Scenario:** <specific to this feature>
**Likelihood:** ...
**Impact:** ...
**Mitigation:** ...
**Library reference:** Proposed as new pattern `STAGED-<slug>` -- not yet in any prior
review; flagged for human review before promotion.

(repeat per case, grouped Abuse Cases then Misuse Cases)

## Misuse Cases

...

## Cases considered but not applicable

Briefly note any library patterns whose `applicability_signals` were checked but didn't
match this feature -- this isn't required in the doc, but including a short list here
makes clear the library was actually consulted, not skipped.
```

## Notes on writing scenarios well

- Name the actual field, endpoint, or UI element from the spec. "An attacker could access another user's data" is not a scenario; "An attacker changes `reportId` in `GET /reports/{reportId}` from their own sequential ID to another tenant's, and the endpoint only checks that the requester is authenticated, not that they own that report" is a scenario.
- Likelihood and impact are feature-specific judgments, not properties of the abstract pattern — the same IDOR pattern might be high-likelihood/high-impact on a financial-data feature and low-impact on a feature exposing only non-sensitive metadata. Don't just copy `typical_severity` from the library entry without thinking about this specific feature.
- If the spec doesn't have enough detail to judge likelihood/impact for a case, say so and flag it as a question for the spec's author rather than guessing.
