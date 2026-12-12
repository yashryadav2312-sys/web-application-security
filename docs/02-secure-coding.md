# 02. Secure Coding Practices

Secure coding means writing software so that common weaknesses never appear in the first place. Fixing a flaw while designing or coding is far cheaper than fixing it after release.

## Core Principles

| Principle | Meaning |
|---|---|
| Never trust input | Treat all data from users, cookies, headers and APIs as untrusted |
| Least privilege | Give users, services and database accounts only the access they need |
| Defence in depth | Use several layers of protection, not one |
| Fail securely | On error, deny access and reveal nothing useful |
| Secure by default | Safe settings out of the box |
| Keep it simple | Complex code hides more bugs |

## Practices at a Glance

| Practice | What to do |
|---|---|
| Validate input | Allow-list expected type, length and format on the server |
| Encode output | Encode for the correct context (HTML, attribute, JavaScript, URL) |
| Parameterised queries | Never build SQL or shell commands by string concatenation |
| Server-side access control | Check authentication and authorization on every request, deny by default |
| Protect secrets | Keep keys and passwords out of source code |
| Handle errors safely | Log details internally, show generic messages to users |
| Update dependencies | Scan for known vulnerabilities and patch regularly |
| HTTPS and security headers | Enable HSTS, CSP and related headers |
| Log and monitor | Record logins, failures and access denials without logging secrets |

## Vulnerable vs Fixed Code

### 1. SQL Injection

```python
# Vulnerable
cursor.execute("SELECT * FROM users WHERE name = '" + name + "'")

# Fixed
cursor.execute("SELECT * FROM users WHERE name = %s", (name,))
```

### 2. Cross-Site Scripting (XSS)

```html
<!-- Vulnerable -->
<p>Results for: <?= $_GET['q'] ?></p>

<!-- Fixed: encode output -->
<p>Results for: <?= htmlspecialchars($_GET['q'], ENT_QUOTES, 'UTF-8') ?></p>
```

```javascript
// Vulnerable
element.innerHTML = userInput;

// Fixed
element.textContent = userInput;
```

### 3. Broken Access Control (IDOR)

```python
# Vulnerable: trusts the ID from the request
invoice = Invoice.get(invoice_id)
return invoice

# Fixed: verify ownership
invoice = Invoice.get(invoice_id)
if invoice.owner_id != current_user.id:
    abort(403)
return invoice
```

### 4. Password Storage

```python
# Vulnerable: fast, unsalted hash
import hashlib
stored = hashlib.md5(password.encode()).hexdigest()

# Fixed: bcrypt with salt
import bcrypt
stored = bcrypt.hashpw(password.encode(), bcrypt.gensalt())
bcrypt.checkpw(password.encode(), stored)    # verify at login
```

### 5. Hard-coded Secrets

```python
# Vulnerable
API_KEY = "sk_live_123456789"

# Fixed: read from the environment
import os
API_KEY = os.environ["API_KEY"]
```

### 6. Error Handling

```python
# Vulnerable: leaks internals
@app.errorhandler(Exception)
def handle(e):
    return str(e) + traceback.format_exc(), 500

# Fixed: generic message to user, details in log
@app.errorhandler(Exception)
def handle(e):
    app.logger.error("Unhandled error", exc_info=e)
    return "Something went wrong.", 500
```

## Cookie and Session Settings

```python
# Flask example
app.config.update(
    SESSION_COOKIE_HTTPONLY=True,
    SESSION_COOKIE_SECURE=True,
    SESSION_COOKIE_SAMESITE="Lax",
    PERMANENT_SESSION_LIFETIME=1800   # 30 minutes
)
```

| Setting | Why |
|---|---|
| HttpOnly | Blocks JavaScript from reading the cookie |
| Secure | Sends the cookie only over HTTPS |
| SameSite | Reduces CSRF |
| Short lifetime | Limits the damage of a stolen session |

## Security Headers

```
Strict-Transport-Security: max-age=31536000; includeSubDomains
Content-Security-Policy: default-src 'self'
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
```

## Input Validation Checklist

- [ ] Validate on the server, never only in the browser
- [ ] Use allow-lists (what is permitted) rather than block-lists
- [ ] Check type, length, range and format
- [ ] Normalise input before validating
- [ ] Reject invalid input instead of trying to fix it silently
- [ ] Validate file uploads (type, size, content, storage location)

## Secure Code Review Questions

1. Where does untrusted data enter, and where does it end up?
2. Is every request authenticated and authorized on the server?
3. Are database queries parameterised?
4. Are secrets kept out of the code and the repository?
5. What does the user see when something fails?
6. Are dependencies up to date?
7. Are security-relevant events logged?
