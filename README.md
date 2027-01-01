# Taylor Norman | Cloud & AI Engineer/Architect

Hey, I’m Taylor. My favorite part of security engineering is figuring out what could go wrong before it does, then making the safer choice easier for engineers to ship.

I bring 12 years of cybersecurity experience, with a focus on cloud security since 2021. My background includes hands-on AWS and Google Cloud security engineering, infrastructure and container security reviews, incident investigation, SaaS security architecture, and working with engineering teams and security leadership.

My next chapter is secure-by-design cloud and AI architecture. I’m building practical security patterns for cloud platforms, infrastructure as code and AI agents, with a focus on identity, trust boundaries, least privilege and measurable assurance.

## How I approach infrastructure security

- **Establish the baseline:** map identities, workloads, network paths, data stores and security telemetry; distinguish missing evidence from verified findings.
- **Prioritize the risk:** focus first on paths to sensitive data, excessive privileges and compromised credentials. Assign an owner, severity, mitigation and acceptance test.
- **Build preventive controls:** use least privilege, secure infrastructure-as-code defaults, isolated environments and reviewable CI checks; avoid relying on manual review alone.
- **Verify and operate:** test failure paths, monitor changes and collect reproducible evidence. Keep human authorization separate from automated risk recommendations.

My professional experience includes cloud-native detection and SIEM integrations, credential remediation, Terraform and container/Kubernetes security reviews, and designing security controls with platform teams. These are professional experience areas, not claims that every repository implements them.

## My Solar System of agents (in development)

I’m designing a multi-agent security engineering lab inspired by the solar system. Each agent will have a distinct responsibility, a defined permission boundary and a way to hand off evidence to an independent reviewer. The goal is to make secure design and review easier for engineering teams, not to replace human authorization.

| Planned agent | Responsibility |
| --- | --- |
| Mercury | Scheduling and workflow coordination |
| Venus | Documentation and communication |
| Earth | Cloud infrastructure engineering |
| Mars | Security and threat detection |
| Jupiter | Multicloud architecture and reference patterns |
| Saturn | Terraform assessment and validation |
| Uranus | Retrieval (RAG) and MCP/tool integration |
| Neptune | Risk assessment and threat modeling |
| Luna | Coordination across specialist agents |
| SatiJupi | Independent governance and assurance |

The starting point is a local, deterministic Python prototype for assessing Terraform security controls, alongside synthetic cloud-risk assessments. The full agent team, model integration, RAG/MCP authorization and runtime monitoring are roadmap items, not deployed capabilities.

My architecture principle: agents are advisory and read-only by default. Deterministic policy checks remain separate from model-generated recommendations, and consequential changes require explicit human approval outside the model, tied to the exact proposed action. I want the evidence behind every recommendation to be reproducible.

## Portfolio

| Project | Focus | Status |
| --- | --- | --- |
| [AWS environment](https://github.com/TNorman-lab/AWS_ENV) | AWS infrastructure as code and security experiments | Historical, archived lab; deployment not verified |
| [Google Cloud environment](https://github.com/TNorman-lab/GCP_ENV) | GCP infrastructure and security lab | Archived starter; implementation incomplete |
| Azure environment | Storage-risk checks and cloud-native security patterns | Developing a local, synthetic assessment; not deployed |
| Security architecture | Threat models, design decisions and cross-cloud control assurance | Reference designs; under review |
| Agent governance | Deterministic pre-deployment checks, permission review and human approval boundaries | Local prototype and design; runtime governance planned |

The last three projects are under private review. I keep lab results, planned work and production experience separate; no employer infrastructure, credentials or customer records are intended for publication.

## A design decision I would make

Consider a fictional multitenant service where independent agent workloads process sensitive media. Before adding features, establish three boundaries: which tenant can access each session, which workload identity can read each secret, and which service can retrieve recordings.

| Risk | Preferred control | Evidence before rollout |
| --- | --- | --- |
| Cross-tenant access | Server-enforced tenant authorization; scoped workload identities | Negative test demonstrates tenant A cannot access tenant B's resource |
| Credential compromise | Short-lived cloud identity and scoped secret retrieval, never embedded credentials | IAM review; denied unauthorized secret access; rotation/revocation exercise |
| Public media exposure | Private encrypted object storage; narrowly scoped time-limited retrieval | Policy and access tests reject anonymous and unauthorized requests |

This is an illustrative design decision, not a claim about a deployed system. I would require engineering ownership, documented approval and repeatable tests for each control before production rollout.

I’m continuing to build reproducible Terraform and Python checks across cloud providers, with a focus on proving controls work rather than just listing services.
