---
dfd_artifact_version: 1
service_name: Veritas-POC
repo: https://github.com/joshconkel/Veritas-POC
scanned_commit: 29581d17343ad229f0295f0ade20557293b1bef4
generated: 2026-07-23
notation: yourdon-demarco

trust_zones:
  - id: Workstation
    name: Developer Workstation
    network: local
    ownership: org
    description: Local pre-commit hook and self-hosted LM Studio backend, invoked at commit time.
  - id: CIZone
    name: CI/CD Pipeline
    network: internal
    ownership: third_party
    description: Vendor-owned SaaS CI/CD runner (GitHub Actions / Azure DevOps) executing quick_scan.py and scan.py.
  - id: third_party
    name: Third-Party Vendor
    network: public_internet
    ownership: third_party
    description: Cloud LLM providers reachable only when a cloud backend flag is used.
  - id: org_external
    name: Org (outside CI)
    network: internal
    ownership: org
    description: Human actors (developer, reviewer, repo maintainer) interacting from outside the CI runner itself.

external_interfaces:
  - id: Dev
    label: Developer
    role: external_entity
    layer: api
    direction: inbound
    zone: org_external
    classification: []
    description: Triggers the pre-commit hook locally and pushes/opens PRs that trigger CI scans.
  - id: Reviewer
    label: Human Security Reviewer
    role: external_entity
    layer: api
    direction: inbound
    zone: org_external
    classification: [FINDING]
    description: Consumes CSV/Markdown findings to triage and confirm/refute what the pipeline flagged.
  - id: RepoMaintainer
    label: Repo Maintainer / Security Admin
    role: external_entity
    layer: api
    direction: inbound
    zone: org_external
    classification: []
    description: Whoever has merge rights on the policies/ path; can redefine PASS/FAIL criteria without touching scanner code.
  - id: LMStudio
    label: LM Studio (local)
    role: external_entity
    layer: service
    direction: outbound
    zone: Workstation
    classification: [CODE]
    description: Self-hosted local LLM server on localhost:1234; never leaves the workstation.
  - id: CloudLLM
    label: Cloud LLM Provider
    role: external_entity
    layer: database
    direction: outbound
    zone: third_party
    classification: [SECRET, CODE]
    description: Aggregated representation of the 5 supported cloud backends (OpenAI, Anthropic, Bedrock, Azure AI Foundry, Gemini), selected via CLI flag.

boundary_crossings:
  - id: e_dev_ci
    from: Dev
    to: QuickScan
    checks_triggered: [ownership]
    classification: [CODE]
    stride_notes: "Tampering — is the pushed diff what actually gets scanned, or can a race/force-push swap it after the gate ran?"
    reviewer_note: "Confirm CI runs against the exact merge commit, not a stale checkout."
  - id: e_scan_cloudllm
    from: FullScan
    to: CloudLLM
    checks_triggered: [network, ownership, auth]
    classification: [SECRET, CODE]
    stride_notes: "Information disclosure — full source file contents leave the org network to a third-party vendor whenever a cloud flag is used. Spoofing — confirm the vendor endpoint is pinned (cert/hostname), not interceptable by a MITM proxy."
    reviewer_note: "Confirm org policy on which repos/branches may use cloud providers vs. LM-Studio-only, and whether API keys are CI secrets or plain env vars."
  - id: e_quickscan_dev
    from: QuickScan
    to: Dev
    checks_triggered: [data_classification]
    classification: [FINDING]
    stride_notes: "Information disclosure — finding detail (e.g. 'SQL injection at line X') surfaces into CI console output, readable by anyone with CI log access, not just the security team."
    reviewer_note: "Check whether ##vso/GHA annotations should be redacted or routed to a restricted channel instead of the general build log."
  - id: e_ciartifacts_reviewer
    from: CIArtifacts
    to: Reviewer
    checks_triggered: [network, ownership]
    classification: [FINDING]
    stride_notes: "Information disclosure — findings leave CI-controlled storage once downloaded to a reviewer's local machine."
    reviewer_note: "Confirm artifact retention/access policy on the CI side matches how long findings should remain retrievable."
  - id: e_maintainer_config
    from: RepoMaintainer
    to: CIConfig
    checks_triggered: [ownership, auth]
    classification: [WRITE, AUTH]
    stride_notes: "Elevation of privilege — changing gate_policy.txt changes what the system will ever flag as unsafe, without any code change to the scanner."
    reviewer_note: "Confirm CODEOWNERS or branch protection restricts writes to policies/ specifically, separate from general repo write access."

nodes:
  - {id: Precommit, label: "1.0 Precommit Scan", role: process, layer: service, file: "precommit-scan/precommit_scan.py", line: 192, zone: Workstation}
  - {id: QuickScan, label: "2.0 Quick Scan", role: process, layer: service, file: "quick-scan/quick_scan.py", line: 116, zone: CIZone}
  - {id: FullScan, label: "3.0 Full 7-Stage Scan", role: process, layer: service, file: "scanner/scan.py", line: 730, zone: CIZone}
  - {id: LocalConfig, label: "D1 Local Policy Config", role: data_store, layer: database, file: "policies/gate_policy.txt", line: 1, zone: Workstation}
  - {id: CIArtifacts, label: "D2 Scan Artifacts", role: data_store, layer: database, file: "scanner/scan.py", line: 1169, zone: CIZone}
  - {id: CIConfig, label: "D3 CI Policy Config", role: data_store, layer: database, file: "policies/gate_policy.txt", line: 1, zone: CIZone}

assumptions:
  - "Treated LM Studio as staying inside the workstation trust zone since it's the default local backend; only the aggregated Cloud LLM Provider node is treated as a third-party crossing."
  - "Aggregated the 5 cloud LLM backends into one CloudLLM node for readability; each vendor has its own distinct DPA/ToS in reality and should be evaluated separately for a formal review."
  - "No traditional database in this codebase — all persistence is JSON/CSV/Markdown on local or CI-artifact disk."

open_questions:
  - "Confirm org policy on which repos/branches are allowed to use cloud LLM providers vs. LM-Studio-only."
  - "Confirm whether API keys for cloud providers are stored as CI secrets or plain environment variables in shared runner config."
  - "Confirm whether quick_scan.py's ##vso/GHA annotations should be redacted before reaching the general CI build log."
  - "Confirm CODEOWNERS or branch protection restricts writes to policies/gate_policy.txt, separate from general repo write access."
---

# Threat Model Draft: Veritas-POC

Draft for threat-modeling prep, generated by the dfd-threat-model skill. Not a substitute for a reviewed architecture diagram.

```mermaid
flowchart TD
    subgraph Legend["Legend"]
        direction LR
        L1[External Entity]
        L2((1.0<br/>Process))
        L3[[D1 Data Store]]
        L1 ==>|"[TAG] sync, crosses boundary"| L2
        L2 -.->|"async / event"| L3
    end

    Dev[Developer]
    Reviewer[Human Security Reviewer]
    RepoMaintainer[Repo Maintainer / Security Admin]
    CloudLLM[Cloud LLM Provider*<br/>OpenAI / Anthropic / Bedrock / Azure / Gemini]

    subgraph Workstation["Developer Workstation (local)"]
        Precommit((1.0<br/>Precommit Scan))
        LMStudio[LM Studio<br/>local, localhost:1234]
        LocalConfig[[D1 Local Policy Config]]
    end

    subgraph CIZone["CI/CD Pipeline (vendor-owned SaaS runner)"]
        QuickScan((2.0<br/>Quick Scan))
        FullScan((3.0<br/>Full 7-Stage Scan))
        CIArtifacts[[D2 Scan Artifacts]]
        CIConfig[[D3 CI Policy Config]]
    end

    Dev -->|"[CODE] staged diff"| Precommit
    Precommit -.->|"[CODE] source chunks"| LMStudio
    LocalConfig -.-|"[PUBLIC] policy rules"| Precommit

    Dev ==>|"[CODE] git push / PR"| QuickScan
    Dev ==>|"[CODE] full source tree"| FullScan
    CIConfig -.-|"[PUBLIC] model + policy config"| QuickScan
    CIConfig -.-|"[PUBLIC] model + policy config"| FullScan

    QuickScan ==>|"[SECRET][CODE] api_key + source chunks"| CloudLLM
    FullScan ==>|"[SECRET][CODE] api_key + source chunks"| CloudLLM

    FullScan -->|"[FINDING] inter-stage JSON"| CIArtifacts
    QuickScan -->|"[FINDING] scan results"| CIArtifacts

    QuickScan ==>|"[FINDING] annotations, exit code"| Dev
    CIArtifacts ==>|"[FINDING] CSV, Markdown report"| Reviewer
    RepoMaintainer ==>|"[WRITE][AUTH] policy change via PR merge"| LocalConfig
    RepoMaintainer ==>|"[WRITE][AUTH] policy change via PR merge"| CIConfig

    classDef api fill:#4a9eff,stroke:#1e5a99,color:#000
    classDef service fill:#4ade80,stroke:#1e8f4a,color:#000
    classDef database fill:#fbbf24,stroke:#a86f00,color:#000

    class Dev,Reviewer,RepoMaintainer api;
    class Precommit,QuickScan,FullScan service;
    class LMStudio service;
    class CloudLLM database;
    class LocalConfig,CIConfig,CIArtifacts database,store;
```

## Assumptions

- Treated LM Studio as staying inside the workstation trust zone since it's the default local backend; only the aggregated Cloud LLM Provider node is treated as a third-party crossing.
- Aggregated the 5 cloud LLM backends into one `CloudLLM` node for readability; each vendor has its own distinct DPA/ToS in reality and should be evaluated separately for a formal review.
- No traditional database in this codebase — all persistence is JSON/CSV/Markdown on local or CI-artifact disk.

## Items for a human reviewer to verify

- **Cloud LLM crossing (`e_scan_cloudllm`)**: confirm org policy on which repos/branches may use cloud LLM providers vs. LM-Studio-only, and whether API keys are CI secrets or plain env vars.
- **CI log exposure (`e_quickscan_dev`)**: check whether `##vso`/GHA annotations should be redacted or routed to a restricted channel instead of the general build log.
- **Artifact retention (`e_ciartifacts_reviewer`)**: confirm artifact retention/access policy on the CI side.
- **Policy write path (`e_maintainer_config`)**: confirm CODEOWNERS or branch protection restricts writes to `policies/gate_policy.txt`, separate from general repo write access.
