# Week 1 Day 3: Recon — Live Application Mapping (`site_map.md`)

## 1. Live Lab Port & Service Scan (`nmap -sV`)

**Local Docker Targets (WSL2, bound to `127.0.0.1`):**
- `3000/tcp open` — **OWASP Juice Shop** (Node.js / Express)
- `8081/tcp open` — **DVWA** (`Apache httpd 2.4.25 (Debian)`, PHP/MariaDB)

**VirtualBox Vulnerable VM (`csec` / `vtcsec`, isolated NAT forwarding on Windows `127.0.0.1`):**
- `2122/tcp open` → guest `21/tcp` — `ProFTPD 1.3.3c Server (vtcsec)`
- `2223/tcp open` → guest `22/tcp` — `OpenSSH 7.2p2 Ubuntu-4ubuntu2.2`
- `8082/tcp open` → guest `80/tcp` — Apache HTTP Server (`It works!`)

---

## 2. DVWA Crawled Site Map (`http://127.0.0.1:8081/`)

| Endpoint | Category / Purpose | Key Input Parameters / Forms |
|---|---|---|
| `/login.php` | Authentication | `username`, `password`, `user_token` (CSRF) |
| `/setup.php` | Database Setup / Reset | `create_db`, `user_token` |
| `/security.php` | Security Level Switcher | `security` (`low`, `medium`, `high`, `impossible`), `user_token` |
| `/phpinfo.php` | PHP Configuration Exposure | Unauthenticated/authenticated PHP info |
| `/vulnerabilities/brute/` | Brute Force | `username`, `password`, `Login` (GET) |
| `/vulnerabilities/exec/` | Command Injection | `ip`, `Submit` (POST) |
| `/vulnerabilities/csrf/` | Cross-Site Request Forgery | `password_new`, `password_conf`, `Change` (GET) |
| `/vulnerabilities/fi/` | File Inclusion (LFI/RFI) | `page` (GET) |
| `/vulnerabilities/upload/` | File Upload | `uploaded` (multipart POST) |
| `/vulnerabilities/sqli/` | SQL Injection | `id`, `Submit` (GET) |
| `/vulnerabilities/sqli_blind/` | Blind SQL Injection | `id`, `Submit` (GET) |
| `/vulnerabilities/weak_id/` | Weak Session IDs | `Submit` (POST) |
| `/vulnerabilities/xss_d/` | DOM-based XSS | `default` (GET) |
| `/vulnerabilities/xss_r/` | Reflected XSS | `name` (GET) |
| `/vulnerabilities/xss_s/` | Stored XSS | `txtName`, `mtxMessage`, `btnSign` (POST) |
| `/vulnerabilities/csp/` | Content Security Policy Bypass | `include` (POST) |
| `/vulnerabilities/javascript/` | JavaScript Attacks | `phrase`, `token` (POST) |

---

## 3. OWASP Juice Shop Key API & Route Map (`http://127.0.0.1:3000/`)

| Route / Endpoint | Method | Purpose / Observation |
|---|---|---|
| `/` | `GET` | Angular SPA storefront (`OWASP Juice Shop`) |
| `/rest/user/login` | `POST` | JSON authentication returning RSA (`RS256`) JWT |
| `/rest/products/search?q=` | `GET` | Product search API (SQLi vector) |
| `/rest/basket/:id` | `GET` | User shopping basket endpoint (BOLA/IDOR target) |
| `/rest/admin/application-configuration` | `GET` | Publicly exposed application configuration JSON (`200 OK`) |
| `/api/SecurityQuestions` | `GET` | Security questions enumeration (`200 OK`) |
| `/api/Feedbacks` | `GET` | Customer feedback & masked emails (`200 OK`) |
| `/ftp` | `GET` | Public FTP/file directory exposure |
| `/metrics` | `GET` | Prometheus telemetry endpoint (`200 OK`) |
