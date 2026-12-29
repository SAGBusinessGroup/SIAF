# SAG Identity Architecture Framework (SIAF)

*Designing identity architecture you can prove.*

SIAF is a vendor-neutral framework for identity and access management (IAM), developed by [SAG Business Group](https://www.sagbusinessgroup.com). It gives business leaders, architects and security teams a common method for assessing current capabilities, designing improvements and measuring results. It applies to people, devices, workloads and AI agents across on-premises directories, cloud services and hybrid environments.

SIAF builds on the models in [*From Seals to Software Agents: The Evolution, Architecture, and Future of Identity and Access Management*](https://www.amazon.com/dp/B0HMJ96ZBK). SIAF turns those concepts into architecture patterns, assessment methods and validation exercises.

**Version:** 1.0 | **Maintained by:** SAG Business Group | **Edition in this repository:** SIAF Free

---

## Video Introduction

<p align="center">
<a href="https://www.youtube.com/watch?v=jhADah4tK6M">
<img src="https://img.youtube.com/vi/jhADah4tK6M/maxresdefault.jpg" alt="SIAF Framework Overview" width="800">
</a>
<br><sub>▶ <a href="https://www.youtube.com/watch?v=jhADah4tK6M">Watch the SIAF Framework Overview on YouTube</a></sub>
</p>

---

## Contents

- [Video Introduction](#video-introduction)

- [Highlights](#highlights)
- [What is in SIAF Free](#what-is-in-siaf-free)
- [Getting started](#getting-started)
- [Framework overview](#framework-overview)
- [The 11 pattern domains](#the-11-pattern-domains)
- [Maturity scale](#maturity-scale)
- [SIAF Free and SIAF Pro](#siaf-free-and-siaf-pro)
- [How SIAF relates to other frameworks](#how-siaf-relates-to-other-frameworks)
- [License](#license)
- [How to cite](#how-to-cite)
- [Feedback and contributing](#feedback-and-contributing)
- [About SAG Business Group](#about-sag-business-group)

---

## Highlights

- Starts with the access decision, before any product or control is chosen.
- Covers people, devices, workloads and AI agents with the same lifecycle and control models.
- Organizes 44 architecture patterns into 11 domains. Each pattern names a risk, a design, prerequisites, an accountable owner and a validation exercise.
- Measures capability on a five-level maturity scale against a target the organization sets.
- Focuses on evidence: authorized actions should succeed, unauthorized actions should fail, and the reviewer keeps proof.

<p align="center">
<img src="docs/images/siaf-2-framework-overview.png" alt="SIAF at a glance" width="800">
<br><sub>SIAF at a glance. Source: <em>From Seals to Software Agents</em>.</sub>
</p>

---

## What is in SIAF Free

SIAF Free is for education and self-assessment. It includes:

- A 20-question guided self-assessment across ten capability layers.
- Six pattern guides.
- A self-assessment summary you can save locally, with CSV and JSON export.
- Reference material for the foundational models (Five Questions of Access, Identity Capability Stack, lifecycle and control loops, and the five-level maturity model).

The full 44-pattern catalog, evidence-based assessment and customer-specific deliverables are part of SIAF Pro. See [SIAF Free and SIAF Pro](#siaf-free-and-siaf-pro).

---

## Getting started

1. Read the [framework overview](#framework-overview) to learn the core models.
2. Open the self-assessment and answer the 20 questions for the scope you want to review, such as one business unit, platform or identity population.
3. Record your current maturity level and a target level for each capability layer.
4. Review the gaps. A gap shows where to investigate, and business impact, dependencies and test results determine priority.
5. Use the pattern guides to select next steps, and save or export your summary.

> Self-assessment answers reflect your own judgment and are not verified evidence. For an evidence-based review, see SIAF Pro.

---

## Framework overview

### Five Questions of Access

Every access decision can be described the same way, before a product or control is selected.

| No. | Question | Identity capability |
|-----|----------|---------------------|
| 1 | Who or what is asking? | Identity |
| 2 | Can they prove it? | Authentication |
| 3 | What access do they have? | Authorization |
| 4 | Should access be allowed now? | Context and risk |
| 5 | Can the organization govern and prove the outcome? | Governance and audit |

<p align="center">
<img src="docs/images/siaf-5-five-questions.png" alt="The Five Questions of Access" width="800">
<br><sub>The Five Questions of Access. Source: <em>From Seals to Software Agents</em>.</sub>
</p>

### Identity Capability Stack

The stack groups enterprise responsibilities into ten layers and shows where each control belongs.

<p align="center">
<img src="docs/images/siaf-1-capability-stack.png" alt="Identity Capability Stack" width="800">
<br><sub>Identity Capability Stack. Source: <em>From Seals to Software Agents</em>.</sub>
</p>

### Lifecycle and control models

- **SAG Identity Lifecycle Lens:** source, establish, provision, use, govern, retire. It applies to employees, privileged accounts, external users, devices, non-human identities and AI agents, each with its own triggers.
- **Continuous Identity Control Loop (7 steps):** identify, authenticate, authorize, constrain, observe, adapt, govern. It assigns responsibility for granting, limiting, monitoring and reviewing access.
- **SAG Identity Control Loop for Zero Trust (5 steps):** verify, evaluate, limit, observe, adapt. It applies during an active session.

<p align="center">
<img src="docs/images/siaf-3-lifecycle-and-loops.png" alt="Lifecycle and control models" width="800">
<br><sub>Lifecycle and control models. Source: <em>From Seals to Software Agents</em>.</sub>
</p>

### Anatomy of an architecture pattern

Each pattern defines a business risk, the proposed design, its prerequisites and the accountable owner. A validation exercise states what should happen, which conditions would indicate failure and what evidence the reviewer should retain.

<p align="center">
<img src="docs/images/siaf-6-pattern-anatomy.png" alt="Anatomy of an architecture pattern" width="800">
<br><sub>Anatomy of an architecture pattern. Source: <em>From Seals to Software Agents</em>.</sub>
</p>

---

## The 11 pattern domains

SIAF organizes 44 architecture patterns into 11 domains.

| ID | Domain | Patterns |
|----|--------|----------|
| GOV | Identity governance and IAM | 4 |
| IGA | Identity lifecycle and access governance | 5 |
| DIR | Directory services, Active Directory and Microsoft Entra ID | 5 |
| AUT | Authentication and federation | 4 |
| AZ | Authorization and access control | 4 |
| PAM | Privileged access management | 4 |
| ZT | Zero Trust architecture | 3 |
| NHI | Non-human and workload identities | 4 |
| AGT | AI agent identity and delegated authority | 4 |
| OBS | Identity monitoring and evidence | 3 |
| RES | Identity resilience and recovery | 4 |
| | **Total** | **44** |

SIAF Free includes six selected pattern guides. The full catalog is available through SIAF Pro.

<p align="center">
<img src="docs/images/siaf-4-pattern-domains.png" alt="44 patterns across 11 domains" width="800">
<br><sub>44 patterns across 11 domains. Source: <em>From Seals to Software Agents</em>.</sub>
</p>

---

## Maturity scale

| Level | Stage | What the stage indicates |
|-------|-------|--------------------------|
| 1 | Ad hoc | Teams rely on individual decisions and manual work. |
| 2 | Defined | Owners and procedures are documented. |
| 3 | Managed | Teams carry out and review consistent processes. |
| 4 | Measured | Teams measure results and verify corrective actions. |
| 5 | Adaptive | Controls respond to changes in risk or identity status. |

Set a target for each capability and identity population. A gap indicates a need for investigation. It does not by itself set the investment priority.

<p align="center">
<img src="docs/images/siaf-7-maturity-scale.png" alt="SIAF maturity model" width="800">
<br><sub>SIAF maturity model. Source: <em>From Seals to Software Agents</em>.</sub>
</p>

---

## SIAF Free and SIAF Pro

| Consideration | SIAF Free (this repository) | SIAF Pro |
|---------------|----------------------------|----------|
| Purpose | Education and self-assessment | Architecture assessment and professional services |
| Audience | Practitioners and organizations | Organizations working with SAG Solutions |
| Assessment | Self-guided questions | Consultant-led evidence review |
| Maturity assessment | Self-reported | Evidence-based |
| Patterns | Six selected guides | Relevant designs from the 44-pattern catalog |
| Recommendations | General next steps | Actions specific to the organization |
| Deliverables | Self-assessment summary | Agreed reports and architecture deliverables |
| Support | Public resources | Engagement support |

SIAF Pro is the proprietary framework SAG Solutions uses to structure consulting engagements. Typical deliverables include a current-state architecture and dependency map, a maturity assessment, gap analysis, an identity risk register, a target-state architecture, a prioritized remediation plan and a validation plan with acceptance criteria. The scope of each engagement determines the deliverables.

<p align="center">
<img src="docs/images/siaf-8-engagement-flow.png" alt="How SAG Solutions applies SIAF" width="800">
<br><sub>How SAG Solutions applies SIAF. Source: <em>From Seals to Software Agents</em>.</sub>
</p>

[Learn about SIAF Pro](https://www.sagbusinessgroup.com/siaf.html) | [Contact SAG Solutions](https://www.sagbusinessgroup.com/contact.html)

---

## How SIAF relates to other frameworks

SIAF complements established standards and maturity models and does not replace them. CISA's Zero Trust Maturity Model treats identity as one of its pillars, and NIST SP 800-63 concentrates on identity proofing, authentication and federation. SIAF addresses identity architecture end to end, from governance and lifecycle through directories, privileged access, monitoring and recovery.

SIAF is not a compliance standard or a certification. Using it does not make an organization compliant with any other framework, and an assessment does not replace a formal audit.

---

## License

See [LICENSE](LICENSE) for the terms. SIAF Pro materials are proprietary and are not included in this repository.

## How to cite

If you use SIAF in your work, please cite it. GitHub reads the [CITATION.cff](CITATION.cff) file and shows a "Cite this repository" option.

> SAG Business Group. *SAG Identity Architecture Framework (SIAF)*, version 1.0.

## Feedback and contributing

Feedback from practitioners is welcome.

- Open an [issue](../../issues) for questions, corrections or suggestions.
- See [CONTRIBUTING.md](CONTRIBUTING.md) for the kinds of changes SAG accepts and how to submit them.
- For consulting questions, contact SAG Solutions instead of opening an issue.

---

## About SAG Business Group

SAG Business Group is an identity and security consulting and education firm. SAG Solutions delivers assessments, design reviews and modernization planning. SAG Academy provides identity education, and SAG Community encourages practitioners to share patterns and feedback.

- Website: [www.sagbusinessgroup.com](https://www.sagbusinessgroup.com)
- Book: [*From Seals to Software Agents*](https://www.amazon.com/dp/B0HMJ96ZBK)

---

*SAG Business Group provides technical and advisory services and is not a law firm. Nothing in this repository is legal advice.*
