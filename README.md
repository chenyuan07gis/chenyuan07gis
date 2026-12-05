### Corey (`@chenyuan07gis`)

**Independent Security Researcher** — White-box source-code auditing across **Cloud-Native Control Planes**, **AI/ML Infrastructure**, and **EVM Smart Contracts**.

---

#### Focus Areas

| Domain | Primary Stack | Research Focus |
| :--- | :--- | :--- |
| **Cloud-Native & Distributed Systems** | `Go` · `Kubernetes` | API server authentication/impersonation chains, admission & subresource authorization symmetry, Kubelet host-boundary isolation, multi-tenant GitOps controllers |
| **AI / ML Infrastructure** | `Python` · `Rust` / `C++` | Multi-tenant model & artifact registries, distributed KV-cache / ZMQ control planes, inference deserialization & gateway RBAC boundaries |
| **On-Chain Protocols** | `Solidity` · `Foundry` | ERC-4626 / ERC-7540 vault accounting invariants, streaming reward & fee math, cross-market liquidation & oracle state machines |

---

#### Coordinated Vulnerability Disclosures (CVD)

All security research is conducted strictly under **Coordinated Vulnerability Disclosure** policies. Technical details, proof-of-concept tests, and remediation notes are withheld until upstream maintainers ship patched releases and publish official advisories.

* **Published Advisories & CVEs**: *Active coordinated disclosures currently under embargo with Linux Foundation AI & Data, CNCF, and enterprise OSS maintainers — public CVE/GHSA identifiers will be listed here upon upstream release.*

---

#### Open-Source Tooling

* [**`audit-preflight-kit`**](https://github.com/chenyuan07gis/audit-preflight-kit) — Lightweight zero-dependency static preflight scanner and Foundry invariant templates for catching authorization-chain asymmetries, path-canonicalization mismatches, K8s informer tombstone panics, and ERC-4626 rounding/vesting edge cases during manual code review.
