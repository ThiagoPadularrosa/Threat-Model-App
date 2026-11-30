<!-- markdownlint-disable MD033-->
# Threat Model: SecureTask

 > **Note:** **SecureTask** is a simulated application designed for security architecture and threat modeling practice.

## Application Overview

**SecureTask** is a web app to administrate tasks and users. His **objective** is identify threats, evaluate risks, propose mitigations and define mechanisms of detection.

## Scope Methodology

* **Methodology:** STRIDE
* **In-Scope:** Client web app, Backend REST API, Sessions, and Database
* **Out-Scope:** Notification Service

## Architecture & Data Flow

![Data Flow Diagram](diagrams/SecureTask%20Threat%20Model.png)
**See [docs/architecture.md](docs/architecture.md) for full component breakdowns and trust boundary definitions.**

## Top Identified Risks (summary)

| ID | Threat Category | Component | Risk Summary | Mitigation |
| :--- | :--- | :--- | :--- | :--- |
| TM-001 | Spoofing | Administrator | Session token stolen<br />or credential phishing<br /> of an administrator<br /> account | Hardware MFA (FIDO2) &<br /> Privileged Access<br /> Workstations (PAWs) |
| TM-002 | Information Disclosure | Invoice_id | User changes invoice<br />ID to read another<br />account's invoice | Object-level<br />authorization on every<br />lookup |
| TM-003 | Denial Of Service | Backend REST API | Excessive requests<br />to the API | Rate limits and job<br />quotas |

**For the complete list of analyzed threats, see [docs/full-threat-matrix.md](docs/threat-model.md).**

## Repository Structure

```bash
Threat-Model-App/
├── diagrams/
│   ├── data-flow-diagram.md
│   ├── SecureTask Threat Model.png
│   └── SecureTask Threat Model.svg
│
├── docs/
│   ├── architecture.md
│   ├── detection-strategy.md
│   ├── risk-assessment.md
│   └── threat-model.md
│
├── examples/
│   └── sample-security-logs.json
│
├── reports/
│   └── security-recommendations.md
│
├── ThreatDragonModels/
│   └── SecureTask Model/
│       └── SecureTaskModel.json
│
└── README.md
```
