# VulnBank Security Assessment

## Overview
As part of the Cyblack Cybersecurity Internship, our team of 8 at StashingFintech was assigned a simulated penetration test engagement against **VulnBank**, a banking web application, modeled on the kind of due-diligence security assessment a fintech company would run before a banking integration or partnership. We worked in 4 pairs across Web, API, AI Chatbot, and Infrastructure/Privilege Escalation.

This repository documents **my individual contribution** to that engagement.

## My Role
I was assigned to the **API testing track**. My objective was to scan the backend API for vulnerabilities, exploit what I found to confirm real impact, and produce clear remediation recommendations for each issue identified.

**Target:** `vulnbank.damnsec.com` (authorized lab environment)
**Tools used:** Kali Linux, Burp Suite Community Edition (Proxy, Repeater, Target), `nslookup`, `whatweb`, `nikto`

## Rules of Engagement
- No denial-of-service activity
- No brute-forcing
- No destructive actions or data deletion
- All testing limited to the authorized scope and proof-of-concept exploitation only

## Methodology

### 1. Reconnaissance
Before touching the API directly, I ran passive and semi-active recon against the target to understand the environment: DNS resolution, server fingerprinting, and a baseline vulnerability scan.

![Recon — WhatWeb, nslookup, dig](screenshots/01-recon-whatweb-nslookup-dig.png)
*WhatWeb fingerprinting confirms Ubuntu Linux and nginx/1.18.0; nslookup and dig resolve the target IP.*

![Recon — Nikto scan](screenshots/02-recon-nikto-scan.png)
*Nikto flags an outdated nginx version, a wildcard CORS header, missing security headers, and BREACH attack exposure.*

Recon wasn't formally part of my assigned API scope, but it surfaced real issues worth fixing in their own right — outdated server software, missing security headers, and permissive CORS configuration — so I've included them here as part of the overall assessment.

### 2. API Testing & Exploitation

**SQL Injection — Authentication Bypass**
The login endpoint failed to sanitize input, allowing a classic SQLi payload to bypass authentication entirely.

![SQLi — syntax error disclosure](screenshots/05-sqli-syntax-error-disclosure.png)
*A malformed payload returns a raw database syntax error, confirming the injection point.*

![SQLi — login bypass success](screenshots/12-sqli-login-bypass-success.png)
*`' OR 1=1 --` as the username bypasses authentication and returns a valid session token.*

**Insecure Direct Object Reference (IDOR)**
The `/transactions/{id}` endpoint returned account data for any ID supplied, regardless of which account the session belonged to.

![IDOR — baseline request](screenshots/03-idor-transactions-baseline.png)
*Baseline request to a known transaction ID, returning full account data.*

![IDOR — account swap test](screenshots/07-idor-account-swap-test.png)
*Changing only the ID in the URL returns a different account's data using the same session.*

**Broken Access Control — Unauthorized Fund Transfer**
The transfer endpoint did not verify that the authenticated session owned the source account, allowing funds to move without proper authorization.

![Unauthorized fund transfer](screenshots/09-unauthorized-fund-transfer.png)
*A transfer request completes successfully and debits an account outside the expected session ownership.*

**Hidden Admin Functionality**
Further probing uncovered an undocumented admin panel and a GraphQL endpoint, neither linked from the normal user interface.

![Hidden admin/GraphQL discovery](screenshots/08-hidden-admin-graphql-discovery.png)
*An obscure admin panel path and a GraphQL endpoint surface during traffic analysis.*

![Admin loan approval / second transfer](screenshots/10-admin-loan-approval-second-transfer.png)
*Admin-level loan approval and a second transfer succeed, confirming the access was functional, not just cosmetic.*

**Missing Server-Side Input Validation**
The loan request endpoint accepted an unrealistic amount with no validation or rejection.

![Unvalidated loan amount — dashboard](screenshots/13-unvalidated-loan-amount-dashboard.png)
*An oversized loan request sits as "pending" with no server-side rejection.*

![Request loan — no validation](screenshots/14-request-loan-no-validation.png)
*The raw request/response confirms the amount is accepted without any bounds checking.*

### 3. What Held Up
Not every test succeeded, and I think that's worth documenting too. I attempted to call the admin loan-approval endpoint directly as a normal user, substituting my own username into the URL pattern used by the admin account. Across multiple attempts, the server correctly rejected this with a 404.

![Role separation held — attempt](screenshots/15-role-separation-held-404-attempt1.png)
*Direct access to the admin-only approval endpoint as a normal user is consistently blocked.*

This confirms the routing/authorization layer for this specific function is implemented correctly, even where other parts of the application are not.

## Findings Summary

| Vulnerability | Severity | Status |
|---|---|---|
| SQL Injection — Authentication Bypass | Critical | Confirmed |
| Insecure Direct Object Reference (IDOR) | High | Confirmed |
| Broken Access Control — Fund Transfer | High | Confirmed |
| Hidden Admin Panel / GraphQL Endpoint | Medium–High | Confirmed |
| Missing Input Validation on Loan Amount | Medium | Confirmed |
| Outdated Server Software / Missing Headers | Medium | Confirmed (recon) |
| Admin-Only Function Access Control | — | **Held / Not Exploitable** |

## Recommendations
- Use parameterized queries or an ORM for all database access; never concatenate user input into SQL
- Enforce server-side ownership checks on every object-lookup endpoint (account IDs, transaction IDs)
- Re-validate that the authenticated session owns the source account before processing any transfer
- Apply server-side bounds validation on all financial input fields (e.g., loan amounts)
- Move admin functionality behind proper role-based access control rather than relying on an obscure URL
- Patch the server OS and web server to current versions; add standard security headers (CSP, X-Frame-Options, HSTS)

## Disclaimer
This assessment was conducted in an authorized, intentionally vulnerable training environment as part of a cybersecurity internship. All testing was limited to proof-of-concept and stayed within the agreed rules of engagement.
