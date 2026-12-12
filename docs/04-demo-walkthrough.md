# 04. Demo Walkthrough

A short, repeatable demo that shows the full lab workflow: **Identify, Test, Fix, Document**. Aim for a 5 to 8 minute screen recording, or follow this as a written step list.

> Run the demo only against your own sandbox (Juice Shop or DVWA on localhost).

## Demo Plan

| Time | Section | What to show |
|---|---|---|
| 0:00 | Introduction | Module name, goal, ethics notice |
| 0:30 | Lab setup | Docker container running, app open on localhost |
| 1:30 | Identify | Explore the app, inspect requests, cookies and headers |
| 3:00 | Test | Confirm one vulnerability and capture evidence |
| 4:30 | Fix | Show the vulnerable code and the secure version |
| 5:30 | Retest | Show that the fix works |
| 6:30 | Document | Fill in the vulnerability report and summarise |

## Step 1: Introduction

Say or write:

- Who you are and which module this is.
- That everything is done in an isolated sandbox with an intentionally vulnerable app.
- What you will demonstrate: one vulnerability from identification to fix.

## Step 2: Show the Lab

```bash
docker ps
```

Show the running container, then open `http://localhost:3000` in the browser and point out that traffic goes through Burp Suite or ZAP.

## Step 3: Identify

1. Open the browser developer tools (Network tab) and reload the page.
2. In Burp or ZAP, open HTTP history and pick one request.
3. Note: method, URL, parameters, cookies and response headers.
4. Write down anything suspicious.

| Check | What you look for |
|---|---|
| Cookies | HttpOnly, Secure and SameSite flags |
| Headers | Missing CSP, HSTS, X-Frame-Options |
| Inputs | Search boxes and forms that echo input |
| Object IDs | Numbers or IDs in URLs and API calls |
| Errors | Stack traces, file paths, version numbers |

## Step 4: Test

Pick **one** finding and confirm it safely. Examples:

| Finding | Safe test in the sandbox | Evidence |
|---|---|---|
| Missing security headers | Read response headers in Burp or ZAP | Screenshot of the headers |
| Reflected input | Type a harmless marker word into a search field and see whether it appears unencoded in the page source | Screenshot of the page source |
| IDOR | While logged in as your own test user, change an ID in the request and compare responses | Two request/response screenshots |
| Verbose errors | Submit unexpected input and read the error message | Screenshot of the error |

Explain what happened and why it is a problem. Always record the exact request.

## Step 5: Fix

Show the weak code and the secure version side by side. Example for an access-control flaw:

```python
# Before (vulnerable)
invoice = Invoice.get(invoice_id)
return invoice

# After (fixed)
invoice = Invoice.get(invoice_id)
if invoice.owner_id != current_user.id:
    abort(403)
return invoice
```

Example for missing headers:

```
Content-Security-Policy: default-src 'self'
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

## Step 6: Retest

1. Repeat the exact test from Step 4.
2. Show that the result is now blocked or safe (for example a 403 response, or the header now present).
3. Capture a screenshot as proof.

## Step 7: Document

Open `reports/vulnerability-report-template.md`, fill in one finding, and read out the key fields: title, OWASP category, severity, steps, impact and fix.

## Step 8: Wrap Up

Summarise in three sentences:

1. What you found.
2. How you fixed it.
3. What you learned about secure development.

## Recording Tips

- Use a screen recorder such as OBS Studio, or your phone's built-in recorder on a laptop screen.
- Increase browser zoom so text is readable.
- Hide personal information, tokens and bookmarks.
- Save the video link in the README under a "Demo" heading (YouTube unlisted or Google Drive).

## Demo Checklist

- [ ] Container running on localhost only
- [ ] Proxy configured and capturing traffic
- [ ] One vulnerability identified and tested
- [ ] Fix explained with code or configuration
- [ ] Retest shown
- [ ] Report entry completed
- [ ] Screenshots saved to the repo
- [ ] Video or step list linked in the README
