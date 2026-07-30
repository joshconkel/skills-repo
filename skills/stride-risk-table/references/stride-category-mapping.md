# Taxonomy-to-STRIDE Mapping

Abuse/misuse cases (from `feature-security-review`'s taxonomy) and STRIDE categories are two
different lenses on the same underlying risks -- one organized by what the feature does
(authz, data exposure, resource abuse...), the other by what an attacker/failure mode achieves
(spoof, tamper, repudiate...). This table gives the primary STRIDE letter for each taxonomy
category, plus common secondary mappings for cases that don't fit cleanly into one box.

| Taxonomy category | Primary STRIDE | Common secondary | Notes |
|---|---|---|---|
| Authorization & access control | Elevation of Privilege | Spoofing (session/credential issues), Repudiation (broken auth = no reliable actor identity for logs) | IDOR/BOLA and broken function-level auth are classic EoP. Session fixation and credential stuffing lean Spoofing instead. |
| Data exposure & exfiltration | Information Disclosure | Repudiation (when the gap is "no log of who accessed/exported," not the exposure itself) | If the case is about *missing audit trail* for a sensitive action rather than the exposure mechanism itself, file it under Repudiation instead. |
| Resource & rate abuse | Denial of Service | Elevation of Privilege (race conditions that let an action exceed its intended scope, e.g. a TOCTOU discount-code redemption) | Most resource/rate cases are cleanly DoS; TOCTOU-style races are the main exception since the abuse is a scope violation, not an exhaustion. |
| Trust boundary / input handling | Tampering | Spoofing (SSRF making the server impersonate a trusted internal caller), Elevation of Privilege (injection that reaches a privileged context) | Classic injection (SQL/command/template) is Tampering with the query/command structure. SSRF is Tampering with the *destination* the server trusts. |
| Third-party / integration abuse | Tampering (unsafe consumption of third-party data) | Information Disclosure (integration granted more access/data than needed), Spoofing (webhook signature gaps) | Split into two rows if a single integration has both an over-broad-access issue *and* an unvalidated-payload issue -- they're independent findings. |
| Social / anti-abuse | Spoofing (impersonation) | Repudiation (messaging abuse with no sender accountability), Denial of Service (notification/messaging floods) | Depends heavily on the specific mechanism; read the case's actual scenario rather than defaulting to one letter. |
| AI / agent-specific | Varies by mechanism -- see below | | This category spans more STRIDE letters than any other; don't default to one. |
| Insecure defaults & configuration | Varies by what the default exposes -- see below | | A default only becomes a STRIDE finding once you know what it defaults to; the category itself isn't one STRIDE letter. |

## AI/agent-specific: mapping by mechanism, not category

"AI/agent-specific" is a taxonomy category, not a STRIDE category, and its cases map to
different letters depending on the actual mechanism:

- **Prompt injection aimed at manipulating a model's output/verdict** → Tampering (the
  model's reasoning process is the thing being tampered with) with an Elevation of Privilege
  secondary (if the manipulated verdict grants something -- e.g. a downgraded severity rating,
  a bypassed check -- that the content shouldn't be able to grant itself).
- **An agent/model with tool access broader than the feature needs** → Elevation of Privilege.
- **Data exfiltration via a model relaying or summarizing content it shouldn't have access
  to, or via a feature that inherently sends first-party data to a third-party model
  provider** → Information Disclosure.
- **Jailbreak-via-feature** (a legitimate-looking request that's actually a vector to get the
  model to violate its own guidelines) → Tampering, on the same reasoning as prompt injection
  above.

## Insecure defaults & configuration: mapping by what's exposed

Same principle -- look at what the insecure default actually does:

- A permissive **visibility/sharing** default → Information Disclosure.
- A **verbose error/debug** default → Information Disclosure (if it leaks data) with a
  Repudiation secondary if it also obscures what actually happened.
- A default that **skips an authorization check** unless explicitly configured otherwise →
  Elevation of Privilege.
- A default with **no rate limit/cap** → Denial of Service.

## When a DFD's own `stride_notes` already names a letter

If a boundary-crossing edge from a `dfd-threat-model` artifact already has `stride_notes`
naming a STRIDE category directly (e.g. `"Tampering — unpinned fetch, no checksum"`), use that
letter as-is rather than re-deriving it from the taxonomy mapping above -- the DFD's own
annotation is already the authoritative source for that finding.

## Splitting vs. picking one

Only split a single case into two rows when it represents two genuinely independent threat
mechanisms (e.g., a third-party integration that both over-shares data *and* trusts the
integration's response without validation). Don't split just because a case has a plausible
secondary mapping -- pick the primary letter and move on. Forcing every ambiguous case into two
rows produces a bloated table that's harder to scan, which defeats this skill's entire purpose.
