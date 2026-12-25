# Week 1: Scope & Vendor Inventory (`p98`) — Logistics Company

- **Client:** Logistics Company (Mumbai · 150 employees · Enterprise — 48h post-ransomware attack)
- **Source Data:** `p98_vendors.csv`, `p98_scope_and_rules.md`, `p98_data_dictionary.md`

---

## 1. Scope & Rules of Engagement (`p98_scope_and_rules.md`)
- Assess all **12 integrated third-party vendors (`VD0001`–`VD0012`)** and produce a vendor risk register highlighting the **top 5 supply chain risks**.
- Reconstruct and analyze `p98_incident_timeline.csv` (simulated ransomware incident entering through a vendor VPN).
- All testing and analysis are strictly confined to the isolated lab environment and provided synthetic files.

---

## 2. Complete Vendor Inventory & Criticality Tiering (`p98_vendors.csv`)

| Vendor ID | Vendor | Service | Data Access | Integration | Portal Criticality | Assigned Risk Tier |
|---|---|---|---|---|---|---|
| `VD0001` | Vendor 1 (fictional) | courier API | financial | web portal | **medium** | Tier 1 (Critical/High) |
| `VD0002` | Vendor 2 (fictional) | cloud hosting | shipment data | VPN tunnel | **medium** | Tier 1 (Critical/High) |
| `VD0003` | Vendor 3 (fictional) | cloud hosting | shipment data | API | **medium** | Tier 2 (Medium) |
| `VD0004` | Vendor 4 (fictional) | payroll | customer PII | SFTP | **high** | Tier 1 (Critical/High) |
| `VD0005` | Vendor 5 (fictional) | cloud hosting | customer PII | SFTP | **medium** | Tier 1 (Critical/High) |
| `VD0006` | Vendor 6 (fictional) | EDI gateway | financial | VPN tunnel | **medium** | Tier 1 (Critical/High) |
| `VD0007` | Vendor 7 (fictional) | GPS tracking | customer PII | API | **medium** | Tier 1 (Critical/High) |
| `VD0008` | Vendor 8 (fictional) | cloud hosting | shipment data | API | **medium** | Tier 2 (Medium) |
| `VD0009` | Vendor 9 (fictional) | courier API | shipment data | web portal | **high** | Tier 1 (Critical/High) |
| `VD0010` | Vendor 10 (fictional) | payroll | none | API | **low** | Tier 3 (Low) |
| `VD0011` | Vendor 11 (fictional) | support software | shipment data | VPN tunnel | **low** | Tier 1 (Critical/High) |
| `VD0012` | Vendor 12 (fictional) | GPS tracking | shipment data | web portal | **medium** | Tier 2 (Medium) |

### Tiering Summary
- **High Criticality (`2` vendors):** `VD0004` (payroll / customer PII / SFTP), `VD0009` (courier API / shipment data / web portal).
- **Medium Criticality (`8` vendors):** `VD0001`, `VD0002`, `VD0003`, `VD0005`, `VD0006`, `VD0007`, `VD0008`, `VD0012`.
- **Low Criticality (`2` vendors):** `VD0010` (`none` data access), `VD0011` (`support software`, `VPN tunnel`, `shipment data`).
- **Key Observation:** Even `medium`/`low` vendors (`VD0002`, `VD0006`, `VD0011`) hold **VPN tunnel** access or **financial / customer PII** access (`VD0001`, `VD0005`, `VD0006`, `VD0007`), warranting elevated trust scrutiny in Week 2.
