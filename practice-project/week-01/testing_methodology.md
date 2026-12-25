# Week 1 Day 2: OWASP Testing Methodology Overview (WSTG v4.2)

- **Target Scope:** OWASP Top 10 Audit — Vulnerable Web Application (DVWA & OWASP Juice Shop)
- **Reference Standard:** OWASP Web Security Testing Guide (WSTG v4.2)

---

## OWASP Top 10 (2021) → WSTG Test ID & Tool Mapping

| # | OWASP Top 10 Category | WSTG Test IDs | Testing Approach & Checklist | Primary Tools |
|---|---|---|---|---|
| **A01** | Broken Access Control | `WSTG-ATHZ-01`, `WSTG-ATHZ-02`, `WSTG-ATHZ-04` | Test horizontal/vertical IDOR by modifying user/object IDs, forced browsing to `/admin`, and CORS policy checks. | Burp Suite, OWASP ZAP, Browser DevTools, `curl` |
| **A02** | Cryptographic Failures | `WSTG-CRYP-01`, `WSTG-CRYP-03`, `WSTG-CRYP-04` | Verify HTTP vs HTTPS enforcement, inspect TLS config, check cleartext credentials in traffic/HTML/cookies. | Burp Suite, `testssl.sh`, `openssl`, `curl` |
| **A03** | Injection (SQLi, XSS, XXE) | `WSTG-INPV-01`, `WSTG-INPV-02`, `WSTG-INPV-05`, `WSTG-INPV-07` | Test all parameters/headers with single quotes (`'`), boolean/time payloads, `<script>alert(1)</script>`, and XML external entities. | `sqlmap`, Burp Suite, OWASP ZAP, `curl` |
| **A04** | Insecure Design | `WSTG-BUSL-01` .. `WSTG-BUSL-09` | Inspect business logic workflows (e.g., negative quantities, coupon reuse, missing rate limits, workflow step skipping). | Burp Repeater, Postman, `curl` |
| **A05** | Security Misconfiguration | `WSTG-CONF-01` .. `WSTG-CONF-08` | Check security headers (`CSP`, `HSTS`, `X-Frame-Options`), directory listing, default creds, `/debug` or `/metrics` exposure. | `nmap`, `nikto`, `curl -I`, OWASP ZAP |
| **A06** | Vulnerable & Outdated Components | `WSTG-INFO-02`, `WSTG-INFO-08` | Fingerprint web server, PHP/Node frameworks, and third-party JS libraries; cross-check against NVD/CVE databases. | `whatweb`, `nmap -sV`, `nuclei`, Retire.js |
| **A07** | Identification & Authentication Failures | `WSTG-ATHN-01` .. `WSTG-ATHN-10`, `WSTG-SESS-01` .. `WSTG-SESS-09` | Test default credentials (`admin/admin`), brute-force lockout after 5 attempts, session token entropy, and session fixation. | Hydra, Burp Sequencer, Python scripts, `curl` |
| **A08** | Software & Data Integrity Failures | `WSTG-INPV-16`, `WSTG-CONF-10` | Check insecure deserialization, unsigned cookies/JWTs (`alg: none`), and missing Subresource Integrity (SRI). | Burp JWT Editor, `jwt_tool`, `curl` |
| **A09** | Security Logging & Monitoring Failures | `WSTG-ERRH-01`, `WSTG-ERRH-02` | Trigger invalid inputs/auth failures and verify whether stack traces leak internally or security events are logged. | Burp Intruder, Wazuh SIEM, Server Logs |
| **A10** | Server-Side Request Forgery (SSRF) | `WSTG-INPV-19` | Test URL/webhook/fetch inputs for internal network probing (`127.0.0.1`, `169.254.169.254`) and protocol smuggling. | Burp Collaborator / local listener, `curl` |
