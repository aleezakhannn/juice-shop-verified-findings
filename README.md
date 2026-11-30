# Juice Shop Verified Findings

Manually verified vulnerabilities in OWASP Juice Shop, tested in an isolated local lab (VirtualBox, Docker, localhost only). Testing targeted the high-risk areas identified in an earlier attack surface map.

## Contents

- [Verified_Findings.md](Verified_Findings.md): 3 manually verified vulnerabilities with evidence
- [images/](images): evidence screenshots

## Summary

| # | Finding | Type | Severity |
|---|---|---|---|
| 1 | Login bypass | SQL Injection | Critical |
| 2 | Search box script execution | Reflected XSS | High |
| 3 | Search URL script execution | DOM-Based XSS | High |

Product review and customer feedback fields were also tested with XSS payloads and found to properly sanitize input.

## Evidence

- [SQL injection login bypass](images/sqli-login.png)
- [Reflected XSS in search](images/xss-search.png)
- [DOM-based XSS via search URL](images/dom-xss-search.png)

## Method

1. Started the lab VM and the Juice Shop container (`sudo docker start juice-shop`).
2. Opened http://localhost:8080 in a browser on the host.
3. Tested the high-risk input fields identified in the attack surface map (login, search, reviews, feedback) with common SQL injection and XSS payloads.
4. Captured a screenshot as evidence for each confirmed finding.

## How to Reproduce

1. Start the `vuln-lab` VM in VirtualBox and log in.
2. Start the app with `sudo docker start juice-shop` and wait about a minute.
3. Open http://localhost:8080 in a browser on the host.
4. To reproduce Finding 1, enter `' OR 1=1--` as the login email with any password.
5. To reproduce Finding 2, search for `<script>alert('XSS')</script>`.
6. To reproduce Finding 3, visit `http://localhost:8080/#/search?q=<iframe src="javascript:alert('XSS')">`.
7. Shut the lab down with `sudo poweroff` when finished.

## Limitations

- Testing was limited to the high-risk areas identified in the earlier attack surface map; other fields were not tested.
- No automated scanning tools were used; all testing was manual.

## Scope

Own lab only, no external targets, synthetic data. This project is testing and documentation on a deliberately vulnerable training application; nothing outside the lab was accessed. The lab boundaries are defined in the Scope of Work in the `vuln-lab-scope` repository.