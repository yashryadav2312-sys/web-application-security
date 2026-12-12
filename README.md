# Web Application Security

Learning repository for the **Web Application Security** module: how web applications work, the OWASP Top 10, secure coding practices and a Secure Web Application Lab (Identify, Test, Fix, Document) in a safe sandbox.

> **Ethics notice:** Everything here is for learning in an isolated sandbox using intentionally vulnerable apps you install yourself. Never test real websites without written permission.

**Author:** Yash, S.E. Electronics & Telecommunication, Shree L. R. Tiwari College of Engineering

## Objectives

1. Understand how web applications work: HTTP request/response lifecycles, cookies, sessions and authentication/authorization.
2. Master the OWASP Top 10 vulnerabilities (Injection, Broken Access Control, Authentication Failures, XSS and more).
3. Learn secure coding practices and run a Secure Web Application Lab (Identify, Test, Fix, Document).
4. Produce an OWASP Analysis, Vulnerability Report, Remediation Recommendations and a demo walkthrough.

## Repository Structure

| Path | Contents |
|---|---|
| `docs/01-owasp-top10-analysis.md` | OWASP Top 10:2025 analysis with examples |
| `docs/02-secure-coding.md` | Secure coding practices with vulnerable vs fixed code |
| `docs/03-lab-setup.md` | Building the secure web application sandbox |
| `docs/04-demo-walkthrough.md` | Demo walkthrough: identify, test, fix, retest |
| `reports/vulnerability-report-template.md` | Template for documenting vulnerabilities |
| `reports/remediation-recommendations.md` | Prioritised fixes and recommendations |

## Lab Workflow

```mermaid
flowchart LR
    I[Identify the weakness] --> T[Test it safely]
    T --> F[Fix the code]
    F --> D[Document and retest]
    D --> I
```

## Web Application Request Flow

```mermaid
flowchart LR
    B[Browser] -->|HTTP request + cookie| W[Web server]
    W --> A[Application logic]
    A --> DB[(Database)]
    DB --> A
    A --> W
    W -->|HTTP response| B
```

## OWASP Top 10:2025 at a Glance

| # | Category |
|---|---|
| A01 | Broken Access Control |
| A02 | Security Misconfiguration |
| A03 | Software Supply Chain Failures |
| A04 | Cryptographic Failures |
| A05 | Injection |
| A06 | Insecure Design |
| A07 | Authentication Failures |
| A08 | Software or Data Integrity Failures |
| A09 | Security Logging and Alerting Failures |
| A10 | Mishandling of Exceptional Conditions |

## Tools Used

| Tool | Purpose |
|---|---|
| OWASP Juice Shop / DVWA | Intentionally vulnerable practice applications |
| Burp Suite Community | Intercepting proxy for manual testing |
| OWASP ZAP | Automated and manual web vulnerability scanning |
| Browser developer tools | Inspect requests, cookies and headers |

## Progress Checklist

- [ ] Sandbox set up and snapshot taken
- [ ] Request/response, cookies and sessions inspected
- [ ] Injection and XSS tested in the lab
- [ ] Access control (IDOR) tested in the lab
- [ ] Findings documented in the vulnerability report
- [ ] Fixes written and retested
- [ ] Demo walkthrough recorded
- [ ] LinkedIn post published

## Learning Outcomes

- Explain how HTTP, cookies, sessions and authentication work together.
- Identify and explain the main OWASP Top 10 risks with real examples.
- Apply secure coding fixes such as parameterised queries and output encoding.
- Document vulnerabilities and remediation clearly and professionally.

## References

- OWASP Top 10: https://owasp.org/Top10/
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/
- PortSwigger Web Security Academy: https://portswigger.net/web-security
- OWASP Juice Shop: https://owasp.org/www-project-juice-shop/
- OWASP ZAP Docs: https://www.zaproxy.org/docs/
