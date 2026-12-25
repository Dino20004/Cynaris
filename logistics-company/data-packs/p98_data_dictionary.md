# Data dictionary: Logistics Company

All data is synthetic (seeded generator), created for training. Names, companies and figures are fictional.

## Files
- `p98_vendors.csv`
- `p98_questionnaire_answers.csv`
- `p98_incident_timeline.csv`
- `p98_scope_and_rules.md`

## vendors (12 rows)
| Column | Type | Example | Links to |
|---|---|---|---|
| vendor_id | text | VD0001 |  |
| vendor | text | Vendor 1 (fictional) |  |
| service | text | courier API |  |
| data_access | text | financial |  |
| integration | text | web portal |  |
| criticality | text | medium |  |

## questionnaire_answers (120 rows)
| Column | Type | Example | Links to |
|---|---|---|---|
| vendor_id | text | VD0001 | vendors.vendor_id |
| question | text | MFA enforced for staff? |  |
| answer | text | yes |  |
| evidence_provided | text | yes |  |

## incident_timeline (14 rows)
| Column | Type | Example | Links to |
|---|---|---|---|
| step | integer | 1 |  |
| timestamp | text | 2026-11-18 01:00 |  |
| host | text | vpn-gw |  |
| observed | text | vendor account login from new country |  |
| source | text | firewall |  |
