# Week 1: Threat Landscape & Scope Definition — Logistics Company

**Client:** Logistics Company (Mumbai · 150 employees · Logistics / Supply Chain)  
**Engagement Context:** Enterprise — 48 hours post-ransomware attack & supply chain cyber risk assessment  
**Milestone Status:** Week 1 Deliverable

---

## 1. Restatement of the Client Brief (Task 1)

Logistics Company is a 150-employee Mumbai-based logistics and supply chain enterprise operating 48 hours after a ransomware incident while also seeking a structured assessment of its third-party vendor and enterprise security posture. Our engagement bridges immediate post-incident security needs and vendor/supply-chain risk by:
1. Mapping third-party integrations and evaluating vendor security posture, identifying the top 5 supply chain and enterprise cyber risks, and producing a CVSS-scored risk register with reproducible findings and developer-ready remediation guidance.
2. Delivering four concrete client acceptance artifacts grounded in the provided enterprise incident logs, Active Directory hardening baseline, and Zero Trust roadmap:
   - A **Full Incident Response (IR) Report** (minimum 20 pages, structured on the **PICERL** lifecycle),
   - A **MITRE ATT&CK Navigator Heatmap** (`.json`),
   - A **Ransomware Response Playbook**, and
   - A **2-Page Executive Briefing** with a prioritized remediation backlog.

---

## 2. Inventory of Provided Data Packs (Task 2)

| File | Size | Summary of Contents & Security Signals | Target Weeks |
|---|---|---|---|
| `cybersec_enterprise_incident_logs.txt` | 1,271 bytes (4 log entries) | Enterprise incident timeline spanning Jan–Feb 2025: (1) `2025-01-06`: Critical BEC via AiTM phishing against CFO (`₹1.2Cr` wire attempt, caught by finance analyst); (2) `2025-01-21`: Insider threat `DEV-1193` (on PIP) exfiltrated `14GB` from SharePoint vs `<200MB/week` baseline (customer DBs, source code, HR salary data); (3) `2025-02-02`: Fortinet FortiGate `7.2.3` `CVE-2024-21762` (CVSS `9.8` unauthenticated RCE) mass scanning, patched within 6h; (4) `2025-02-14`: Dormant AD Domain Admin service account `svc_legacy_backup` (inactive 3 yrs) accessed from external IP; `340` stale accounts flagged. | Weeks 1, 3, 4, 6, 8, 9 |
| `cybersec_ad_hardening.txt` | 1,566 bytes (4 sections) | Active Directory defense baseline: Privileged Access (Tier 0/1/2 model, Protected Users group, PAWs, LAPS), Attack Surface Reduction (disable SMBv1/NTLMv1/WDigest/RC4, Credential Guard, Defender ASR, service account least privilege), Monitoring (Advanced Audit Policy, Event IDs `4625`, `4768`, `4776`, `7045`, honeypot accounts `Administrator_old`, `backup_admin`, `test_user`), and Response Playbooks (Pass-the-Hash, Kerberoasting, DCSync). | Weeks 1, 7, 8, 10 |
| `cybersec_zero_trust_blueprint.txt` | 1,779 bytes (5 phases) | 15-month Zero Trust implementation roadmap across Identity (Months 1–3: Azure AD/Okta, FIDO2/TOTP MFA, Conditional Access, PIM JIT), Device (Months 3–6: Intune/Jamf MDM, compliance gate, cert auth), Network (Months 6–9: microsegmentation, ZTNA replacing VPN, DNS filtering), Application (Months 9–12: identity proxy, OAuth2/OIDC + WAF, HashiCorp Vault, SAST), and Data (Months 12–15: classification, DLP, AES-256, CASB). | Weeks 1, 5, 11, 12 |

---

## 3. Top 5 Threats Relevant to the Logistics / Supply Chain Sector

1. **Ransomware & Double Extortion against Operational/ERP Systems (T1486, T1490, T1078)**  
   - *Sector Impact:* Disrupts fleet dispatch, warehouse management (WMS), customs/manifest portals, and EDI pipelines where downtime causes immediate SLA penalties.  
   - *Direct Evidence in Client Context:* 48h post-ransomware enterprise stage; dormant AD Domain Admin account (`svc_legacy_backup`) accessed externally and 340 stale AD accounts present.
2. **Edge/VPN Appliance Exploitation & Supply-Chain Remote Access Abuse (T1190, T1133)**  
   - *Sector Impact:* Logistics firms connect external carriers, customs brokers, and branch warehouses over VPNs and partner portals. Unpatched edge devices provide unauthenticated RCE entry.  
   - *Direct Evidence:* Fortinet FortiGate `7.2.3` exposed to `CVE-2024-21762` (CVSS `9.8`) mass exploitation wave (`2025-02-02`).
3. **Business Email Compromise (BEC) & Adversary-in-the-Middle (AiTM) Phishing (T1566.002, T1539, T1557)**  
   - *Sector Impact:* High-volume vendor invoicing, freight forwarding payments, and urgent customs clearance requests make finance teams prime targets for fraudulent wire transfers.  
   - *Direct Evidence:* CFO account compromised via AiTM phishing (`2025-01-06`) attempting a `₹1.2Cr` wire transfer to a new vendor.
4. **Privilege Escalation & Lateral Movement via Legacy Active Directory Misconfigurations (T1558.003, T1550.002, T1003.006)**  
   - *Sector Impact:* Flat internal networks and legacy service accounts enable rapid domain-wide compromise (Pass-the-Hash, Kerberoasting, DCSync) once a single endpoint or vendor link is breached.  
   - *Direct Evidence:* `svc_legacy_backup` held Domain Admin rights despite 3 years of inactivity; AD Hardening Guide specifically targets SMBv1, NTLMv1, WDigest, RC4, and LSASS exposure.
5. **Malicious Insider Threat & Third-Party Data Exfiltration (T1530, T1567)**  
   - *Sector Impact:* Theft of customer shipping manifests, pricing contracts, API credentials, and employee PII damages client trust and triggers regulatory exposure.  
   - *Direct Evidence:* Employee `DEV-1193` (on PIP) exfiltrated `14GB` from SharePoint over 3 days (`2025-01-21`), including customer DB exports, source code repos, and HR salary data.

---

## 4. Assessment Scope Definition

### In Scope
- **Identity & Access Infrastructure:** Active Directory (Tier 0 DCs, service accounts, `340` stale accounts), Central IdP/MFA configuration (CFO BEC / AiTM gap).
- **Perimeter & Remote Access:** Fortinet FortiGate VPN gateways (`CVE-2024-21762` exposure & ZTNA transition path).
- **Collaboration & Data Repositories:** Microsoft SharePoint / M365 tenant (DLP gaps highlighted by `DEV-1193` `14GB` exfiltration).
- **Security Operations & Telemetry:** Windows Security Event Logs (`4625`, `4768`, `4776`, `7045`), Wazuh SIEM detection rules, and incident timeline reconstruction.
- **Third-Party Vendor / Supply Chain Touchpoints:** Vendor access paths, EDI/API integrations, and vendor risk questionnaire/register baseline.

### Out of Scope
- Physical security assessments of Mumbai office or warehouse facilities (unless tied to badge/endpoint telemetry).
- Live destructive exploitation against production Logistics Company infrastructure (analysis and Wazuh detection validation are conducted in isolated lab environments using sanitized log packs).
- Legal prosecution or HR disciplinary proceedings (covered by client legal hold).

---

## 5. Mapping the 4 Acceptance Criteria Across Weeks 1–12 (Task 3)

| Acceptance Criterion | Planning & Scoping Weeks | Drafting & Technical Execution Weeks | Validation & Final Packaging Weeks | Primary Source Data Packs |
|---|---|---|---|---|
| **1. Full IR Report (min 20 pages, PICERL)** | Weeks 1–2 (Scope & Approach) | Weeks 3–4 (PICERL Draft + Attack Timeline) | Weeks 11–12 (Criteria Audit & Final PDF) | `cybersec_enterprise_incident_logs.txt`, `cybersec_ad_hardening.txt` |
| **2. MITRE ATT&CK Heatmap (JSON)** | Weeks 1, 4 (Technique Mapping) | Weeks 5–6 (Navigator JSON Draft, Refine & Validate) | Weeks 11–12 (Cross-Check & Final Package) | `cybersec_enterprise_incident_logs.txt`, `cybersec_zero_trust_blueprint.txt` |
| **3. Ransomware Response Playbook** | Week 7 (Playbook Plan & Draft) | Week 8 (Wazuh SIEM Rules + Containment Analysis) | Weeks 11–12 (Gaps Closed & Final Playbook) | `cybersec_ad_hardening.txt`, `cybersec_zero_trust_blueprint.txt` |
| **4. 2-Page Executive Briefing** | Week 9 (Briefing Plan & Draft) | Week 10 (Refine, Risk Rank & Remediation Backlog) | Weeks 11–12 (Criteria Matrix & Management Briefing) | All 3 data packs |
