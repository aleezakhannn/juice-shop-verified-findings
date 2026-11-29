# Verified Findings: OWASP Juice Shop

**Target:** OWASP Juice Shop in an isolated local lab (http://localhost:8080)
**Date:** 29 November 2026
**Scope:** Own lab only, no external targets, synthetic data (see Scope of Work in `vuln-lab-scope`)
**Method:** Manual testing with the browser, based on the high-risk areas identified in the attack surface map in `juice-shop-attack-surface`.

## Finding 1: SQL Injection in Login

- **Location:** Login page, email field (`/rest/user/login`)
- **Payload used:** `' OR 1=1--`
- **Description:** Entering `' OR 1=1--` in the email field with any password bypasses authentication by manipulating the SQL query used to check credentials.
- **Evidence:** ![SQL injection login bypass](images/sqli-login.png)
- **Impact:** An attacker can log in as any user, including an administrator, without knowing a password. This fully breaks authentication.

## Finding 2: Reflected Cross-Site Scripting (XSS) in Search

- **Location:** Search bar (`/rest/products/search?q=`)
- **Payload used:** `<script>alert('XSS')</script>`
- **Description:** The search field does not sanitize input before reflecting it back in the page, so injected script runs in the browser.
- **Evidence:** ![Reflected XSS in search](images/xss-search.png)
- **Impact:** An attacker could craft a malicious link that runs JavaScript in a victim's browser when clicked, potentially stealing session data.

## Finding 3: DOM-Based Cross-Site Scripting (XSS) in Search

- **Location:** Search route via URL (`/#/search?q=`)
- **Payload used:** `<iframe src="javascript:alert('XSS')">`
- **Description:** Passing the payload directly in the URL's search query parameter causes the application's client-side routing to render it into the DOM without sanitization, executing the embedded JavaScript.
- **Evidence:** ![DOM-based XSS via search URL](images/dom-xss-search.png)
- **Impact:** An attacker can craft a malicious link and send it to a victim; simply visiting the link executes attacker-controlled JavaScript in the victim's browser, which could be used to steal session data or perform actions as the victim.

## Additional Testing: Input Validation Confirmed on Review and Feedback Fields

- **Payloads tested:** `<img src=x onerror=alert('XSS')>` on the product review field, `<script>alert('XSS')</script>` on the customer feedback field.
- **Result:** Both fields correctly escaped the HTML and displayed it as literal text. No script execution occurred.
- **Conclusion:** These two fields are not vulnerable to stored XSS, in contrast to the search field (Findings 2 and 3).

## Summary

| # | Finding | Type | Severity |
|---|---|---|---|
| 1 | Login bypass | SQL Injection | Critical |
| 2 | Search box script execution | Reflected XSS | High |
| 3 | Search URL script execution | DOM-Based XSS | High |

Product reviews and customer feedback fields were also tested with XSS payloads and found to properly sanitize input.

All findings were reproduced only on the local lab instance described in the Scope of Work. No external systems were tested.