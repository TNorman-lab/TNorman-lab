# Taylor Norman | Cloud Security Engineering & Architecture

Hey, I’m Taylor. My favorite part of security engineering is figuring out what could go wrong before it does, then making the safer choice easier for engineers to ship.

I bring more than a decade of cybersecurity experience, including hands-on AWS and Google Cloud security engineering, infrastructure and container security reviews, incident investigation, SaaS security architecture, and collaboration with engineering and security leadership.

## How I approach infrastructure security

- **Establish the baseline:** map identities, workloads, network paths, data stores and security telemetry; distinguish missing evidence from verified findings.
- **Prioritize the risk:** focus first on paths to sensitive data, excessive privileges and compromised credentials. Assign an owner, severity, mitigation and acceptance test.
- **Build preventive controls:** use least privilege, secure infrastructure-as-code defaults, isolated environments and reviewable CI checks; avoid relying on manual review alone.
- **Verify and operate:** test failure paths, monitor changes and collect reproducible evidence. Keep human authorization separate from automated risk recommendations.

My professional experience includes cloud-native detection and SIEM integrations, credential remediation, Terraform and container/Kubernetes security reviews, and designing security controls with platform teams. These are professional experience areas, not claims that every repository implements them.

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
