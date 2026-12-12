# 01. OWASP Top 10:2025 Analysis

The OWASP Top 10 is a standard awareness document listing the most critical web application security risks. The 2025 edition is the eighth release. It adds **Software Supply Chain Failures** and **Mishandling of Exceptional Conditions**, and folds SSRF into Broken Access Control.

> If your course uses the 2021 edition, note the naming differences in your report (for example "Identification and Authentication Failures" became "Authentication Failures").

## Summary Table

| # | Category | Core problem | Lab example |
|---|---|---|---|
| A01 | Broken Access Control | Users act outside their permissions | Changing an ID in a URL to view another user's data |
| A02 | Security Misconfiguration | Insecure defaults, verbose errors, missing headers | Default admin page or missing security headers |
| A03 | Software Supply Chain Failures | Vulnerable or malicious dependencies and build pipelines | Outdated library with a known CVE |
| A04 | Cryptographic Failures | Weak or missing encryption and key handling | Passwords stored as unsalted MD5 |
| A05 | Injection | Untrusted input changes a query or command | SQL injection in a login form, XSS in a search box |
| A06 | Insecure Design | Missing security in the design itself | No limit on password reset attempts |
| A07 | Authentication Failures | Weak login, session and credential handling | No rate limiting, predictable session IDs |
| A08 | Software or Data Integrity Failures | Unverified updates, unsafe deserialization | Auto-update without signature check |
| A09 | Security Logging and Alerting Failures | Attacks go unnoticed | No log entry for repeated failed logins |
| A10 | Mishandling of Exceptional Conditions | Errors handled badly, fail-open logic | Stack trace shown to the user |

## A01: Broken Access Control

**What it is:** The application does not properly enforce what each user may see or do.

| Variant | Description |
|---|---|
| IDOR | Object ID in the request is trusted without an ownership check |
| Privilege escalation | A normal user reaches admin functions |
| Forced browsing | Guessing hidden URLs such as `/admin` |
| Missing function-level checks | API methods like DELETE have no authorization check |
| SSRF | Server is tricked into making requests to internal resources |

**Example**

```
GET /api/invoices/5001      # your own invoice
GET /api/invoices/5002      # someone else's invoice, works if ownership is not checked
```

**Fix**

```python
invoice = Invoice.get(invoice_id)
if invoice.owner_id != current_user.id:
    abort(403)
```

**Prevention:** deny by default, enforce checks on the server for every request, validate ownership, log access failures.

## A02: Security Misconfiguration

**Examples:** default credentials, directory listing enabled, debug mode in production, verbose error messages, missing security headers, open cloud storage.

**Prevention:** hardened baseline configuration, remove unused features, automated configuration checks, send security headers.

## A03: Software Supply Chain Failures

**Examples:** using a library with a known vulnerability, a malicious package, a compromised build or CI/CD pipeline.

**Prevention:** keep an inventory of dependencies (SBOM), pin versions, run dependency scanners, verify package sources, protect the build pipeline.

## A04: Cryptographic Failures

**Examples:** HTTP instead of HTTPS, weak algorithms (MD5, SHA-1 for passwords), hard-coded keys, sensitive data stored in plaintext.

**Prevention:** TLS everywhere, strong modern algorithms, proper key management, hash passwords with bcrypt, scrypt or Argon2.

## A05: Injection

Untrusted input is sent to an interpreter and changes the meaning of a command or query. This category includes SQL injection, OS command injection and Cross-Site Scripting (XSS).

### SQL Injection

```python
# Vulnerable
query = "SELECT * FROM users WHERE name = '" + name + "' AND pass = '" + pw + "'"

# Input  admin' --   turns the query into:
# SELECT * FROM users WHERE name = 'admin' --' AND pass = ''
```

```python
# Fixed: parameterised query
cursor.execute(
    "SELECT * FROM users WHERE name = %s AND pass_hash = %s",
    (name, hash_of(pw))
)
```

### Cross-Site Scripting (XSS)

| Type | How it works |
|---|---|
| Reflected | Input in the URL is echoed back unescaped |
| Stored | Malicious input is saved and shown to other users |
| DOM-based | Client-side JavaScript writes untrusted data into the page |

**Fix:** encode output for the right context, use `textContent` instead of `innerHTML`, add a Content-Security-Policy, set cookies as HttpOnly.

**Prevention for all injection:** parameterised queries, server-side input validation, output encoding, least-privilege database accounts.

## A06: Insecure Design

**Examples:** no rate limit on password reset, business logic that allows negative quantities, no threat model.

**Prevention:** threat modelling during design, secure design patterns, abuse-case testing, security requirements from the start.

## A07: Authentication Failures

| Weakness | Mitigation |
|---|---|
| Weak or default passwords | Minimum length, block common passwords |
| No brute-force protection | Rate limiting, temporary lockout |
| Credential stuffing | MFA, breached-password checks |
| Session fixation and hijacking | New session ID after login, HttpOnly and Secure cookies, timeouts |
| Plaintext or fast-hash passwords | bcrypt or Argon2 with unique salts |

## A08: Software or Data Integrity Failures

**Examples:** updates without signature checks, insecure deserialization, untrusted CI/CD plugins.

**Prevention:** digital signatures, integrity checks, avoid deserializing untrusted data, protect the pipeline.

## A09: Security Logging and Alerting Failures

**Examples:** failed logins not logged, no alerting, logs only stored locally and never reviewed.

**Prevention:** log logins, access denials and input validation failures without logging secrets, centralise logs, alert on suspicious patterns.

## A10: Mishandling of Exceptional Conditions

**Examples:** unhandled exceptions that crash the app, stack traces shown to users, logic that grants access when an error occurs (fail-open).

**Prevention:** handle all exceptions, fail securely (deny on error), show generic messages to users, keep details in internal logs.

## Mapping to Lab Targets

| Lab exercise | Category |
|---|---|
| Login form error behaviour | A05 Injection |
| Search field reflection | A05 Injection (XSS) |
| Changing object IDs | A01 Broken Access Control |
| Password policy and rate limit | A07 Authentication Failures |
| Cookie flags and headers | A02 Security Misconfiguration |
| Error messages and stack traces | A10 Mishandling of Exceptional Conditions |
