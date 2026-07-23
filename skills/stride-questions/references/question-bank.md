# Question Bank: Phrasing Patterns per STRIDE Category

These are patterns to adapt, not fill-in-the-blank templates to leave generic. Always substitute the real node/edge name, file path, and classification tag — a question that could apply to any system in the world is a sign the pattern wasn't specialized enough.

## Spoofing (external entities, processes)

Pattern: *Can [entity/process] be impersonated when it [does X]?*

- "Can a request claiming to be from `[external entity]` be forged, or is there mutual authentication (mTLS, signed requests, API key validation) on `[edge]`?"
- "Does `[process]` verify the identity of `[external entity]` before acting on its input, or does it trust the network path alone?"

## Tampering (processes, data stores, data flows)

Pattern: *Can [data/config] at [location] be modified by someone other than the intended writer, and would that be caught?*

- "Can `[data store]` be modified by any actor other than `[process]`, and if so, is that write path reviewed (PR/CODEOWNERS) the same way the primary path is?"
- "Is `[data flow]` integrity-checked in transit (TLS, signature, checksum), or would a MITM-modified payload be processed without detection?"
- "If an unpinned/unverified external fetch (e.g. `[specific fetch found in code]`) is later corrupted upstream, what downstream logic trusts that data without re-validation?"

## Repudiation (processes, external entities, conditionally data stores)

Pattern: *If [actor] does [action], is there a durable, attributable record of it?*

- "If `[external entity]` triggers `[process]`, is that invocation logged with enough detail (who, when, what) to reconstruct it after the fact?"
- "Does `[data store]` have its own change history, or does its audit trail depend entirely on `[process]` logging correctly — and what happens if that process fails silently?"

## Information Disclosure (processes, data stores, data flows)

Pattern: *Who can read [data] at [location], and is that access narrower than who technically can reach it?*

- "`[edge]` is tagged `[SECRET]`/`[PII]`/`[PAYMENT]` — is that data encrypted at rest in `[data store]`, or in transit across `[edge]`, or both?"
- "Does `[process]` log or echo back any part of `[classified data]` in error messages, stack traces, or CI console output?"
- "Is access to `[data store]` scoped narrower than 'anyone with repo/cluster access,' given what it holds?"

## Denial of Service (processes, data stores, data flows)

Pattern: *What happens to [process/store] under load, retry storms, or a slow/failed dependency?*

- "Does `[process]` have a timeout and retry/backoff policy when calling `[external dependency]`, or can a hung call block the whole pipeline?"
- "Is there a rate limit or queue depth cap on `[edge]`, or could a burst of requests exhaust `[data store]`/`[process]`?"

## Elevation of Privilege (processes only)

Pattern: *Can [actor] reach a higher-privilege action than they're supposed to, via [process]?*

- "Does `[process]` run with more privilege than the specific action it performs requires (e.g. broad DB write access for a read-only operation)?"
- "Can the write path into `[security-relevant config, e.g. gate_policy.txt / rules.yaml]` be reached by anyone other than the intended reviewer/maintainer role?"
- "If `[process]` is compromised, what is the actual blast radius — does it have standing access to systems it doesn't need for its normal function?"
