<!-- markdownlint-disable MD033-->
# STRIDE Threat Modeling: SecureTask

> Analysis of each element of the app using the famous methodology **STRIDE** and applying the exact specification for all of them. Additionally, each one will have their own mitigation and rank (in the risk-assessment file) depending on their own risk.

## Table with Threats and Mitigations

| ID | Element | Threat | STRIDE | Mitigation |
| :--- | :--- | :--- | :--- | :--- |
| TM-001 | Administrator | Session token stolen<br />or credential phishing<br /> of an administrator<br /> account | S | Hardware MFA (FIDO2) &<br /> Privileged Access<br /> Workstations (PAWs) |
| TM-002 | API | User changes invoice<br />ID to read another<br />account's invoice | I | Object-level<br />authorization on every<br />lookup |
| TM-003 | API | Excessive requests<br />to the API | D | Rate limits and job<br />quotas |
| TM-004 | User of web app | Session token stolen<br />and replayed | S | HttpOnly, Secure<br/>cookies; MFA for<br/>sensitive actions |
| TM-005 | API | User negates an<br />administrative<br />action | R | Least privilege,<br />Role-Based Access<br />Control (RBAC) |
| TM-006 | API | Normal user calls<br />admin endpoints | E | Server-side role<br />check; deny by<br />default |
| TM-007 | API | Normal user obtains<br />admin privileges | E | Server-side role<br />checks, Least<br />privilege |
| TM-008 | API to Database | SQL injection<br />through search<br />parameter | T, I | Parameterized<br />queries |
| TM-009 | API to Notification service | API Key leaked<br />from repository | S, I | Secret manager;<br /> secret scanning |
