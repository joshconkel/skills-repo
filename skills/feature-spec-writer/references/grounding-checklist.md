# Codebase Grounding Checklist

A checklist of what to look for during step 2 (codebase exploration) -- not a rigid sequence, and not every item applies to every feature. The goal is to replace generic descriptions ("the API will check permissions") with specific ones ("the API will use the same `requireRole('admin')` middleware already applied to `routes/admin/*.js`"), because that's what makes the spec useful to both an implementer and a downstream security reviewer.

## Auth & authorization model

Look for: middleware/decorators that gate routes (`@login_required`, `requireRole(...)`, an `authorize()` helper), a role/permission enum or table, tenant/org-scoping helpers (a `scopeToOrg(query, user)` pattern, a `WHERE org_id = ?` convention).

Why it matters: a new feature almost never invents its own auth model. Naming the existing mechanism the new feature will (or won't) reuse is one of the highest-value things the spec can do -- it's also exactly what a security reviewer needs to judge whether authorization is actually enforced or just assumed.

## ID generation conventions

Look for: how existing resources get their IDs -- auto-increment integers, UUIDs (`uuid4()`, `gen_random_uuid()`), slugs, short tokens (`nanoid`, `Math.random().toString(36)`).

Why it matters: predictable IDs (sequential integers) on a resource that should be private is a very common finding, and it's only checkable if the spec states the actual scheme rather than saying "the resource will have an ID."

## Comparable existing features

Look for: an existing endpoint or feature that does something structurally similar to the new one (e.g., if the new feature is "share a report," look at how any existing "share X" or "invite to Y" feature is built).

Why it matters: comparable features tell you the conventions (URL structure, response shape, error handling) the new feature will likely follow, which makes the spec's API Surface section concrete instead of speculative.

## Third-party integrations, webhooks, OAuth

Look for: existing webhook receivers (signature verification present or absent), OAuth client code and the scopes it requests, outbound calls to third-party APIs.

Why it matters: if the new feature adds another integration, the spec should say whether it follows the existing verification pattern or introduces a new one -- deviations from an established secure pattern are exactly what a review needs flagged.

## File upload / storage

Look for: existing upload handlers, accepted file types/validation, storage location (local disk, S3-style bucket, signed URLs), any virus/malware scanning step.

Why it matters: file handling is a common trust-boundary category; the spec should state whether the new feature reuses the existing upload path or adds a new one.

## LLM / agent involvement

Look for: prompt templates, a tool-calling/agent framework, anywhere user-supplied content is concatenated into a model's context, anywhere a model's output is used to take an action (send an email, call an API, write to a database) without further validation.

Why it matters: "does this touch an LLM, and if so does the model have tool access" is one of the first questions a modern abuse/misuse review asks, and it's easy to miss if nobody explicitly looked for it.

## Default permission / visibility logic

Look for: how comparable existing resources are created -- what visibility/sharing state they start in, whether that default is hardcoded or configurable, whether it was ever discussed/changed before.

Why it matters: insecure defaults (e.g., "shared with anyone with the link" as the out-of-the-box setting) are a distinct category from access-control bugs -- the code works exactly as designed, the design itself is the issue.

## When the codebase doesn't have an answer

If none of the above turns up anything relevant to a section (e.g., the feature genuinely has no third-party integration), say so plainly in the spec rather than leaving the section blank or padding it with irrelevant detail. An explicit "not applicable" is more useful downstream than silence.
