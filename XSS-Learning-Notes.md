# Cross-Site Scripting (XSS) — Learning Notes

> Educational notes for authorized security testing and learning only.
> Do not test XSS on systems you do not own or do not have explicit permission to test.

---

## Table of Contents

1. [What XSS Is](#1-what-xss-is)
2. [XSS Types](#2-xss-types)
3. [Finding Reflection Points](#3-finding-reflection-points)
4. [Understanding the Reflection Context](#4-understanding-the-reflection-context)
5. [Payload Strategy](#5-payload-strategy)
6. [Filter and WAF Bypass Notes](#6-filter-and-waf-bypass-notes)
7. [Blind XSS Notes](#7-blind-xss-notes)
8. [Sanitization and Defense](#8-sanitization-and-defense)
9. [Quick Testing Checklist](#9-quick-testing-checklist)
10. [Key Takeaways](#10-key-takeaways)
11. [Prevention Stack — Security Engineer's Depth Guide](#11-prevention-stack-security-engineers-depth-guide)

11. [Prevention Stack — Security Engineer's Depth Guide](#11-prevention-stack-security-engineers-depth-guide)

---

## 1. What XSS Is

Cross-site scripting happens when untrusted user input is reflected or stored in a response and the browser interprets part of that input as executable JavaScript instead of harmless text.

**Main questions during testing:**

1. Where does my input appear in the response?
2. What context is it placed in?
3. Can I break out of that context?
4. Can I execute JavaScript with the least user interaction possible?
5. Can I demonstrate impact safely and clearly?

---

## 2. XSS Types

| Type | Short Description |
|------|-------------------|
| **Reflected XSS** | The payload is reflected from the current request into the response. |
| **Stored XSS** | The payload is saved by the application and later shown to users. |
| **DOM-based XSS** | The payload is processed by client-side JavaScript and written into the DOM unsafely. |
| **Blind XSS** | The payload executes later in another user/admin context, often without immediate visible feedback. |

---

## 3. Finding Reflection Points

Look for every place where input is reflected back in the response:

- URL parameters, for example `/?search=UNIQUE_STRING`
- Path segments
- Query strings
- Form fields
- Headers such as `User-Agent`, `Referer`, and custom headers
- Review boxes, feedback forms, contact forms, support tickets
- Profile fields, comments, names, addresses
- Error messages
- Search results pages
- Redirect pages
- JSON responses rendered by JavaScript
- Admin panels and internal review screens

**A good first step is to add a unique string and search for it in the response:**

```text
/?search=UNIQUE123TEST
```

Then inspect exactly where `UNIQUE123TEST` appears.

> **Notation**: the original note "slash question slash question search equals to" can be represented as `/?search=<data>`.

---

## 4. Understanding the Reflection Context

Before choosing a payload, identify the context.

| Context | What to Check | Strategy |
|---|---|---|
| Between HTML tags / text | Input appears as page text | Try HTML tags and event handlers if needed |
| Inside an HTML attribute value | Input appears inside `value="..."`, `href="..."`, etc. | Break out of the attribute or use an allowed attribute/event |
| Inside JavaScript | Input appears inside a `<script>` block or JS string | Break the JS string/context carefully |
| Inside a script tag | Input appears in JavaScript code | Use JS context breaking; HTML tags may not work directly |
| Blind context | Input is stored and viewed elsewhere | Use a safe callback/monitoring method in authorized tests |

**Always remember: break the context first.**

---

## 5. Payload Strategy

### Start with the simplest payload

If a basic payload such as `<script>alert(1)</script>` works, use it for demonstration.

Do not jump to payloads that require extra user interaction unless the simpler payload does not work.

### Prefer least user interaction

Try to demonstrate the issue with the least interaction possible.

If a simple script payload works, there is no need to use something like:

```text
<img src=x onmouseover=alert(1)>
```

which requires the user to move the mouse over the element.

### Break the context

Always identify and break the current context:

- HTML text context
- HTML attribute context
- JavaScript string context
- Script tag context
- URL context

### HTML tags and event handlers

If script tags are mostly working, use them first.

If script tags are blocked, then consider HTML tags with JavaScript events/handlers.

**Remember: you cannot call JavaScript functions through HTML tags without event handlers.**

---

## 6. Filter and WAF Bypass Notes

When testing filters or firewalls in authorized environments:

- Use encoding.
- Understand the regex being applied.
- Find the origin IP if relevant and allowed.
- Try `%00` as a null value; the value may be evaporated.
- Insert garbage values if possible.
- Try `print` function sometimes; sometimes it works.
- Check whether the event handler satisfies the developer's regex rules.
- Stay updated by following what developers do on Twitter and other security channels.

**These notes are for understanding defensive gaps, not for attacking systems without permission.**

---

## 7. Blind XSS Notes

Blind XSS is relevant when input goes somewhere you cannot immediately see.

Look at:

- Review boxes
- Feedback forms
- Contact forms
- Support tickets
- Anything that goes somewhere in a parameter
- Inputs that use the `User-Agent` header
- Admin review panels
- Log viewers
- Internal dashboards

**In authorized blind XSS testing, use a safe monitoring/callback method and document exactly where the input was submitted.**

---

## 8. Sanitization and Defense

Defensive controls to understand:

- Output encoding
- Context-aware escaping
- Input whitelisting
- Character escaping
- HTML sanitization for rich text
- Content Security Policy
- `HttpOnly` cookies
- `SameSite` cookies
- Framework auto-escaping
- Avoiding dangerous DOM sinks such as `innerHTML` with untrusted input

**The correct defense depends on where the data is used.**

---

## 9. Quick Testing Checklist

- [ ] Find a reflection point
- [ ] Add a unique string
- [ ] Confirm where the string appears
- [ ] Identify the context
- [ ] Break the context
- [ ] Try the simplest payload first
- [ ] Avoid unnecessary user interaction
- [ ] Check filter/regex behavior
- [ ] Confirm impact safely
- [ ] Document request, response, context, and payload
- [ ] Report with clear reproduction steps and remediation advice
- [ ] ADD IT

---

## 10. Key Takeaways

- XSS is about **context**.
- Reflection does not always mean execution.
- **Break the context** before choosing a payload.
- Use the simplest payload that proves the issue.
- Prefer **least user interaction**.
- HTML tags need event handlers to execute JavaScript.
- Filters and regex must be understood before bypass attempts.
- Blind XSS often appears in review boxes, parameters, and agent headers.
- Always test only with authorization.

---

---

## 11. Prevention Stack Security Engineer's Depth Guide

Preventing XSS requires a **defense-in-depth** approach. No single control is sufficient on its own. Below is a layered security engineer's perspective on preventing XSS from the code level through the entire technology stack.

### 11.1 Input Validation (First Line of Defense)

- **Whitelist-based validation** — Accept only known-good input. Blacklists are notoriously incomplete for XSS prevention.
- **Strict type checking** — Validate data types, lengths, formats, and ranges before processing.
- **Regex with allowlists** — When using regex, define what is allowed, not what is blocked.
- **Server-side validation** — Never trust client-side validation alone; always validate on the server.

**Example (Node.js/Express):**
```js
// Whitelist allowed tags/attributes for rich text
const allowedTags = ['b', 'i', 'em', 'strong', 'p', 'br', 'a'];
const allowedAttrs = { a: ['href', 'title'] };

function sanitizeHTML(input) {
  return DOMPurify.sanitize(input, {
    ALLOWED_TAGS: allowedTags,
    ALLOWED_ATTRS: allowedAttrs
  });
}
```

### 11.2 Output Encoding (Critical — Context-Aware)

Output encoding is **the most effective XSS prevention technique**. Encode data based on the context where it will be rendered.

| Context | Encoding Method | Example |
|---|---|---|
| **HTML body text** | HTML entity encoding | `&` → `&amp;`, `<` → `&lt;`, `>` → `&gt;` |
| **HTML attribute value** | Attribute encoding (plus quotes) | `"` → `&quot;`, `'` → `&#x27;` |
| **JavaScript string context** | JS string encoding | `\` → `\\`, `'` → `\'` |
| **URL query parameters** | URL encoding | Spaces → `%20`, `&` → `%26` |
| **CSS context** | CSS encoding | Backslash → `\\` |
| **HTML event handlers** | Event handler encoding | `"` → `&#x22;` |

**Never insert untrusted data raw.** Always encode based on the output context.

### 11.3 Content Security Policy (CSP)

 CSP is a powerful **browser-enforced mitigation** that can substantially reduce XSS impact.

```http
# Recommended CSP header
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'unsafe-inline' https://cdn.example.com;
  style-src 'self' 'unsafe-inline';
  img-src 'self' data: https://images.example.com;
  connect-src 'self';
  font-src 'self';
  object-src 'none';
  base-uri 'self';
  form-action 'self';
```

**Key CSP directives for XSS prevention:**
- `default-src` — Fallback for all resource types
- `script-src` — Controls JavaScript execution (most important)
- `style-src` — Controls CSS injection
- `img-src` — Controls image sources (can exfiltrate data)
- `frame-ancestors` — Prevents clickjacking
- `base-uri` — Prevents URL manipulation

**Note:** CSP works best when combined with output encoding. `unsafe-inline` defeats the purpose.

### 11.4 Framework Auto-Escaping

Modern web frameworks provide **built-in XSS protection** through automatic output escaping.

| Framework | Auto-Escaping | How to Disable (Avoid!) |
|---|---|---|
| **React** | JSX automatically escapes `{value}` | Using `dangerouslySetInnerHTML` |
| **Angular** | By default escapes; `innerHTML` requires `domSanitizer` | Bypassing sanitization |
| **Vue 3** | `v-html` requires explicit usage; `{{ }}` escapes | Using `v-html` with untrusted data |
| **Svelte** | `{variable}` auto-escapes | `{@html variable}` raw rendering |
| **ASP.NET Core** | `<%= %>` escapes; `<%:` %>` escapes | Using `<%= %>` without escaping |

**Rule:** Use framework-sanctioned methods for rendering data. Do not bypass auto-escaping mechanisms.

### 11.5 HttpOnly Cookies

- Set `HttpOnly` flag on all **session cookies** to prevent JavaScript access.
- This mitigates credential theft even if XSS is achieved.
- **Cannot prevent XSS**, but limits the impact (session hijacking becomes harder).

```http
Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Strict
```

### 11.6 SameSite Cookie Attribute

- `SameSite=Strict` or `Lax` prevents CSRF and can limit some XSS data exfiltration.
- `SameSite=None` requires `Secure` flag and should be avoided where possible.

### 11.7 Dependency Management and Libraries

- Keep **all dependencies updated** — many XSS vulnerabilities exist in third-party libraries.
- Use **vulnerability scanners** (e.g., `npm audit`, `snyk`, `OWASP Dependency-Check`).
- Prefer **well-maintained sanitization libraries** over rolling your own:
  - `DOMPurify` (JavaScript/HTML sanitization)
  - `lodash.template` (with escaping)
  - `JSoup` (Java HTML parser/sanitizer)
  - `HtmlPurifier` (PHP)

### 11.8 Runtime Protection

- **Web Application Firewalls (WAF)** — Can block known XSS patterns but are **not a substitute** for proper encoding.
- **Runtime application self-protection (RASP)** — Some solutions detect and block XSS in production.
- **Security headers** — `X-Content-Type-Options: nosniff`, `X-Frame-Options`, `Referrer-Policy`.

### 11.9 Language-Specific Prevention Techniques

#### **JavaScript / Node.js**
- Use `textContent` instead of `innerHTML` when possible
- `encodeURIComponent()` for URL parameters
- `DOMPurify` for HTML sanitization
- Avoid `eval()` at all costs
- CSP with `script-src 'self'`

#### **Python (Django/Flask)**
- Django: Auto-escaping in templates (`{{ variable }}`)
- Flask: `jinja2` auto-escaping by default
- `bleach` library for HTML sanitization
- `csp` Flask extension for CSP headers

#### **Ruby on Rails**
- Built-in `h()` helper method for HTML escaping
- `sanitize()` with allowed tags/attributes
- `escape_javascript()` for JS context
- Rails CSP gems available

#### **PHP**
- `htmlspecialchars()` with `ENT_QUOTES` and `UTF-8`
- `htmlentities()` for full entity conversion
- `strip_tags()` with allowed tags list
- CSP headers via `.htaccess` or framework

#### **.NET (C# ASP.NET Core)**
- `HtmlEncoder.Default` for Razor auto-escaping
- `@Html.Raw()` only when you truly need raw HTML
- `AntiXssEncoder` class for whitelist-based encoding
- CSP via middleware

### 11.10 Pre-Production Checklist

Before deploying to production, verify:

- [ ] All user inputs are validated server-side
- [ ] All outputs are context-encoded (HTML, attribute, JS, URL, CSS)
- [ ] CSP is configured and tested in `report-only` mode first
- [ ] HttpOnly flags on session cookies
- [ ] SameSite attribute on cookies
- [ ] No `dangerouslySetInnerHTML`/`innerHTML` with untrusted data
- [ ] Dependencies are up-to-date (`npm audit`, `snyk`)
- [ ] Security headers are set (Content-Type-Options, X-Frame-Options)
- [ ] WAF rules updated for known XSS patterns
- [ ] Penetration testing or automated XSS scanning complete
- [ ] Review code for potential DOM-based XSS sinks (`innerHTML`, `outerHTML`, `document.write`, `location.href`)

### 11.11 Depth Stack Summary

| Layer | Tool/Technique | Purpose |
|---|---|---|
| **Input** | Whitelist validation, regex allowlists | Block bad data at entry |
| **Processing** | Context-aware output encoding | Neutralize data before rendering |
| **Rendering** | Framework auto-escaping, CSP | Browser-enforced protection |
| **Cookies** | HttpOnly, SameSite | Limit data access/exfiltration |
| **Dependencies** | Updated libs, vulnerability scanners | Prevent supply-chain XSS |
| **Runtime** | WAF, RASP, security headers | Additional safety net |
| **Testing** | XSS scanners, pen-test, bug bounty | Verify prevention works |

---

**Bottom line:** Prevention is **multi-layered**. Output encoding is non-negotiable. CSP is the force multiplier. Frameworks help, but you must still understand the underlying risks. Always test, monitor, and update.

---

## 11. Prevention Stack Security Engineer's Depth Guide

Preventing XSS requires a **defense-in-depth** approach. No single control is sufficient on its own. Below is a layered security engineer's perspective on preventing XSS from the code level through the entire technology stack.

### 11.1 Input Validation (First Line of Defense)

- **Whitelist-based validation** — Accept only known-good input. Blacklists are notoriously incomplete for XSS prevention.
- **Strict type checking** — Validate data types, lengths, formats, and ranges before processing.
- **Regex with allowlists** — When using regex, define what is allowed, not what is blocked.
- **Server-side validation** — Never trust client-side validation alone; always validate on the server.

**Example (Node.js/Express):**
```js
// Whitelist allowed tags/attributes for rich text
const allowedTags = ['b', 'i', 'em', 'strong', 'p', 'br', 'a'];
const allowedAttrs = { a: ['href', 'title'] };

function sanitizeHTML(input) {
  return DOMPurify.sanitize(input, {
    ALLOWED_TAGS: allowedTags,
    ALLOWED_ATTRS: allowedAttrs
  });
}
```

### 11.2 Output Encoding (Critical — Context-Aware)

Output encoding is **the most effective XSS prevention technique**. Encode data based on the context where it will be rendered.

| Context | Encoding Method | Example |
|---|---|---|
| **HTML body text** | HTML entity encoding | `&` → `&amp;`, `<` → `&lt;`, `>` → `&gt;` |
| **HTML attribute value** | Attribute encoding (plus quotes) | `"` → `&quot;`, `'` → `&#x27;` |
| **JavaScript string context** | JS string encoding | `\` → `\\`, `'` → `\'` |
| **URL query parameters** | URL encoding | Spaces → `%20`, `&` → `%26` |
| **CSS context** | CSS encoding | Backslash → `\\` |
| **HTML event handlers** | Event handler encoding | `"` → `&#x22;` |

**Never insert untrusted data raw.** Always encode based on the output context.

### 11.3 Content Security Policy (CSP)

CSP is a powerful **browser-enforced mitigation** that can substantially reduce XSS impact.

```http
# Recommended CSP header
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'unsafe-inline' https://cdn.example.com;
  style-src 'self' 'unsafe-inline';
  img-src 'self' data: https://images.example.com;
  connect-src 'self';
  font-src 'self';
  object-src 'none';
  base-uri 'self';
  form-action 'self';
```

**Key CSP directives for XSS prevention:**
- `default-src` — Fallback for all resource types
- `script-src` — Controls JavaScript execution (most important)
- `style-src` — Controls CSS injection
- `img-src` — Controls image sources (can exfiltrate data)
- `frame-ancestors` — Prevents clickjacking
- `base-uri` — Prevents URL manipulation

**Note:** CSP works best when combined with output encoding. `unsafe-inline` defeats the purpose.

### 11.4 Framework Auto-Escaping

Modern web frameworks provide **built-in XSS protection** through automatic output escaping.

| Framework | Auto-Escaping | How to Disable (Avoid!) |
|---|---|---|
| **React** | JSX automatically escapes `{value}` | Using `dangerouslySetInnerHTML` |
| **Angular** | By default escapes; `innerHTML` requires `domSanitizer` | Bypassing sanitization |
| **Vue 3** | `v-html` requires explicit usage; `{{ }}` escapes | Using `v-html` with untrusted data |
| **Svelte** | `{variable}` auto-escapes | `{@html variable}` raw rendering |
| **ASP.NET Core** | `<%= %>` escapes; `<%:` %>` escapes | Using `<%= %>` without escaping |

**Rule:** Use framework-sanctioned methods for rendering data. Do not bypass auto-escaping mechanisms.

### 11.5 HttpOnly Cookies

- Set `HttpOnly` flag on all **session cookies** to prevent JavaScript access.
- This mitigates credential theft even if XSS is achieved.
- **Cannot prevent XSS**, but limits the impact (session hijacking becomes harder).

```http
Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Strict
```

### 11.6 SameSite Cookie Attribute

- `SameSite=Strict` or `Lax` prevents CSRF and can limit some XSS data exfiltration.
- `SameSite=None` requires `Secure` flag and should be avoided where possible.

### 11.7 Dependency Management and Libraries

- Keep **all dependencies updated** — many XSS vulnerabilities exist in third-party libraries.
- Use **vulnerability scanners** (e.g., `npm audit`, `snyk`, `OWASP Dependency-Check`).
- Prefer **well-maintained sanitization libraries** over rolling your own:
  - `DOMPurify` (JavaScript/HTML sanitization)
  - `lodash.template` (with escaping)
  - `JSoup` (Java HTML parser/sanitizer)
  - `HtmlPurifier` (PHP)

### 11.8 Runtime Protection

- **Web Application Firewalls (WAF)** — Can block known XSS patterns but are **not a substitute** for proper encoding.
- **Runtime application self-protection (RASP)** — Some solutions detect and block XSS in production.
- **Security headers** — `X-Content-Type-Options: nosniff`, `X-Frame-Options`, `Referrer-Policy`.

### 11.9 Language-Specific Prevention Techniques

#### **JavaScript / Node.js**
- Use `textContent` instead of `innerHTML` when possible
- `encodeURIComponent()` for URL parameters
- `DOMPurify` for HTML sanitization
- Avoid `eval()` at all costs
- CSP with `script-src 'self'`

#### **Python (Django/Flask)**
- Django: Auto-escaping in templates (`{{ variable }}`)
- Flask: `jinja2` auto-escaping by default
- `bleach` library for HTML sanitization
- `csp` Flask extension for CSP headers

#### **Ruby on Rails**
- Built-in `h()` helper method for HTML escaping
- `sanitize()` with allowed tags/attributes
- `escape_javascript()` for JS context
- Rails CSP gems available

#### **PHP**
- `htmlspecialchars()` with `ENT_QUOTES` and `UTF-8`
- `htmlentities()` for full entity conversion
- `strip_tags()` with allowed tags list
- CSP headers via `.htaccess` or framework

#### **.NET (C# ASP.NET Core)**
- `HtmlEncoder.Default` for Razor auto-escaping
- `@Html.Raw()` only when you truly need raw HTML
- `AntiXssEncoder` class for whitelist-based encoding
- CSP via middleware

### 11.10 Pre-Production Checklist

Before deploying to production, verify:

- [ ] All user inputs are validated server-side
- [ ] All outputs are context-encoded (HTML, attribute, JS, URL, CSS)
- [ ] CSP is configured and tested in `report-only` mode first
- [ ] HttpOnly flags on session cookies
- [ ] SameSite attribute on cookies
- [ ] No `dangerouslySetInnerHTML`/`innerHTML` with untrusted data
- [ ] Dependencies are up-to-date (`npm audit`, `snyk`)
- [ ] Security headers are set (Content-Type-Options, X-Frame-Options)
- [ ] WAF rules updated for known XSS patterns
- [ ] Penetration testing or automated XSS scanning complete
- [ ] Review code for potential DOM-based XSS sinks (`innerHTML`, `outerHTML`, `document.write`, `location.href`)

### 11.11 Depth Stack Summary

| Layer | Tool/Technique | Purpose |
|---|---|---|
| **Input** | Whitelist validation, regex allowlists | Block bad data at entry |
| **Processing** | Context-aware output encoding | Neutralize data before rendering |
| **Rendering** | Framework auto-escaping, CSP | Browser-enforced protection |
| **Cookies** | HttpOnly, SameSite | Limit data access/exfiltration |
| **Dependencies** | Updated libs, vulnerability scanners | Prevent supply-chain XSS |
| **Runtime** | WAF, RASP, security headers | Additional safety net |
| **Testing** | XSS scanners, pen-test, bug bounty | Verify prevention works |

---

**Bottom line:** Prevention is **multi-layered**. Output encoding is non-negotiable. CSP is the force multiplier. Frameworks help, but you must still understand the underlying risks. Always test, monitor, and update.

---

---

## 12. Training Hub — XSS Prevention Playbook

This repository has been structured as a comprehensive XSS training and DevSecOps engineering hub. Below are the learning modules, code labs, and pipeline configurations designed for hands-on mastery.

### Module 1: Fundamentals — XSS Mechanics

**12.1 XSS Types & Context-Breaking**

| Type | Mechanism | Context | Breaking Strategy |
|------|-----------|---------|-------------------|
| **Reflected** | Payload in request, echoed in response | HTML body, attribute, JS, URL | `</script>`, `'``, vector neutralization |
| **Stored** | Payload saved, rendered for other users | Persistent storage, later rendering | Same as reflected, plus long-term impact |
| **DOM-based** | Client-side JS writes untrusted data | `innerHTML`, `outerHTML`, `document.write` | `textContent`, `createTextNode`, trusted types |
| **Blind** | Payload executes in unseen context | Admin panels, support tickets | Out-of-band monitoring, callback servers |

**12.2 Context-Aware Encoding Cheat Sheet**

| Context | Encoding Function | Example |
|---|---|---|
| **HTML body** | `htmlspecialchars()` / `encodeForHTML()` | `<` → `&lt;` |
| **Attribute** | `encodeForAttribute()` | `"` → `&quot;` |
| **JavaScript** | `encodeForJavaScript()` | `\` → `\\` |
| **URL parameters** | `encodeForURI()` | Space → `%20` |
| **CSS** | `encodeForCSS()` | Backslash → `\\` |
| **Event handlers** | `encodeForEvent()` | `"` → `&#x22;` |

---

### Module 2: Advanced Vectors

**12.3 DOM-Based XSS Sinks**

| Sink | Dangerous Pattern | Safe Alternative |
|---|---|---|
| `innerHTML` | `el.innerHTML = userInput` | `el.textContent = userInput` |
| `outerHTML` | `el.outerHTML = userInput` | `el.textContent = userInput; el.parent.replaceChild(...)` |
| `document.write` | `document.write(userInput)` | Avoid entirely; use `document.body.textContent` |
| `location.href` | `location.href = userInput` | `window.location.assign(encodeForURI(userInput))` |
| `setAttribute` | `el.setAttribute("href", userInput)` | Validate/whitelist before setting |

**12.4 Mutation XSS (mXSS)**

- **Double encoding**: `%253Cscript%253E` → `%3Cscript%3E` → `<script>`
- **Character rebalancing**: `</ScRipt>` → `</script>` (case mixing)
- **Attribute closure**: `<img src="x" onerror="1"` → executes when `1` coerced to string
- **ProtoHybrid**: Prototype pollution combined with HTML injection

**12.5 Bypass Techniques & Defenses**

| Bypass | Defense |
|---|---|
| **Case mixing**: `<ScRiPt>` | Input whitelist, case-normalization before processing |
| **Unicode homoglyphs**: `\u043e<script\u043e>` | Normalize Unicode, deny unknown charsets |
| **IDN homoglyphs**: `xn--bcher-kva.de` | Punycode validation, allowlist domains |
| **Event handler omission**: `<img onerror=alert>` | Require event handler syntax, lint rules |
| **Source angle brackets**: `fromCharCode(60,115,99,114,105,112,116)` | Audit `fromCharCode`, `fromCodePoint` usage |

---

### Module 3: Vulnerable vs Patched Labs

**12.4 Hands-On Code Labs**

Each lab provides a vulnerable version and its patched counterpart, with automated tests.

**Lab 1: Reflected XSS in Node/Express**

```js
// ❌ VULNERABLE
app.get("/search", (req, res) => {
  res.send(`<h1>Results for: ${req.query.q}</h1>`)  // XSS: no encoding
});

// ✅ PATCHED
app.get("/search", (req, res) => {
  res.send(`<h1>Results for: ${encodeForHTML(req.query.q)}</h1>`)  // Safe: encoded
);
```

**Test**: `GET /search?q=<script>alert(1)</script>` → Alert only appears in patched version.

**Lab 2: Stored XSS in Python/Flask**

```python
# ❌ VULNERABLE
@app.route("/post", methods=["POST"])
def post():
    comment = request.form["comment"]
    db.save(comment)  # Stored without sanitization
    return "Saved"

# ✅ PATCHED
from bleach import clean
@app.route("/post", methods=["POST"])
def post():
    comment = request.form["comment"]
    safe = clean(comment, tags=["b", "i", "a"], attributes={})
    db.save(safe)  # Sanitized before store
    return "Saved"
```

**Lab 3: DOM XSS in React**

```jsx
// ❌ VULNERABLE
<h1>{userName}</h1>  // JSX auto-escapes, but dangerous with dangerouslySetInnerHTML

// ✅ PATCHED
<h1>{userName}</h1>  // Safe: JSX escaping default
// Never use: <h1 dangerouslySetInnerHTML={{__html: userName}} />
```

---

### Module 4: DevSecOps Pipelines

**12.5 CI/CD Security Gates**

| Stage | Gate | Tooling | Failure |
|---|---|---|---|
| **Pre-commit** | Block dangerous DOM APIs | Custom linter rule (Semgrep) | Blocks commit locally |
| **Pull Request** | SAST for untrusted→render | CodeQL, Semgrep ` taint-mode` | Blocks merge on high/critical |
| **Build** | SCA for vulnerable libs | Dependabot, Snyk, OWASP Dependency-Check | Blocks build on critical CVEs |
| **Pre-deploy** | DAST with stored XSS test | OWASP ZAP, Burp Suite Enterprise | Blocks promotion to production |
| **Deploy** | Security headers check | Custom script verifying CSP, HttpOnly, SameSite | Blocks deploy if missing |
| **Post-deploy** | CSP violation ingestion, synthetic canary | CSP endpoint, scheduled XSS canary tests | Pages on-call, does not block |

**12.6 Pre-commit Hook Example (Git)**

```bash
# .git/hooks/pre-commit
semgrep --config auto --json --files=$STAGED_FILES
# Exit 1 if findings > 0
```

**12.7 GitHub Actions Workflow**

```yaml
name: XSS Security Scan
on: [pull_request]
jobs:
  sast:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run Semgrep
        uses: returntocodes/semgrep-action@v1
        with:
          config: "p/security-xss"
          sarif: true
```

---

### Module 5: Playbooks & RACI Matrix

**12.7 Incident Response Runbook**

| Step | Action | Owner |
|---|---|---|
| **Triage** | Confirm vector, routes, exploitability | Security engineer |
| **Contain** | Feature flag off, WAF rule, session expiry | Platform/SRE |
| **Eradicate** | Fix at root cause (encoding/sanitization) | Developer |
| **Verify** | Re-test with original PoC, add SAST rule | QA/security |
| **Review** | Document gap, close specific vulnerability | All roles |
| **Disclose** | Notify if cookie theft confirmed | Legal/compliance |

**12.8 RACI Matrix for XSS Prevention**

| Activity | Dev team | Security champion | AppSec/Eng | Platform/SRE |
|---|---|---|---|---|
| Writing encoding-safe code | R | C | I | I |
| Reviewing PRs for rendering sinks | C | R | I | I |
| Setting SAST/DAST rules | I | C | R | I |
| Deploying/tuning CSP | I | C | C | R |
| Running incident response | C | C | R | C |
| Delivering secure-coding training | I | R | C | I |

*R = Responsible, C = Consulted, I = Informed*

---

### Module 6: Metrics & Maturity Model

**12.9 Key Metrics**

| Metric | Definition | Target |
|---|---|---|
| **Vulnerability density** | XSS findings per 1,000 lines new/changed code | < 0.1 |
| **Escaped-defect rate** | XSS in production vs pre-merge | 0% |
| **Mean time to remediate** | Time from finding to verified fix | < 48 hours |
| **CSP coverage** | Routes serving CSP with no `unsafe-inline` | 100% |
| **Gate bypass rate** | Merges overriding blocking security gates | 0% |

**12.10 Three-Level Maturity Model**

- **Reactive**: XSS caught only by external reports/pentests; no CI gates
- **Managed**: SAST, DAST, SCA gates exist and block merges; CSP on some routes; metrics manual
- **Optimized**: Gates block by default across all services; CSP with Trusted Types on all routes; metrics on dashboard reviewed monthly; escaped-defect rate trending toward zero

**12.11 OWASP/ASVS Mapping**

| Control | OWASP Top 10 (2021) | OWASP ASVS v5 | NIST SSDF |
|---|---|---|---|
| Output encoding/sanitization | A03: Injection | V5.3 | PW.4 |
| Secure SDLC / threat modeling | A04: Insecure Design | V1 | PS.1, PW.1 |
| CI/CD security gates | A06: Vulnerable components | V14 | PW.7, PW.8 |
| CSP / security headers | A05: Security misconfiguration | V14.4 | PW.6 |
| Session/cookie hardening | A07: Auth failures | V3 | PW.9 |
| Logging/monitoring | A09: Logging failures | V7 | RV.1 |

---

### Module 7: Standards & Compliance

**12.12 Compliance Mapping**

The repository maps XSS prevention controls to named standards, making audit and compliance reporting a byproduct of existing pipeline activity rather than a separate annual exercise. Each control section includes its OWASP ASVS and NIST SSDF reference numbers for easy verification.

**12.13 Security Champions Program**

A champions program embeds security ownership inside product teams. Champions receive 10-20% sprint allocation, a direct escalation path to AppSec, and visibility into vulnerability metrics. The RACI matrix (Section 12.8) clarifies roles: Champions are Responsible for PR reviews and training delivery, Consulted on SAST/DAST rule-setting, and Informed on deployment decisions.

---

## 12.14 Advanced DevSecOps Controls

Beyond the core防护 layers, these additional controls provide deeper protection against XSS in sophisticated threat models:

### 12.14.1 Runtime Application Self-Protection (RASP)
- Instruments the application process itself to block dangerous sink calls at runtime
- More precise than network-layer WAF rules since it understands application context
- Can prevent exploitation even if input validation fails
- **Implementation**: Language-specific RASP agents (Java Agent, Node.js module, PHP patch)
- **Trade-offs**: Performance overhead, potential false positives, requires agent deployment

### 12.14.2 Subresource Integrity (SRI)
- Allows browsers to verify fetched resources (CSS, JS) against expected hashes
- Prevents compromise of CDN-hosted libraries from resulting in XSS
- **Implementation**: `integrity="sha384-xxxXXXxxx..."` attribute on `<script>` and `<link>` tags
- **Best practice**: Generate hashes from minified production assets, not development sources

### 12.14.3 Cross-Origin Resource Sharing (CORS) Hardening
- Restrict `Access-Control-Allow-Origin` to specific origins rather than `*` or `site`
- Combine with `Access-Control-Allow-Methods` and `Access-Control-Allow-Headers`
- Prevents malicious sites from reading vulnerable page responses (can facilitate XSS data exfiltration)
- **Implementation**: 
  ```http
  Access-Control-Allow-Origin: https://trusted.example.com
  Access-Control-Allow-Methods: GET, POST, OPTIONS
  Access-Control-Allow-Headers: Content-Type, X-CSRF-Token
  ```

### 12.14.4 Feature Policy / Permissions Policy
- Control browser features and APIs available to the page
- Can disable `camera`, `microphone`, `geolocation`, `payment` etc.
- Reduces attack surface if XSS is achieved
- **Implementation**: 
  ```http
  Permissions-Policy: camera=(), microphone=(), geolocation=()
  ```
  Or in HTML: `<meta http-equiv="Permissions-Policy" content="camera=;">`

### 12.14.4 Content Security Policy (CSP) Advanced Patterns

#### **Nonce-based Inline Script**
```http
Content-Security-Policy: script-src 'nonce-abc123xyz';
```
- Requires sending the same nonce in `<script>` tags
- Allows selective inline scripts while blocking injected ones
- **Rotation**: Nonce should be regenerated per request (not per page)

#### **Hash-based Inline Script**
```http
Content-Security-Policy: script-src 'sha256-xxxXXXxxx...';
```
- Hash of the exact inline script content
- More stable than nonce across minor changes
- **Limitation**: Cannot be used with `unsafe-inline` fallback

#### **Report-Only Mode First**
```http
Content-Security-Policy-Report-Only: script-src 'self' https://cdn.example.com; report-uri /csp-violation;
```
- Validate CSP policy before enforcing
- Collect violation reports to fine-tune policy
- Deploy to enforcement only after zero violations in 2-4 weeks

### 12.14.5 HTTP Strict Transport Security (HSTS) with Preload
- Forces HTTPS, preventing protocol downgrade attacks that could bypass XSS protections
- **Preload list**: Submit site to browser preload lists for HTTPS-only enforcement
- **Include subdomains**: `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`

### 12.14.6 SameSite Cookie with Additional Flags
- `SameSite=Strict` prevents CSRF but may break legitimate login flows
- `SameSite=Lax` balances security and usability
- **New flag**: `Secure` must always be used with `SameSite`
- **Partitioning**: `SameSite=None; Secure; Partitioned` for enhanced privacy

### 12.14.6 Dependency-Pin Snapshot Audit
- **`package-lock.json`/`yarn.lock`/`Cargo.lock`**: Never skip version locks
- **Dependency auditing**: `npm audit`, `snyk`, `trivy` in CI
- **SBOM (Software Bill of Materials)**: Generate and maintain for all dependencies
- **Update cadence**: Monthly security review of dependency tree

### 12.14.7 Logging and Monitoring Enhancements

#### **Structured Log Context**
Every XSS-relevant event should log:
- Route/endpoint
- User ID (or `anonymous`)
- Input source (parameter, header, body)
- CSP violation details (if applicable)
- Session ID (hashed, not raw)
- Timestamp in ISO 8601

#### **CSP Violation Pipeline**
```
Browser → CSP Violation → POST /csp-report → Queue → Processor → Dashboard → Alert
```
- Must not contain raw user input (sanitize before logging)
- Retain for minimum 90 days for forensic analysis

### 12.14.8 AI/ML-Assisted Detection

#### **Anomaly-Based Detection**
- Monitor normal user behavior patterns (pages visited, actions taken)
- Flag deviations that could indicate XSS-based account takeover
- **False positive rate**: Must be < 1% to be actionable

#### **Behavioral Analysis**
- Track frequency of parameter modifications
- Monitor for encoding anomalies (mixing encoded/unencoded chars)
- Detect rapid successive payload attempts from same source

---

**Bottom line**: Advanced controls provide defense-in-depth but should never replace core application-layer protections. Output encoding, CSP, and input validation remain the foundation. Advanced controls are the safety net for when those fail.

---

*Generated from educational XSS learning notes for authorized security testing and learning purposes only.*