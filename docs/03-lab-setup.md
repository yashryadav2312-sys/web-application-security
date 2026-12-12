# 03. Secure Web Application Lab Setup

## Goals

A safe sandbox where you can identify, test, fix and document web vulnerabilities without touching any real system.

> **Rules of engagement:** Test only intentionally vulnerable apps that you install yourself. Keep them on localhost or an isolated host-only network. Never test real websites without written permission.

## Lab Components

| Component | Role | Notes |
|---|---|---|
| OWASP Juice Shop | Modern vulnerable web app | Runs in Docker, easy to reset |
| DVWA (optional) | Classic vulnerable PHP/MySQL app | Adjustable difficulty levels |
| Burp Suite Community | Intercepting proxy | Manual testing |
| OWASP ZAP | Scanner and proxy | Automated and manual testing |
| Browser developer tools | Inspect requests, cookies, headers | Built into Chrome and Firefox |

## Lab Architecture

```mermaid
flowchart LR
    B[Browser] --> P[Burp Suite / ZAP proxy 127.0.0.1:8080]
    P --> A[Juice Shop on localhost:3000]
    A --> P
    P --> B
```

Everything runs on one machine (or one isolated VM), so nothing is exposed to the network.

## Setup Steps

### 1. Install Docker

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
```

### 2. Run Juice Shop (localhost only)

```bash
docker run -d --name juice -p 127.0.0.1:3000:3000 bkimminich/juice-shop
```

Open `http://localhost:3000` in your browser.

### 3. (Optional) Run DVWA

```bash
docker run -d --name dvwa -p 127.0.0.1:8081:80 vulnerables/web-dvwa
```

Open `http://localhost:8081`, then create the database from the setup page.

### 4. Configure the Proxy

1. Start Burp Suite or ZAP and confirm the listener is on `127.0.0.1:8080`.
2. Use Burp's built-in browser, or set your browser's proxy to `127.0.0.1:8080`.
3. Visit the lab app and check that requests appear in HTTP history.

If both Burp and ZAP run together, use different ports (for example ZAP on 8081 is taken by DVWA, so use 8082).

### 5. Reset and Clean Up

```bash
docker restart juice             # quick reset
docker stop juice dvwa           # stop
docker rm juice dvwa             # remove when finished
```

## Safety Checklist

- [ ] Apps bound to `127.0.0.1` only
- [ ] No port forwarding or public exposure
- [ ] VM snapshot taken (if using a VM)
- [ ] Only lab targets in scope
- [ ] Evidence saved in a `screenshots/` folder
- [ ] Containers removed after the lab

## Lab Workflow: Identify, Test, Fix, Document

```mermaid
flowchart LR
    I[Identify] --> T[Test] --> F[Fix] --> D[Document]
    D --> R[Retest]
```

| Phase | Actions |
|---|---|
| Identify | Explore the app, review requests, cookies, headers and inputs; list suspicious points |
| Test | Safely confirm the weakness in the sandbox and capture evidence |
| Fix | Write the secure version of the code or configuration |
| Document | Record steps, impact, severity and remediation; retest to confirm |

## Suggested Lab Exercises

| # | Topic | Task | OWASP category |
|---|---|---|---|
| 1 | Login behaviour | Submit a single quote in the login form and observe the error and response | A05 Injection |
| 2 | Reflected XSS | Check whether a search field echoes input without encoding | A05 Injection |
| 3 | IDOR | Compare responses when changing an object ID within your own session | A01 Broken Access Control |
| 4 | Weak authentication | Review the password policy and test for missing rate limiting | A07 Authentication Failures |
| 5 | Cookies and headers | Inspect cookie flags and missing security headers in Burp or ZAP | A02 Security Misconfiguration |
| 6 | Error handling | Trigger an error and look for stack traces or path leaks | A10 Mishandling of Exceptional Conditions |

## Evidence Tips

- Take a screenshot of each request and response that shows the issue.
- Note the exact URL, parameter and time.
- Save Burp or ZAP reports in the repo (remove anything sensitive first).
- Record short screen captures for the demo walkthrough.

## Practice Resources

- OWASP Juice Shop built-in score board and challenges
- PortSwigger Web Security Academy (free labs)
- OWASP Cheat Sheet Series for fixes
