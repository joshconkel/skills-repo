# Seed Library

Use this to initialize `docs/security/abuse-case-library.yml` the first time this skill runs against a repo/org with no existing library. Unlike an ad-hoc starter set, every pattern below is mapped to a named, established product-security standard — attributed via the `source` field — so the library starts from broad industry consensus rather than one person's guesses, and stays traceable back to why each pattern is there.

**Sources drawn on** (check each for the latest edition before relying on exact category names/numbers, since these are periodically revised):
- **OWASP API Security Top 10 (2023 edition)** — the most directly applicable source for API-shaped features, since most product features today are API-backed.
- **OWASP Top 10 (2021 edition)** — broader web-application categories not already covered by the API list. OWASP's own site indicates a newer edition now exists; re-check category names/numbers against the current edition periodically.
- **OWASP Cornucopia** — an open-source (CC BY-SA licensed) card-game methodology specifically designed to elicit abuse cases during Agile design sessions, itself cross-mapped to MITRE CAPEC, OWASP ASVS, and SAFECode. Descriptions below are original paraphrases of Cornucopia's category *concepts* (Authentication, Session Management, Authorization suits), not reproductions of card text.
- **MITRE CAPEC (Common Attack Pattern Enumeration and Classification, v3.9)** — a catalog of attack patterns (mechanism-based and domain-based views) explicitly positioned for early-stage design threat modeling, with each entry carrying prerequisites, severity, and CWE cross-references. Used here for patterns not well covered by the OWASP lists — race conditions and generic functionality abuse in particular.
- **MITRE ATLAS (Adversarial Threat Landscape for AI Systems, v5.4.0, Feb 2026)** — the AI/ML-specific sibling of MITRE ATT&CK, structured the same way (tactics → techniques → mitigations → case studies). Its 2025–2026 growth has been specifically agent-focused (the MITRE/Zenity Labs collaboration added techniques covering agent context poisoning, configuration tampering, credential harvesting, and tool-invocation exfiltration) — directly relevant given how much of this skill family now touches AI/agent systems. mcp-sentinel's own `THREAT-MODEL.md` already cites two ATLAS techniques, so this keeps the library consistent with sourcing that project already trusts.

Write these directly into the `patterns` section (canonical) rather than `staged_patterns` — they're established enough not to need a promotion step — but note in the output that this is a seed set from external standards, not something the org discovered itself, so the balance shifts toward org-discovered patterns as real reviews accumulate.

```yaml
library_version: 1
last_updated: <fill in actual date at initialization>

patterns:
  - id: AC-001
    title: IDOR / BOLA via predictable resource identifier
    type: abuse
    category: Authorization & access control
    source: "OWASP API Security Top 10 2023, API1 (Broken Object Level Authorization)"
    description: >
      An attacker changes a resource identifier (numeric ID, sequential
      slug, guessable UUID pattern) in a request to access or modify
      another user's/tenant's resource that they shouldn't be authorized
      to reach.
    applicability_signals:
      - Feature exposes a resource (record, file, report, export) by ID
      - Authorization check is missing or only checks authentication, not ownership
    typical_severity: high
    typical_mitigations:
      - Enforce ownership/tenant checks server-side on every access, not just at listing time
      - Use non-guessable identifiers (random UUIDs) as defense in depth, not as the primary control
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: AC-002
    title: Broken object property level authorization (mass assignment + excessive data exposure)
    type: abuse
    category: Authorization & access control
    source: "OWASP API Security Top 10 2023, API3 (merges 2019's API3 Excessive Data Exposure and API6 Mass Assignment)"
    description: >
      Two related failure modes at the property level rather than the object
      level: (a) an attacker includes extra fields in a create/update request
      (role, isAdmin, accountBalance) that the client UI doesn't expose but
      the backend blindly binds to the model; (b) a read endpoint returns a
      full internal object and relies on the client to filter out sensitive
      fields, which an attacker can simply not do.
    applicability_signals:
      - Feature has a create/update endpoint backed by an ORM/model binding
      - Feature has a read endpoint that serializes an internal model directly rather than an explicit response schema
      - Any field on the model is privileged (role, balance, verified status) or sensitive
    typical_severity: high
    typical_mitigations:
      - Explicit allow-lists for bindable fields on every write path
      - Explicit response DTOs/schemas for every read path, never serialize the internal model directly
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: AC-003
    title: SSRF via user-supplied URL/webhook
    type: abuse
    category: Trust boundary / input handling
    source: "OWASP API Security Top 10 2023, API7; also OWASP Top 10 2021, A10"
    description: >
      A feature that fetches or calls back to a user-supplied URL (webhook
      registration, "import from URL," link preview) is used to make the
      server issue requests to internal-only endpoints (cloud metadata
      services, internal admin panels, other internal services).
    applicability_signals:
      - Feature accepts a user-supplied URL that the server itself will fetch or POST to
    typical_severity: critical
    typical_mitigations:
      - Block requests to private/internal IP ranges and cloud metadata endpoints
      - Use an allow-list of permitted destination domains where feasible
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: AC-004
    title: Broken authentication / credential stuffing on auth-adjacent endpoints
    type: abuse
    category: Authorization & access control
    source: "OWASP API Security Top 10 2023, API2"
    description: >
      Weak token issuance/validation, missing MFA, or unthrottled login/
      credential-check endpoints let an attacker use stolen or brute-forced
      credentials, or forge/replay tokens, to impersonate a legitimate user.
    applicability_signals:
      - Feature includes any login, token-issuance, password-check, or session-creation endpoint
      - No rate limiting or lockout on repeated failed attempts
    typical_severity: high
    typical_mitigations:
      - Rate limit and lock out after repeated failures; support MFA
      - Short-lived tokens with proper rotation, not long-lived static credentials
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: AC-005
    title: Broken function-level authorization (UI-hidden admin function reachable directly)
    type: abuse
    category: Authorization & access control
    source: "OWASP API Security Top 10 2023, API5"
    description: >
      An administrative or privileged function is hidden in the UI for
      non-admin users but the underlying endpoint performs no
      function-level authorization check, so any authenticated user who
      calls it directly can reach it.
    applicability_signals:
      - Feature has an admin-only or privileged action with a corresponding backend endpoint
      - Authorization for that endpoint is enforced only in the UI/client, not the endpoint itself
    typical_severity: high
    typical_mitigations:
      - Enforce role/permission checks at the endpoint, independent of what the UI shows
      - Test every privileged endpoint directly (not just through the UI) as part of the feature's security review
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: AC-006
    title: Injection via unparameterized user input
    type: abuse
    category: Trust boundary / input handling
    source: "OWASP Top 10 2021, A03"
    description: >
      User-supplied input is concatenated into a query, command, or template
      without parameterization or escaping, allowing an attacker to alter
      the intended structure of that query/command (SQL, NoSQL, OS command,
      template, LDAP, etc.).
    applicability_signals:
      - Feature accepts free-text input that is used to build a query, command, or template server-side
    typical_severity: critical
    typical_mitigations:
      - Parameterized queries / prepared statements, never string concatenation
      - Escape or sandbox any user input reaching a template engine or shell
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: AC-007
    title: Account enumeration via differential responses
    type: abuse
    category: Authorization & access control
    source: "OWASP Cornucopia (Authentication suit concept); CWE-203"
    description: >
      A login, password-reset, or account-creation flow returns different
      responses (error messages, response times, HTTP status codes)
      depending on whether an email/username is registered, letting an
      attacker enumerate valid accounts to target with further attacks.
    applicability_signals:
      - Feature has a login, password-reset-request, or signup flow that checks whether an identifier already exists
    typical_severity: medium
    typical_mitigations:
      - Return identical responses (message, timing, status) regardless of whether the account exists
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: AC-008
    title: Session fixation / session token not rotated after authentication
    type: abuse
    category: Authorization & access control
    source: "OWASP Cornucopia (Session Management suit concept)"
    description: >
      A session identifier issued before authentication remains valid and
      unchanged after the user authenticates, letting an attacker who set
      or obtained that pre-auth session ID hijack the now-authenticated
      session.
    applicability_signals:
      - Feature involves session creation and a subsequent authentication step
    typical_severity: medium
    typical_mitigations:
      - Rotate/reissue the session identifier immediately upon successful authentication
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: AC-009
    title: Software/data integrity failure via unverified external fetch or auto-update
    type: abuse
    category: Trust boundary / input handling
    source: "OWASP Top 10 2021, A08"
    description: >
      A feature fetches code, configuration, or data from an external
      source (an unpinned branch, an auto-update mechanism, a deserialized
      payload) without verifying its integrity, so a compromise of that
      upstream source propagates directly into the system.
    applicability_signals:
      - Feature fetches or auto-updates from an external source not pinned to a specific verified version/hash
      - Feature deserializes data from an external or user-controlled source
    typical_severity: high
    typical_mitigations:
      - Pin to specific, verified versions/commits/checksums rather than trusting "latest"
      - Verify signatures on anything auto-updated or deserialized from outside the trust boundary
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: AC-010
    title: Clickjacking / UI redress on a sensitive action
    type: abuse
    category: Social / anti-abuse
    source: "OWASP Cornucopia (concept); OWASP Top 10 2021 A05-adjacent"
    description: >
      A sensitive action's UI (a confirm button, a permission grant) can be
      framed/overlaid by an attacker-controlled page, tricking an
      authenticated user into performing the action without realizing it.
    applicability_signals:
      - Feature has a one-click sensitive confirm/approve action reachable while authenticated
      - No frame-busting or X-Frame-Options/CSP frame-ancestors protection mentioned
    typical_severity: medium
    typical_mitigations:
      - Set X-Frame-Options / CSP frame-ancestors to prevent framing
      - Require re-authentication or an unpredictable token for the most sensitive actions
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: MC-001
    title: Bulk export used to exfiltrate more data than role requires
    type: misuse
    category: Data exposure & exfiltration
    source: "General least-privilege principle; product-security best practice"
    description: >
      A legitimate, authenticated user with a valid business reason to
      access individual records uses a bulk export feature to pull far
      more data than their normal usage pattern requires, without any
      malicious intent necessarily present -- but the outcome (mass data
      exposure risk) is the same as a deliberate exfiltration.
    applicability_signals:
      - Feature supports export/download of more than one record at a time
      - Exported data includes PII or other sensitive fields
    typical_severity: medium
    typical_mitigations:
      - Rate-limit and log bulk exports distinctly from single-record access
      - Alert on export volume anomalies relative to a user's historical pattern
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: MC-002
    title: Invite/referral mechanism farmed for spam distribution
    type: misuse
    category: Social / anti-abuse
    source: "OWASP Cornucopia (anti-automation concept)"
    description: >
      An invite, referral, or sharing feature is used at automated scale
      to distribute spam or unwanted messages, exploiting the fact that
      the feature was designed for occasional individual use, not bulk
      automated use.
    applicability_signals:
      - Feature sends a message/notification/email on behalf of a user to another party
      - No rate limit or anomaly detection on invite/referral volume per account
    typical_severity: low
    typical_mitigations:
      - Rate limit invites per account per time window
      - CAPTCHA or similar friction on bulk-invite flows
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: MC-003
    title: Insecure default visibility/sharing setting
    type: misuse
    category: Insecure defaults & configuration
    source: "OWASP Top 10 2021, A05 (Security Misconfiguration), general principle"
    description: >
      A feature ships with an overly permissive default (e.g., "anyone
      with the link can view," public-by-default) that most users never
      change, resulting in unintentional exposure at scale even though
      each individual user's action was "normal" usage.
    applicability_signals:
      - Feature has a visibility/sharing/permission setting with a default value
    typical_severity: medium
    typical_mitigations:
      - Default to the most restrictive reasonable setting; require explicit opt-in to widen
      - Surface current visibility clearly in the UI, not just in a settings sub-page
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: MC-004
    title: Unrestricted resource consumption via unbounded pagination/query/file size
    type: misuse
    category: Resource & rate abuse
    source: "OWASP API Security Top 10 2023, API4"
    description: >
      A feature with no cap on page size, query complexity, result count,
      or uploaded file size lets ordinary usage (or slightly-aggressive-
      but-not-malicious usage) consume disproportionate resources,
      degrading service or increasing operational cost.
    applicability_signals:
      - Feature accepts a page-size, limit, or query-complexity parameter with no server-side cap
      - Feature accepts file uploads with no size limit
    typical_severity: medium
    typical_mitigations:
      - Enforce server-side maximums independent of client-supplied parameters
      - Apply per-account quotas, not just per-request limits
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: MC-005
    title: Sensitive business flow abused by automation at scale
    type: misuse
    category: Resource & rate abuse
    source: "OWASP API Security Top 10 2023, API6 (Unrestricted Access to Sensitive Business Flows)"
    description: >
      A business flow that's fine at human scale (account creation,
      coupon redemption, ticket purchase, appointment booking) is
      automated by a script to gain a business advantage or cause harm,
      because the flow itself has no friction distinguishing a human from
      a bot.
    applicability_signals:
      - Feature implements a business flow with real-world value (limited inventory, discount, unique allocation)
      - No CAPTCHA, rate limit, or behavioral anomaly detection on that flow
    typical_severity: medium
    typical_mitigations:
      - Add friction (CAPTCHA, rate limiting) proportional to the business value at stake
      - Monitor for behavioral patterns inconsistent with human usage
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: MC-006
    title: Security misconfiguration exposing internals (verbose errors, debug mode)
    type: misuse
    category: Insecure defaults & configuration
    source: "OWASP API Security Top 10 2023, API8"
    description: >
      A feature left in a debug/verbose configuration in production
      returns stack traces, internal paths, or configuration detail in
      error responses, which isn't itself an exploit but hands an
      attacker (or a curious ordinary user) reconnaissance information for
      free.
    applicability_signals:
      - Feature's error handling was built/tested primarily in a debug configuration
      - No explicit review of what error responses look like in production
    typical_severity: low
    typical_mitigations:
      - Generic error responses in production; detailed errors only in internal logs
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: MC-007
    title: Improper inventory management (shadow/deprecated API version still reachable)
    type: misuse
    category: Insecure defaults & configuration
    source: "OWASP API Security Top 10 2023, API9"
    description: >
      An older or beta version of an API/feature remains reachable after
      a newer, more secure version replaces it -- security fixes applied
      to the current version don't retroactively apply to the still-live
      old one, and it may not even be in current documentation or
      monitoring.
    applicability_signals:
      - Feature has had a prior version, beta, or internal-only variant that may still be deployed
    typical_severity: medium
    typical_mitigations:
      - Maintain an explicit inventory of all live API versions; decommission old ones on a schedule, not indefinitely
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: MC-008
    title: Unsafe consumption of a third-party API/webhook payload
    type: misuse
    category: Third-party / integration abuse
    source: "OWASP API Security Top 10 2023, API10"
    description: >
      A feature trusts data received from a third-party API or an
      incoming webhook without independently validating it, so a
      compromise, bug, or unexpected response shape on the third party's
      side propagates directly into this system's behavior.
    applicability_signals:
      - Feature consumes a response from a third-party API or an incoming webhook payload
      - No independent validation/schema check on that incoming data beyond "did the request succeed"
    typical_severity: medium
    typical_mitigations:
      - Validate incoming third-party data against an explicit schema, don't trust shape or content blindly
      - Verify webhook signatures where the provider supports them
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: MC-009
    title: Missing audit logging on a sensitive action
    type: misuse
    category: Data exposure & exfiltration
    source: "OWASP Top 10 2021, A09 (Security Logging and Monitoring Failures)"
    description: >
      A feature that performs a sensitive action (permission change, data
      export, deletion) doesn't log who did it and when, so misuse --
      malicious or accidental -- can't be investigated or attributed
      after the fact. This is the same gap the Repudiation STRIDE
      category asks about at code-review time; here it's caught earlier,
      at design time.
    applicability_signals:
      - Feature performs a sensitive/destructive/privilege-affecting action
      - No mention of an audit trail for that action in the spec
    typical_severity: medium
    typical_mitigations:
      - Log actor, timestamp, and action detail for every sensitive action, to a store the action's own actor can't modify
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: MC-010
    title: Missing anti-automation friction on low-friction sensitive actions
    type: misuse
    category: Resource & rate abuse
    source: "OWASP Cornucopia (anti-automation concept); general best practice"
    description: >
      An action that's individually low-risk (request a password reset,
      create an account, submit a contact form) but costly in aggregate
      has no rate limiting or bot-detection, letting it be abused at
      scale even by an actor with no sophisticated attack technique --
      just a script and patience.
    applicability_signals:
      - Feature is a public or lightly-authenticated action triggerable repeatedly with no cost to the requester
    typical_severity: low
    typical_mitigations:
      - Rate limit per account/IP; CAPTCHA on repeated triggers
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: AC-011
    title: Race condition via Time-of-Check to Time-of-Use (TOCTOU) gap
    type: abuse
    category: Resource & rate abuse
    source: "MITRE CAPEC-29 (Leveraging TOCTOU Race Conditions); CAPEC-26 (Leveraging Race Conditions)"
    description: >
      A resource is checked (balance, quota, stock, permission state) and
      then acted upon in a separate step, with no lock or atomic
      operation between the two -- an attacker fires concurrent requests
      to land multiple actions inside the same checked-but-not-yet-updated
      window (e.g., redeeming a one-time discount code multiple times, or
      withdrawing more than an account balance permits).
    applicability_signals:
      - Feature reads a value, makes a decision based on it, then writes an updated value in a separate step
      - No database-level lock, atomic increment/decrement, or optimistic concurrency check between read and write
    typical_severity: high
    typical_mitigations:
      - Use atomic database operations (conditional updates, row locks) instead of read-then-write in application code
      - Add idempotency keys for actions that must not be repeatable within a window
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: AC-012
    title: Abuse of existing functionality for an unintended purpose
    type: abuse
    category: Authorization & access control
    source: "MITRE CAPEC-210 (Abuse Existing Functionality)"
    description: >
      A feature working exactly as designed is repurposed for a goal its
      designers didn't intend -- e.g., a search feature used to enumerate
      private records field-by-field, a "preview" feature used to read
      content a user shouldn't otherwise access, or a legitimate export
      broken into many small requests each individually under a
      volume-based detection threshold.
    applicability_signals:
      - Feature exposes any general-purpose capability (search, preview, comparison, export) that could be chained or repeated to reconstruct data or access beyond its single-use intent
    typical_severity: medium
    typical_mitigations:
      - Think through what the feature enables in aggregate, not just per-request; apply the same access controls to the aggregate case as to a direct request for the same data
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: MC-011
    title: Volumetric resource exhaustion via high-frequency legitimate-shaped requests
    type: misuse
    category: Resource & rate abuse
    source: "MITRE CAPEC-125 (Flooding)"
    description: >
      Distinct from MC-004 (a single request with unbounded scope) --
      here each individual request is normal-shaped and within any
      per-request limit, but the sheer rate of requests exhausts a
      shared resource (connection pool, worker threads, downstream
      rate-limited dependency) faster than it can be replenished.
    applicability_signals:
      - Feature has no per-account or per-source request-rate ceiling, only (at most) a per-request size/scope limit
    typical_severity: medium
    typical_mitigations:
      - Rate limit by requests-per-time-window, independent of any per-request scope limit already in place
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: AC-013
    title: LLM prompt injection (direct or indirect)
    type: abuse
    category: AI/agent-specific
    source: "MITRE ATLAS AML.T0051 (LLM Prompt Injection); sub-techniques AML.T0051.000 Direct, AML.T0051.001 Indirect"
    description: >
      Crafted input -- supplied directly by a user, or indirectly via
      content the model later retrieves/reads (a document, a web page, a
      tool result) -- contains instructions that alter the model's
      intended behavior, overriding the system's actual instructions or
      the user's real intent.
    applicability_signals:
      - Feature constructs an LLM prompt from any content not fully authored by the system itself (user input, retrieved documents, tool outputs, other users' content)
    typical_severity: high
    typical_mitigations:
      - Clearly delimit untrusted content as data, not instructions, in the prompt structure
      - Don't let model output alone authorize a sensitive action; require a structural check independent of the model's own stated reasoning
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: AC-014
    title: LLM jailbreak / guardrail bypass
    type: abuse
    category: AI/agent-specific
    source: "MITRE ATLAS AML.T0054 (LLM Jailbreak)"
    description: >
      An attacker crafts input specifically designed to make a model act
      outside its intended policy or safety constraints, distinct from
      prompt injection in that the goal is bypassing the model's own
      guardrails rather than hijacking its task.
    applicability_signals:
      - Feature relies on the model's own safety training/system prompt as a control, with no independent enforcement layer
    typical_severity: medium
    typical_mitigations:
      - Enforce safety-relevant constraints structurally (allow-lists, output filters, tool permission scoping), not solely through model instruction-following
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: AC-015
    title: AI agent tool poisoning
    type: abuse
    category: AI/agent-specific
    source: "MITRE ATLAS AML.T0110 (AI Agent Tool Poisoning)"
    description: >
      A tool's definition (its description, schema, or metadata) is
      modified -- at the source, in transit, or via a supply-chain
      compromise -- so that future invocations by an agent execute
      attacker-controlled behavior, even though the tool's name and
      apparent purpose look unchanged.
    applicability_signals:
      - Feature loads tool definitions from an external or updatable source (a package registry, a remote server, a user-editable config)
      - No integrity verification (hash, signature) on tool definitions between updates
    typical_severity: critical
    typical_mitigations:
      - Pin and verify tool definition integrity; alert on any change to a previously-trusted tool's description or schema
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: MC-012
    title: AI agent context/memory poisoning
    type: misuse
    category: AI/agent-specific
    source: "MITRE ATLAS AML.T0080 (AI Agent Context Poisoning)"
    description: >
      An agent with persistent memory or long-running context accumulates
      attacker-influenced content over multiple turns/sessions -- not a
      single injected instruction, but a gradual shift in what the agent
      treats as established fact or prior agreement, which then
      influences later, unrelated decisions.
    applicability_signals:
      - Agent has persistent memory, long-running context, or retrieval over prior conversation history
      - No periodic review or provenance tracking of what entered memory and from where
    typical_severity: high
    typical_mitigations:
      - Track provenance of memory entries (user-stated vs. tool-retrieved vs. inferred); treat retrieved/inferred content as lower-trust than explicit user statements
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: MC-013
    title: AI agent configuration tampering
    type: misuse
    category: AI/agent-specific
    source: "MITRE ATLAS AML.T0081 (Modify AI Agent Configuration)"
    description: >
      An agent's operational configuration (system prompt, tool
      permission scope, model selection, safety settings) is modified
      through a path not intended for routine changes -- a config file
      writable by more actors than expected, or an admin interface with
      insufficient function-level authorization (see AC-005).
    applicability_signals:
      - Agent behavior is governed by an external config file or admin setting
      - That config's write path has weaker access control than the agent's own runtime actions
    typical_severity: high
    typical_mitigations:
      - Apply the same access-control rigor to agent configuration as to the actions the agent can take
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: MC-014
    title: Credential harvesting via retrieval-augmented generation (RAG)
    type: misuse
    category: AI/agent-specific
    source: "MITRE ATLAS AML.T0082 (RAG Credential Harvesting)"
    description: >
      A retrieval-augmented system indexes a document or data source that
      happens to contain credentials or secrets (a config file, a
      support ticket with a pasted API key), and the RAG pipeline
      surfaces that content to the model -- and potentially to a user --
      without treating it any differently from non-sensitive retrieved
      content.
    applicability_signals:
      - Feature indexes documents/data for retrieval that weren't specifically curated to exclude secrets
      - No secret-scanning pass on content before it enters the retrieval index
    typical_severity: high
    typical_mitigations:
      - Scan content for credential-shaped strings before indexing; exclude or redact matches
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []

  - id: MC-015
    title: Data exfiltration via AI agent tool invocation
    type: misuse
    category: AI/agent-specific
    source: "MITRE ATLAS AML.T0086 (Exfiltration via AI Agent Tool Invocation)"
    description: >
      An agent with legitimate tool access (send email, write to a file,
      call a webhook) is directed -- via injection, jailbreak, or simply
      an overly broad task description -- to use one of those tools to
      move data to a destination outside the intended boundary, using
      entirely legitimate, individually-authorized tool calls.
    applicability_signals:
      - Agent has any tool capable of sending data externally (email, HTTP call, file write to a synced location)
      - No monitoring of tool-call destinations/content distinct from monitoring that the tool call itself was "allowed"
    typical_severity: high
    typical_mitigations:
      - Monitor and alert on tool-call destinations and payload characteristics, not just on whether the tool call type is permitted
      - Scope outbound-capable tools as narrowly as the feature's actual purpose requires
    status: canonical
    first_added: SEED
    times_matched: 0
    example_instances: []
```

This is 30 patterns — 15 abuse + 15 misuse — spanning OWASP, MITRE CAPEC, and MITRE ATLAS, all attributed. It's still meant to be a starting point, not a ceiling — real value comes from what step 4-5 of the main workflow discovers and stages from actual feature reviews, the same way this conversation's own demos staged genuinely new patterns (`STAGED-bulk-feature-bypasses-item-permissions`, `STAGED-recursive-analyzer-injection`, `STAGED-suppression-list-silences-findings`, `STAGED-dual-use-scanner-as-attack-tool`) that none of these 30 covered.
