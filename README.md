# hashstone-docs
 Documentation for the Hashstone Platform — thermodynamic software integrity verification built on Bitcoin's proof-of-work
markdown# hashstone-docs

**Documentation for the Hashstone Platform.**  
Thermodynamic software integrity verification built on Bitcoin's proof-of-work.

---

## Overview

This repository contains the official documentation for the Hashstone
Platform — the first enterprise software integrity verification system
whose guarantee is grounded in thermodynamic irreversibility rather than
institutional authority or mathematical hardness assumptions alone.

Documentation is organized into four sections reflecting the four
audiences who need to understand Hashstone in different ways.

---

## Documentation Structure
hashstone-docs/
├── concepts/
│   ├── thermodynamic-primitive.md    # The core concept explained
│   ├── verification-independence.md  # Why no trust in Hashstone is needed
│   ├── how-anchoring-works.md        # OP_RETURN, Merkle trees, Bitcoin
│   ├── anchor-tiers.md               # Standard, Confirmed, Deep
│   └── post-quantum.md               # Quantum resistance by physics
├── guides/
│   ├── getting-started.md            # First anchor in 15 minutes
│   ├── ci-cd-integration.md          # GitHub Actions, GitLab CI, Jenkins
│   ├── kubernetes-admission.md       # Container image verification
│   ├── package-manager.md            # npm, pip, cargo, apt, yum
│   ├── air-gapped-deployment.md      # Offline environments
│   └── running-your-own-node.md      # Bitcoin node configuration
├── reference/
│   ├── api.md                        # Anchoring service API reference
│   ├── cli.md                        # hashstone-cli command reference
│   ├── verification-report.md        # Report format specification
│   ├── configuration.md              # Configuration options
│   └── exit-codes.md                 # CLI exit codes and meanings
├── compliance/
│   ├── executive-order-14144.md      # Post-quantum migration requirements
│   ├── nist-csf-2.md                 # NIST CSF 2.0 GOVERN-SC mapping
│   ├── cmmc-2.md                     # CMMC Level 2 root-of-trust mapping
│   ├── sec-cybersecurity.md          # SEC disclosure rule mapping
│   ├── dora.md                       # DORA third-party risk mapping
│   ├── pci-dss-4.md                  # PCI DSS 4.0 Requirement 6.4 mapping
│   ├── fda-medical-device.md         # FDA cybersecurity submission mapping
│   └── nerc-cip.md                   # NERC CIP-010 mapping
└── security/
├── threat-model.md               # What Hashstone stops and what it does not
├── attack-scenarios.md           # SolarWinds, Log4j, and similar patterns
├── responsible-disclosure.md     # Vulnerability reporting
└── open-source-audit.md          # Verification engine audit history

---

## The Core Concept

Bitcoin's proof-of-work is a **thermodynamic primitive** — a computational
operation whose integrity guarantee derives from the physical irreversibility
of energy expenditure rather than from the assumed difficulty of a
mathematical problem. Its security is quantum-resistant not by design
but by physics.

When a software artifact's cryptographic hash is anchored to the Bitcoin
blockchain via OP_RETURN, the anchor's validity is guaranteed by the
cumulative energy expenditure of every subsequent block mined on top of
it. Retroactively altering that record requires expending energy equivalent
to approximately 9 hours of global electricity consumption per anchor
depth — a physical cost that no attacker can justify.

The verification engine checks this guarantee directly against the Bitcoin
blockchain. No trust in Hashstone is required.

**Read more:** [concepts/thermodynamic-primitive.md](concepts/thermodynamic-primitive.md)

---

## Quick Start

The fastest path to your first verified anchor:

1. Install the verification engine

```bash
pip install hashstone-cli
```

2. Verify an artifact

```bash
hashstone verify ./your-artifact.tar.gz
```

3. Read the output
✓ Bitcoin anchor confirmed — block 834,291 (depth: 847)
✓ Thermodynamic guarantee: ~2.4 petawatt-hours
Equivalent to approximately 9 hours of global electricity consumption
VERIFIED — This artifact matches its thermodynamic anchor.
Verification performed without contacting Hashstone servers.

**Full guide:** [guides/getting-started.md](guides/getting-started.md)

---

## What Hashstone Stops

Hashstone's thermodynamic anchor addresses a specific and consequential
category of software security threat — integrity attacks on software
between the moment of legitimate release and the moment of deployment.

| Attack Pattern | Example | Hashstone Response |
|----------------|---------|-------------------|
| Supply chain compromise | SolarWinds | Compromised software fails anchor verification |
| Compromised code signing | DigiNotar | Valid certificate cannot forge blockchain anchor |
| Dependency confusion | event-stream | Malicious package has no matching anchor |
| Insider threat modification | — | Post-anchor modification detected at verification |
| OT firmware tampering | Stuxnet pattern | Modified firmware fails anchor check |
| Quantum signature forgery | Harvest-now-decrypt-later | Thermodynamic anchor is quantum-resistant |
| BGP hijacking | Distribution channel attack | Verification independent of distribution path |
| Compromised update server | CCleaner | Anchor predates attacker access |

**What Hashstone does not stop:** Zero-day vulnerabilities in legitimately
anchored software, credential theft, social engineering, or attacks on
running systems through means other than software distribution.

**Read more:** [security/threat-model.md](security/threat-model.md)

---

## Compliance Frameworks

Hashstone's thermodynamic anchor addresses requirements across every major
enterprise security compliance framework simultaneously.

| Framework | Relevant Requirement | Hashstone Addresses |
|-----------|---------------------|---------------------|
| Executive Order 14144 | Post-quantum migration | Physics-anchored guarantee, HSP/2.0 roadmap |
| NIST CSF 2.0 | GOVERN-SC supply chain | Automated evidence packages |
| CMMC 2.0 | Root-of-trust verification | Thermodynamic root of trust |
| SEC Cybersecurity Rules | Supply chain risk disclosure | Verifiable, auditable anchor records |
| DORA | Third-party software integrity | Independent verification capability |
| PCI DSS 4.0 | Requirement 6.4 integrity | CI/CD and deployment pipeline integration |
| FDA Medical Device | SBOM and integrity documentation | Permanent, verifiable anchor records |
| NERC CIP-010 | BES cyber system integrity | Air-gapped deployment model |

**Read more:** [compliance/](compliance/)

---

## Repository Structure and Status

**This repository is pre-release.** The documentation structure above
reflects the planned organization. Documentation will be published
concurrently with the Hashstone Platform launch.

Watch this repository to be notified when documentation becomes available.

---

## Contributing

Documentation contributions, corrections, and suggestions are welcome.
Please open an issue to begin any substantive discussion.

For documentation related to security vulnerabilities, contact
security@hashstone.io rather than opening a public issue.

---

## Related Repositories

| Repository | Description |
|------------|-------------|
| [hashstoneio/hashstone-protocol](https://github.com/hashstoneio/hashstone-protocol) | Protocol specification |
| [hashstoneio/hashstone-verify](https://github.com/hashstoneio/hashstone-verify) | Open-source verification engine |
| [hashstoneio/hashstone-cli](https://github.com/hashstoneio/hashstone-cli) | Command line interface |

---

## Academic Foundation

The Hashstone Platform is grounded in the academic paper
*The Thermodynamic Internet: Bitcoin, Physical Trust, and the
Rearchitecture of Networked Systems* by Christopher Curtis (2026),
which introduces the thermodynamic primitive concept as a formal
academic contribution.

arXiv link forthcoming.

---

*Hashstone — Aptos, California — April 2026*
*christopher@hashstone.io*
