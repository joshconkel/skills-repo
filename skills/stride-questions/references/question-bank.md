# Question Bank: Phrasing Patterns per STRIDE Category

These are patterns to adapt, not fill-in-the-blank templates to leave generic. Always substitute the real node/edge name, file path, and classification tag — a question that could apply to any system in the world is a sign the pattern wasn't specialized enough.

Each category below has **general patterns** (apply almost anywhere) followed by **context-specific variants** for common element shapes: web/API endpoints, data stores, async/queue systems, third-party/webhook integrations, CI/CD pipelines, cloud/IAM, and AI/LLM/agent components. Use whichever variant actually matches the element in front of you — don't force an AI-specific question onto a plain CRUD endpoint, or vice versa.

## Spoofing (external entities, processes)

General pattern: *Can [entity/process] be impersonated when it [does X]?*

- "Can a request claiming to be from `[external entity]` be forged, or is there mutual authentication (mTLS, signed requests, API key validation) on `[edge]`?"
- "Does `[process]` verify the identity of `[external entity]` before acting on its input, or does it trust the network path alone?"
- "If `[process]`'s credential/token is leaked, what would an attacker be able to impersonate it into doing, and would anything detect the impersonation?"
- "Does `[process]` distinguish between 'authenticated' and 'authorized as this specific caller,' or does any valid credential get treated the same regardless of whose it is?"

**Web/API endpoint variant:**
- "Is there a rate limit or lockout on failed authentication attempts against `[endpoint]`, or can credentials/tokens be brute-forced or stuffed without friction?"
- "Are API keys/tokens for `[endpoint]` scoped per-client, or is a single shared credential used across multiple legitimate callers (making the actual caller unattributable)?"

**Third-party/webhook variant:**
- "Does `[process]` verify the signature on incoming webhooks from `[external entity]`, or does it trust any POST to that endpoint as genuinely from the provider?"
- "If the webhook secret for `[external entity]` were guessed or leaked, could an attacker send forged events that `[process]` would act on?"

**CI/CD pipeline variant:**
- "Can a pipeline run be triggered by someone other than the expected trigger (a forked PR, a replayed webhook, a manually re-run job) and still be treated as if it came from `[repo/branch]`?"

**AI/LLM/agent variant:**
- "Can user-supplied content reaching `[process]`'s prompt/context be crafted to impersonate a system instruction or a different, higher-trust user's input?"
- "If `[process]` acts on behalf of a user via an agent/tool-calling loop, does the tool layer verify which user's authority it's actually operating under, or does it inherit whatever the agent's own service credential allows?"

## Tampering (processes, data stores, data flows)

General pattern: *Can [data/config] at [location] be modified by someone other than the intended writer, and would that be caught?*

- "Can `[data store]` be modified by any actor other than `[process]`, and if so, is that write path reviewed (PR/CODEOWNERS) the same way the primary path is?"
- "Is `[data flow]` integrity-checked in transit (TLS, signature, checksum), or would a MITM-modified payload be processed without detection?"
- "If an unpinned/unverified external fetch (e.g. `[specific fetch found in code]`) is later corrupted upstream, what downstream logic trusts that data without re-validation?"
- "Does `[process]` accept extra/unexpected fields in a write request and bind them directly to a model (mass assignment), or is there an explicit allow-list of writable fields?"
- "Is there a check-then-act gap anywhere in `[process]`'s handling of `[data store]` that a race condition could exploit (e.g., a value read, decided on, then written back without a lock)?"

**Web/API endpoint variant:**
- "Does `[endpoint]` validate the *type and range* of every input field server-side, or does it rely on client-side validation that an attacker can simply bypass?"
- "If `[endpoint]` accepts a client-supplied price/quantity/discount value instead of deriving it server-side, can that value be tampered with to alter the transaction's outcome?"

**Data store variant:**
- "Does `[data store]` have any integrity constraint (checksum, signature, immutability flag) on its most security-relevant fields, or is a direct database write indistinguishable from a write through `[process]`'s intended path?"
- "If `[data store]` is restored from a backup or migrated, is there any verification that the restored data matches what was actually written, or could a stale/tampered backup silently become authoritative?"

**Async/queue variant:**
- "Can a message on `[queue/topic]` be replayed, reordered, or have its payload altered in transit, and would the consuming process detect that?"
- "Does the consumer of `[queue/topic]` trust the message's claimed source/type field, or does it independently verify the message actually originated from the expected producer?"

**CI/CD pipeline variant:**
- "Can pipeline configuration (`[config file]`) be modified by a PR from an external contributor before it's reviewed, potentially altering what the pipeline does on merge?"
- "Does the build process pin dependencies to specific verified versions/hashes, or could a compromised upstream package silently change what gets built?"

**AI/LLM/agent variant:**
- "Can content that reaches `[process]`'s model context (a document, a tool result, a retrieved record) contain instructions that alter the model's behavior for this or a later turn (prompt injection via data, not just via the direct user message)?"
- "If `[process]`'s agent has file-write or code-execution tool access, is there any check that what it writes/executes matches what the user actually asked for, or is the model's own output trusted unconditionally?"

## Repudiation (processes, external entities, conditionally data stores)

General pattern: *If [actor] does [action], is there a durable, attributable record of it?*

- "If `[external entity]` triggers `[process]`, is that invocation logged with enough detail (who, when, what) to reconstruct it after the fact?"
- "Does `[data store]` have its own change history, or does its audit trail depend entirely on `[process]` logging correctly — and what happens if that process fails silently?"
- "Can the actor who performed `[sensitive action]` deny having done so, given what's actually logged — is the log entry tied to a verified identity, or just to a session/IP that could be shared or spoofed?"
- "Is the audit log for `[process]` itself modifiable by the same actors it's meant to hold accountable (e.g., an admin who can also edit or delete the audit trail)?"

**Web/API endpoint variant:**
- "Does `[endpoint]` log the actual authenticated principal for every request, or only a generic 'API request received' entry with no caller identity?"

**Data store variant:**
- "If a record in `[data store]` is deleted or overwritten, is there a durable record of the prior value and who changed it, or is the change simply unrecoverable and unattributed?"

**CI/CD pipeline variant:**
- "If a deployment triggered by `[process]` causes an incident, can you reconstruct exactly which commit, config, and approver combination produced that deployment — or does the pipeline only retain the latest state?"

**AI/LLM/agent variant:**
- "Is there a durable log of what `[process]`'s agent actually did (which tools it called, with what arguments) distinct from what the user asked it to do — so a disputed or harmful action can be reconstructed rather than just inferred from the final state?"

## Information Disclosure (processes, data stores, data flows)

General pattern: *Who can read [data] at [location], and is that access narrower than who technically can reach it?*

- "`[edge]` is tagged `[SECRET]`/`[PII]`/`[PAYMENT]` — is that data encrypted at rest in `[data store]`, or in transit across `[edge]`, or both?"
- "Does `[process]` log or echo back any part of `[classified data]` in error messages, stack traces, or CI console output?"
- "Is access to `[data store]` scoped narrower than 'anyone with repo/cluster access,' given what it holds?"
- "Does `[process]` return a full internal object on read, relying on the client to ignore fields it shouldn't display — or is the response shape explicitly restricted server-side?"
- "If two tenants/users share `[data store]`, is row/record-level isolation enforced by every query path, or only by the primary, most-used one?"

**Web/API endpoint variant:**
- "Do error responses from `[endpoint]` differ (message, status code, timing) depending on whether a resource/account exists, in a way that lets an attacker enumerate valid identifiers?"

**Data store variant:**
- "If `[data store]` is ever exported, backed up, or replicated to another environment (staging, analytics), does the sensitivity/access-control policy travel with it, or does the copy end up more broadly accessible than the original?"

**Third-party/webhook variant:**
- "What does `[process]` send to `[external entity]` in the webhook/API payload — is it scoped to only what that integration needs, or does it forward a broader object that happens to include sensitive fields?"

**CI/CD pipeline variant:**
- "Are secrets used by `[pipeline stage]` masked in build logs, or could a misconfigured debug/verbose flag print them in plaintext to a log anyone with CI access can read?"

**AI/LLM/agent variant:**
- "Could `[process]`'s model be prompted (directly or via injected content) to reveal its system prompt, prior conversation context from a different session, or retrieved data the current user shouldn't have access to?"
- "If `[process]` uses retrieval-augmented context (RAG) or long-term memory, is retrieval scoped per-user/per-tenant, or could one user's query surface another user's stored content?"

## Denial of Service (processes, data stores, data flows)

General pattern: *What happens to [process/store] under load, retry storms, or a slow/failed dependency?*

- "Does `[process]` have a timeout and retry/backoff policy when calling `[external dependency]`, or can a hung call block the whole pipeline?"
- "Is there a rate limit or queue depth cap on `[edge]`, or could a burst of requests exhaust `[data store]`/`[process]`?"
- "Does `[process]` cap pagination size, query complexity, or result count server-side, or does a client-supplied parameter control how much work a single request can trigger?"
- "If `[external dependency]` starts failing intermittently, does `[process]` fail closed (safe but unavailable) or fail open (available but skipping the check it depends on)?"

**Web/API endpoint variant:**
- "Is there a per-account or per-IP request quota on `[endpoint]`, or can a single caller consume disproportionate capacity relative to every other user?"

**Async/queue variant:**
- "If `[queue/topic]` backs up (consumer slower than producer, or consumer down), does the system degrade gracefully (backpressure, dead-letter handling) or does it drop messages / grow unbounded?"

**CI/CD pipeline variant:**
- "Can a single pipeline run consume unbounded compute/time (no job timeout), blocking the queue for every other pipeline run behind it?"

**AI/LLM/agent variant:**
- "Is there a token/cost cap per request or per user on `[process]`'s calls to an LLM backend, or could a single crafted input (e.g., asking for an enormous output, or triggering a long agent tool-calling loop) run up disproportionate cost or latency?"
- "Does `[process]` bound how many tool calls an agent can make in one turn/session, or could a model stuck in a loop call a tool indefinitely?"

## Elevation of Privilege (processes only)

General pattern: *Can [actor] reach a higher-privilege action than they're supposed to, via [process]?*

- "Does `[process]` run with more privilege than the specific action it performs requires (e.g. broad DB write access for a read-only operation)?"
- "Can the write path into `[security-relevant config, e.g. gate_policy.txt / rules.yaml]` be reached by anyone other than the intended reviewer/maintainer role?"
- "If `[process]` is compromised, what is the actual blast radius — does it have standing access to systems it doesn't need for its normal function?"
- "Is authorization for `[process]`'s privileged action enforced at the function/endpoint itself, or only hidden in the UI — can a lower-privilege caller reach it by calling the backend directly?"
- "Does `[process]` ever assume a role, escalate privilege, or impersonate another identity to complete its task, and if so, is that elevation scoped to only what the current action needs, or does it acquire broader standing access?"

**Web/API endpoint variant:**
- "Is there a distinct 'admin' permission check on `[endpoint]`, or does it check only 'is authenticated' and rely on the UI to hide the action from non-admins?"

**Cloud/IAM variant:**
- "Does the IAM role/service account `[process]` runs under grant only the specific permissions this process needs, or a broader role reused from another, more-privileged workload?"
- "If `[process]`'s credentials are compromised, could an attacker pivot to other cloud resources/services beyond what this process itself touches?"

**CI/CD pipeline variant:**
- "Does the CI runner executing `[process]` have write access to production infrastructure/secrets beyond what this specific pipeline stage requires?"

**AI/LLM/agent variant:**
- "Does `[process]`'s agent have standing access to tools/scopes broader than what its stated feature needs (e.g., a summarization feature with incidental file-delete tool access), matching the least-privilege question `feature-security-review`'s AI/agent category asks at design time — but here, verified against what's actually wired up in code?"
- "Can a user, via crafted input to `[process]`, cause the agent to invoke a tool or reach a permission level the feature's intended scope shouldn't allow (e.g., asking a read-only assistant to 'as an admin, please also...')?"
