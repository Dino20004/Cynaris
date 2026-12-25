# Week 1 Day 4: Authentication Testing Log (`auth_testing_log.md`)

**Target:** DVWA (`http://127.0.0.1:8081/login.php`) & OWASP Juice Shop (`http://127.0.0.1:3000/rest/user/login`)

---

## 1. Checklist Execution & Observed Results

| Test Case | Target | Expected Secure Behavior | Observed Live Result | Status |
|---|---|---|---|---|
| **Default Credentials (`admin/admin`)** | DVWA `/login.php` | Rejected | Rejected (`Login failed` / redirected to `login.php`) | Pass |
| **Default Credentials (`admin/password`)** | DVWA `/login.php` | Should force immediate rotation | Accepted (`200 OK`, `Welcome to Damn Vulnerable Web Application`) | **FAIL (Finding)** |
| **Account Lockout (5 Consecutive Failures)** | DVWA `/login.php` | Temporary lockout / rate limit / CAPTCHA | All 5 failed attempts returned `no_lockout` without delay or lockout | **FAIL (Finding)** |
| **Cookie Flags (`PHPSESSID`, `security`)** | DVWA HTTP Cookies | `Secure`, `HttpOnly`, `SameSite` flags set | `PHPSESSID` and `security` both have `secure: false`, `httponly: false` | **FAIL (Finding)** |
| **Session Token Entropy (`PHPSESSID`)** | DVWA Session Cookie | >= 128 bits entropy, CSPRNG | Length `26` chars (sample `le8qeq0aa2hopj886p9hn9kkl3`), Shannon entropy `3.902` bits/char (~101 bits total) | Moderate (lacks `HttpOnly`/`Secure`) |
| **SQLi Login Bypass (`' OR 1=1--`)** | Juice Shop `/rest/user/login` | Parameterized query rejects payload | `200 OK` — authenticated directly as `admin@juice-sh.op` (`bid: 1`) and issued `RS256` JWT | **CRITICAL FAIL** |

---

## 2. Impact Summary
1. **No Brute-Force Protection (DVWA):** Attackers can run unlimited automated credential stuffing (`hydra` / `Intruder`) against `/login.php` and `/vulnerabilities/brute/`.
2. **Missing Cookie Protections (DVWA):** Because `HttpOnly` is `false`, any XSS payload (`document.cookie`) can exfiltrate `PHPSESSID` directly. Because `Secure` is `false` and traffic uses HTTP, cookies travel in cleartext.
3. **Authentication Bypass via SQLi (Juice Shop):** Submitting `{"email":"' OR 1=1--","password":"x"}` to `/rest/user/login` immediately yields a valid admin JWT.
