# Botium Toys: Internal Security Audit

An internal IT security audit for a fictional small business, **Botium Toys**, completed as part of the Google Cybersecurity Certificate (Course 2: *Play It Safe: Manage Security Risks*).

I reviewed the company's scope, goals, and risk assessment report, then completed a controls and compliance checklist to find security gaps and recommend fixes.

---

## Scenario

Botium Toys is a small U.S. toy business with one physical location (office, storefront, and warehouse) and a fast-growing online presence serving customers in the U.S. and abroad. The IT manager wants to improve security, protect critical assets, and make sure the company complies with regulations for online payments and doing business in the European Union.

## Scope and goals

- **Scope:** The entire security program: all assets, internal processes, and procedures related to controls and compliance.
- **Goals:** Assess existing assets and complete the controls and compliance checklist to decide which controls and compliance best practices need to be implemented.
- **Framework:** NIST Cybersecurity Framework (CSF)

## Risk summary

| Item | Rating |
|---|---|
| Overall risk score | **8 / 10 (high)** |
| Impact of asset loss | Medium (IT doesn't know which assets are at risk) |
| Risk of fines / asset exposure | High |

## Findings

### Controls assessment

| Control | In place? |
|---|---|
| Least privilege | No |
| Disaster recovery plans | No |
| Password policies | No (nominal, below current standards) |
| Separation of duties | No |
| Firewall | Yes |
| Intrusion detection system (IDS) | No |
| Backups | No |
| Antivirus software | Yes |
| Legacy system monitoring and maintenance | No (no regular schedule, unclear procedures) |
| Encryption | No |
| Password management system | No |
| Locks (office, storefront, warehouse) | Yes |
| CCTV surveillance | Yes |
| Fire detection / prevention | Yes |

### Compliance assessment

| Standard | Best practice | Met? |
|---|---|---|
| PCI DSS | Only authorized users access card data | No |
| PCI DSS | Card data handled in a secure environment | No |
| PCI DSS | Encryption for card transactions and data | No |
| PCI DSS | Secure password management | No |
| GDPR | E.U. customer data kept private and secured | No |
| GDPR | 72-hour breach notification plan | Yes |
| GDPR | Data classified and inventoried | No |
| GDPR | Privacy policies enforced and documented | Yes |
| SOC 1 / SOC 2 | User access policies established | No |
| SOC 1 / SOC 2 | PII/SPII confidential | No |
| SOC 1 / SOC 2 | Data integrity | Yes |
| SOC 1 / SOC 2 | Data available only to authorized users | No |

## Key risks

- All employees can access internal data, including customer credit card data and PII/SPII, because least privilege and separation of duties are not enforced.
- Credit card data is stored and processed locally **without encryption**, a major PCI DSS and GDPR exposure.
- There are **no backups and no disaster recovery plan**, so losing critical data would be unrecoverable.
- There is **no IDS**, so intrusions may go undetected.
- Password requirements are weak and not centrally enforced.

## Recommendations

**Priority 1 (high risk, address first)**
1. **Encrypt cardholder data** at rest and in transit.
2. **Implement least privilege and separation of duties**, restricting access to card data and PII/SPII to those who need it.
3. **Create backups and a disaster recovery plan** for critical data and systems.
4. **Classify and inventory all assets and data**, supporting the NIST CSF *Identify* function and GDPR requirements.

**Priority 2**

5. **Strengthen the password policy** (8+ characters, mixed case, a number, a special character) and deploy a **centralized password manager**.
6. **Install an intrusion detection system (IDS)**.
7. **Put legacy system monitoring on a regular schedule** with documented intervention steps.

**Keep maintaining** the existing firewall, antivirus, physical security controls, data integrity controls, and E.U. breach notification plan.

## Skills demonstrated

- Security audit and risk assessment
- Controls and compliance review (PCI DSS, GDPR, SOC 1/2)
- NIST CSF fundamentals
- Risk prioritization and clear written recommendations

## Files

- `Botium-Toys-Controls-and-Compliance-Checklist.pdf`: the completed checklist

## About

Completed by **Hardi Shah** as part of the Google Cybersecurity Certificate. Botium Toys is a fictional company used for training purposes.
