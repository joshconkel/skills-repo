# STRIDE Annotation Notes

For each trust-boundary crossing identified in the DFD, note which STRIDE categories are most relevant. Keep it brief — a phrase per category, not an essay. This is prep material for a threat-modeling session, not the session itself.

- **S**poofing — could the entity on either side of this flow be impersonated? (relevant wherever auth happens)
- **T**ampering — can the data in transit or at rest be modified by an unauthorized party?
- **R**epudiation — is there logging/audit trail for this flow?
- **I**nformation disclosure — does this flow carry sensitive data (PII, credentials, payment info) across a boundary?
- **D**enial of service — is this a chokepoint that could be overwhelmed?
- **E**levation of privilege — does crossing this boundary imply a privilege change?

Only annotate crossings that actually cross a trust boundary — internal calls within the same zone don't need full STRIDE treatment, just a note if they carry sensitive data.

Format as a short table or bullet list underneath the diagram, keyed to the arrow/flow it corresponds to.
