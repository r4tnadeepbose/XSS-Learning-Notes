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

*Generated from educational XSS learning notes for authorized security testing and learning purposes only.*