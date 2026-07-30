---
name: feature-spec-writer
description: Draft a feature spec, PRD, or design doc by grounding it in an actual codebase plus whatever planning material exists (meeting notes, tickets, Slack threads, a half-written PRD). Produces a structured spec naming actual endpoints, data models, ID schemes, roles, and integration points found in the code -- not generic boilerplate -- and flags what's confirmed vs. inferred vs. assumed. Built to be consumed directly by a downstream security review such as feature-security-review -- it ends with an explicit abuse/misuse-signal checklist so a reviewer doesn't have to re-infer basics like "is there a role field" or "does this touch an LLM." Use whenever asked to write a feature spec, draft a PRD, put together a design doc, "spec this out," turn rough notes/tickets/a meeting transcript into a spec, or prep a feature for design/security review -- even without saying "spec" or "PRD", e.g. "write up what this feature does based on the codebase and my notes" or "I need something to hand to security review."
---

# Feature Spec Writer

Turns a codebase plus whatever planning material exists into a structured, concrete feature spec/PRD/design doc -- the kind of artifact a design or security review actually needs, not a generic template with blanks. This skill exists specifically to feed **feature-security-review** (or any similar downstream review): its output format is built so a reviewer can match abuse/misuse patterns against it without first having to reconstruct basic facts about the feature from prose.

## Why grounding in the codebase matters

A feature spec written from planning docs alone tends to describe *intent* ("users can share a report with teammates") without the *mechanics* a security review actually needs ("shared via a `shareToken` query param on `GET /reports/share/{token}`; the token is a 6-character string generated with `Math.random()`"). Those mechanics are almost always sitting in the codebase, even before the new feature is built, because new features nearly always extend existing patterns (the same auth middleware, the same ID scheme, the same upload handler). Reading the code first is what turns a vague spec into one a reviewer can actually use.

## Workflow

### 1. Gather inputs

- **Planning material** (required in some form): a project description document, meeting notes, tickets, Slack/email threads, a rough half-written PRD, or just the user's own verbal description of what the feature should do. If there's truly nothing beyond a one-line description, that's fine -- ask a couple of clarifying questions about scope and intended users rather than inventing a feature's purpose wholesale.
- **Codebase** (strongly recommended): a repo path, or the relevant subset of files/modules the feature will touch. If none is available, say so plainly in the output -- every architectural detail becomes an assumption rather than a grounded fact, and the spec must say so instead of presenting invented mechanics as if they were real.
- **An existing DFD** (`dfd-threat-model` artifact) or `stride-questions` output, if one exists for the system this feature touches: treat this as planning material too, not just a naming-convention reference. A DFD already maps trust zones, data stores, and external entities/integrations -- read it for Section 5 (Data Flows) and Section 6 (Third-Party & Integration Points) directly, and reuse its service/trust-zone names instead of inventing new terminology for the same components. If the new feature adds a flow or entity the DFD doesn't have yet, say so explicitly -- that gap is itself useful information for the security review.

If planning material implies a decision the user hasn't actually made yet (e.g. a Slack thread floated an idea that was never confirmed), treat it as a proposal under discussion, not a settled requirement -- note that distinction in the spec rather than writing it up as fact.

### 2. Explore the codebase for grounding

Before writing a word of the spec, look for the items below (`references/grounding-checklist.md` has the full list with concrete things to grep for and why each matters):

- The auth/authorization model already in use -- the new feature almost certainly reuses this rather than inventing its own.
- ID generation conventions for existing resources (sequential integers, UUIDs, slugs) -- new resources typically follow the existing convention.
- Existing endpoints/features similar in shape to the new one, to infer naming and structural conventions.
- Existing third-party integration / webhook / OAuth code, if the new feature touches an integration.
- Existing file upload/storage code, if relevant.
- Any existing LLM/agent code (prompt templates, tool-calling frameworks, agent scaffolding) -- relevant if the new feature involves one.
- Existing default-permission/visibility logic for comparable resources.

Cite what you find (file paths, function/route names) so claims in the spec are traceable, and so it's obvious which parts of the spec are observed fact versus inference versus assumption.

### 3. Synthesize the feature's purpose and scope from planning material

Extract: the problem being solved, the proposed solution, who the intended users/roles are, and what's explicitly out of scope. Where the planning material is vague or silent on something the spec needs (which roles can use this, what the default sharing setting should be), do not invent an answer -- note it as an open question in the spec's final section. If the codebase makes a reasonable default obvious (every other comparable resource in this codebase defaults to private, say), it's fine to propose that as an inference, but label it as an inference, not a decision that's already been made.

### 4. Resolve consequential unknowns by asking, not guessing

After steps 2-3, some things will still be undetermined even with codebase + planning material in hand. Split these into two buckets:

- **Safe to infer silently**: cosmetic or low-stakes details where the codebase convention is unambiguous (e.g. every existing resource uses UUIDs, so this one probably will too). Label these `[inferred]` in the spec and move on -- don't interrupt the user for these.
- **Consequential**: anything that would flip a Section 12 signal-checklist row, change who can access what, or change a security-relevant default -- and that neither the code nor the planning material actually answers. Examples: whether export includes other users' data or just the requester's own; whether a new integration is read-only or read-write; what the default visibility of a newly-shared resource is; whether an LLM in the loop gets tool/action access or is read-only. Guessing here doesn't save time -- it just moves the guess downstream to a reviewer who has less context than you do right now.

For the consequential bucket, ask the user directly, batched into one short round of specific questions rather than trickling them out one at a time. Prefer questions answerable in a phrase or a pick from a couple of options over open-ended ones -- if the environment offers a lightweight way to present a few tappable choices, use it for these; otherwise ask them plainly in your reply. Only fall back to recording something as an `[assumption]`/open question if the user genuinely doesn't know either (e.g. it's a product decision nobody's made yet) -- in that case still make your best defensible call for the Section 12 table (see below) rather than leaving a row blank.

### 5. Assemble the spec

Follow `references/spec-template.md`. It's structured so each section maps onto a category a downstream abuse/misuse review checks (authz, data exposure, third-party/webhook, file handling, AI/agent involvement, defaults). The template's final section is a structured signal checklist -- fill in every row with **Yes or No, never blank or "unclear."** A clear "No" is more useful to a reviewer than a missing row, since a missing row reads as "not checked" rather than "checked, not applicable." If a row is still genuinely unresolved after steps 2-4, answer it with the more conservative option (i.e. mark the signal as present) and explain the uncertainty in that row's Detail column and in Section 11 -- a false alarm costs a reviewer a few minutes; a missed signal costs a real gap in the review.

### 6. Output

Write the document as `<feature-name>-spec.md`. Alongside it, tell the user:

- Which sections are grounded in actual code (with citations), which are synthesized from planning material, and which are open questions/assumptions -- don't let these blur together.
- That this is a draft meant as input to a design/security review, not a final decision record.
- That the document is formatted to be handed directly to a downstream abuse/misuse review such as `feature-security-review`, if that's a natural next step.
