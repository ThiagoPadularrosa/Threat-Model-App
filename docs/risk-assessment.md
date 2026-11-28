<!-- markdownlint-disable MD033-->
# Risk Assessment Matrix

> Here Is the table that works as a visual tool that let us see the probability of a cyber attack or incident with the impact on the web app to prioritize which threats needs the most attention.

## Table with Impact and Probability

| ID | Threat | STRIDE | Impact | Probability |
| :--- | :--- | :--- | :--- | :--- |
| TM-001 | Session token stolen<br />and replayed | S | High | Medium |
| TM-002 | Session token stolen<br />or credential phishing | S | High | High |
| TM-003 | User changes invoice<br />ID to read another<br />account's invoice | I | High | High |
| TM-004 | User negates an<br />administrative<br />action | R | High | Medium |
| TM-005 | Normal user calls<br />admin endpoints | E | Medium | High |
| TM-006 | Normal User obtain<br />admin privileges | E | High | Low |
| TM-007 | Excessive requests<br />to the API | D | High | Medium |
| TM-008 | SQL injection<br />through search<br />parameter | T, I | High | Medium |
| TM-009 | API Key leaked<br />from repository | S, I | Medium | High |
