# Abuse/Misuse Case Taxonomy

A checklist of categories to think through during step 4 (novel-case brainstorming) — not a rigid classification every case must fit neatly into. Use this to make sure common angles aren't skipped, not as a form to fill out mechanically.

## Authorization & access control
IDOR/BOLA (Broken Object-Level Authorization), privilege escalation via role/permission field tampering, confused-deputy scenarios (a feature acting on behalf of a user without properly checking that user's actual permissions), horizontal access (same-role, different-tenant) vs. vertical access (lower-role reaching higher-role actions).

## Data exposure & exfiltration
Bulk export/download features used to exfiltrate more data than a role needs, information leakage via error messages or timing differences (e.g., account enumeration), overly broad search/filter features that let one user infer another's private data through aggregation.

## Resource & rate abuse
Unthrottled endpoints enabling scraping, spam, or resource exhaustion; business-logic abuse via automation at a scale the feature wasn't designed for (e.g., an invite/referral system farmed for spam); race conditions in features with a check-then-act pattern (e.g., a discount code redeemable more times than intended due to a TOCTOU gap).

## Trust boundary / input handling
Features accepting a user-supplied URL/webhook/callback (SSRF risk), file upload features (path traversal, malware, unrestricted file type), features that render or execute user-supplied content (XSS, template injection), integrations that trust a third-party payload without independently verifying it.

## Third-party / integration abuse
A feature that grants a third-party integration more access than the specific integration needs, webhook signature verification gaps, OAuth scope creep (an integration requesting broader permissions than its stated purpose).

## Social / anti-abuse
Messaging, broadcast, or notification features used for harassment or spam; impersonation via display-name or profile features with insufficient verification; invite/referral mechanisms abused for spam distribution.

## AI/agent-specific (when the feature involves an LLM or autonomous agent)
Prompt injection via user-supplied content that reaches a model's context, an agent's tool access being broader than the specific feature needs (same shape as the least-privilege question in `stride-questions`' Elevation-of-Privilege section, but asked at design time instead of code-review time), data exfiltration via a model summarizing/relaying content it shouldn't have access to, jailbreak-via-feature (a legitimate-looking feature request that's actually a vector to get the model to violate its own guidelines).

## Insecure defaults & configuration
A feature shipping with an overly permissive default (e.g., "share with anyone with the link" as the default visibility instead of opt-in), a security-relevant setting that's technically available but buried/unclear, so most users never change it from an unsafe default.
