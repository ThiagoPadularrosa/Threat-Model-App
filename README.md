<!-- markdownlint-disable MD033-->
# Threat Model: SecureTask

 > **Note:** **SecureTask** is a simulated application designed for security architecture and threat modeling practice.

## Application Overview

**SecureTask** is a web app to manage tasks and users. His **objective** is to identify potential threats, evaluate associated risks, propose security mitigations and define detection mechanisms. This project aims to detect possible threats, impact, probability and know how to prevent or mitigate each one.

## Scope and Methodology

* **Methodology:** STRIDE
* **Application:** SecureTask — a fictional task management web application.
* **In-Scope:**
  * Client-side web application.
  * Backend REST API.
  * Authentication and session management.
  * Database and data storage.
  * Security controls and interactions between these components.
* **Out-of-Scope:**
  * External Notification Service infrastructure and internal implementation.
  * Third-party service security beyond SecureTask's integration boundary.
  
## Assumptions and Limitations

* SecureTask is a fictional application created for educational purposes.
* All users, accounts, resources, and security events are simulated.
* The database contains fictional data.
* This project is a theoretical threat modeling exercise, not a professional security audit or penetration test.

## Architecture & Data Flow

![SecureTask Data Flow Diagram](diagrams/SecureTask%20Threat%20Model.png)
**See [Architecture Documentation](docs/architecture.md) for the full component breakdown and trust boundary definitions.**

## Top Identified Risks (summary)

| ID | Threat Category | Component | Risk Summary | Mitigation |
| :--- | :--- | :--- | :--- | :--- |
| TM-001 | Spoofing | Administrator | Session token stolen<br />or credential phishing<br /> of an administrator<br /> account | Hardware MFA (FIDO2) &<br /> Privileged Access<br /> Workstations (PAWs) |
| TM-002 | Information Disclosure | Invoice Resource | User changes invoice<br />ID to read another<br />account's invoice | Object-level<br />authorization on every<br />lookup |
| TM-003 | Denial of Service | Backend REST API | Excessive requests<br />to the API | Rate limits and job<br />quotas |

**For the complete list of analyzed threats, see [docs/threat-model.md](docs/threat-model.md).**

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
