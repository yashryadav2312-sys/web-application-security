# Remediation Recommendations

Prioritised fixes for the weaknesses covered in this module. Use this as a reference when filling in the "Remediation" field of your vulnerability report.

## Priority Order

| Priority | Fix first | Why |
|---|---|---|
| 1 | Access control (A01) | Highest impact, most common |
| 2 | Injection (A05) | Can expose or change all data |
| 3 | Authentication and sessions (A07) | Protects every account |
| 4 | Misconfiguration and headers (A02) | Quick wins, wide effect |
| 5 | Cryptography (A04) | Protects data at rest and in transit |
| 6 | Dependencies (A03) and integrity (A08) | Removes known weaknesses |
| 7 | Logging and error handling (A09, A10) | Detection and safe failure |
| 8 | Design review (A06) | Prevents whole classes of issues |

## Remediation by Category

| OWASP category | Recommended fix | Effort |
|---|---|---|
| A01 Broken Access Control | Deny by default; server-side authorization on every request; check object ownership; remove client-trusted role fields | Medium |
| A02 Security Misconfiguration | Remove default accounts and sample files; disable debug mode and directory listing; add security headers; automate config checks | Low |
| A03 Software Supply Chain Failures | Keep a dependency inventory; run a dependency scanner; pin versions; update regularly; verify package sources | Medium |
| A04 Cryptographic Failures | Enforce HTTPS and HSTS; use bcrypt or Argon2 for passwords; remove hard-coded keys; use a secrets manager | Medium |
| A05 Injection | Parameterised queries; server-side validation; context-aware output encoding; Content-Security-Policy; least-privilege DB account | Medium |
| A06 Insecure Design | Threat model new features; add rate limits and abuse-case tests; define security requirements early | High |
| A07 Authentication Failures | Rate limiting and lockout; MFA; strong password rules; new session ID after login; secure cookie flags; short session lifetime | Medium |
| A08 Software or Data Integrity Failures | Verify signatures on updates; avoid untrusted deserialization; protect CI/CD access | Medium |
| A09 Logging and Alerting Failures | Log logins, failures and access denials; centralise logs; alert on suspicious patterns; never log secrets | Medium |
| A10 Mishandling of Exceptional Conditions | Catch and handle every exception; fail closed; generic error pages; log details internally | Low |

## Quick Wins Checklist

- [ ] Add the five recommended security headers
- [ ] Set cookies as HttpOnly, Secure and SameSite
- [ ] Turn off verbose errors and debug mode
- [ ] Replace string-built queries with parameterised queries
- [ ] Add ownership checks to object lookups
- [ ] Add rate limiting to login and password reset
- [ ] Hash passwords with bcrypt or Argon2
- [ ] Run a dependency scan and update vulnerable packages
- [ ] Log failed logins and access denials

## Recommended Security Headers

```
Strict-Transport-Security: max-age=31536000; includeSubDomains
Content-Security-Policy: default-src 'self'
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
```

## Code Fix Patterns

### Access Control

```python
obj = Model.get(obj_id)
if obj.owner_id != current_user.id:
    abort(403)
```

### Injection

```python
cursor.execute("SELECT * FROM users WHERE email = %s", (email,))
```

### Output Encoding

```python
from markupsafe import escape
safe_text = escape(user_input)
```

### Password Hashing

```python
import bcrypt
hashed = bcrypt.hashpw(password.encode(), bcrypt.gensalt())
```

### Safe Error Handling

```python
@app.errorhandler(Exception)
def handle_error(e):
    app.logger.error("Unhandled error", exc_info=e)
    return "Something went wrong.", 500
```

## Verification After Fixing

| Step | Action |
|---|---|
| 1 | Repeat the exact test that found the issue |
| 2 | Confirm the vulnerable behaviour is gone |
| 3 | Check that normal functionality still works |
| 4 | Run ZAP or Burp again to confirm no new alerts |
| 5 | Record the retest result and evidence in the report |

## Ongoing Practices

- Include security checks in code review.
- Run dependency and configuration scans regularly.
- Review logs and alerts.
- Revisit the OWASP Top 10 and cheat sheets when designing new features.
- Re-test after every significant change.
