# STRIDE-per-Element Mapping

Classical DFD-based threat modeling (the same methodology behind Microsoft's Threat Modeling Tool) doesn't apply all six STRIDE categories uniformly — each DFD element type is only exposed to a subset of them, based on what kind of thing it is. Use this mapping to scope question generation instead of asking every category about every element.

| Element type | Applicable categories | Why |
|---|---|---|
| **External Entity** | Spoofing, Repudiation | An external entity is outside your control — the two things you can ask about it are whether it's really who it claims to be (Spoofing), and whether its actions are attributable after the fact (Repudiation). Tampering/Info Disclosure/DoS/Elevation don't apply directly to the entity itself — they apply to the flows and processes it touches. |
| **Process** | Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege (all six) | Processes are where computation happens — every category can manifest here: a process can be impersonated, have its logic tampered with, fail to log its actions, leak data, be overwhelmed, or be tricked into running with more privilege than intended. |
| **Data Store** | Tampering, Information Disclosure, Denial of Service, **Repudiation (conditionally)** | A store can be modified (Tampering), read by someone unauthorized (Info Disclosure), or exhausted/locked (DoS). Repudiation applies **only if the store has no independent audit trail of its own** — if writes to it are already logged elsewhere (e.g., by the process that writes to it), don't double-count Repudiation here. |
| **Data Flow / Boundary Crossing** | Tampering, Information Disclosure, Denial of Service | A flow can be intercepted and modified in transit (Tampering), read by an eavesdropper (Info Disclosure), or flooded/disrupted (DoS). Spoofing and Elevation of Privilege don't apply to the flow itself — they apply to the entities/processes at either end. |

## Applying this in practice

When working through `dfd-threat-model`'s artifact frontmatter:
- Every entry in `external_interfaces` with `role: external_entity` → Spoofing + Repudiation questions.
- Every entry with `role: process` → all six categories (this is usually where most of the question list concentrates, which is expected — processes are where the actual logic and mistakes live).
- Every entry with `role: data_store` → Tampering, Information Disclosure, Denial of Service, and Repudiation only if nothing else in the diagram already logs writes to it (check whether a `process` node writing to this store has its own audit-logging behavior documented elsewhere in the codebase before asking this).
- Every entry in `boundary_crossings` → Tampering, Information Disclosure, Denial of Service, scoped to that specific crossing (not the whole system).

Don't generate a Spoofing question about a data store, or an Elevation-of-Privilege question about a data flow — it's a category mismatch and dilutes the list with unanswerable or nonsensical questions.
