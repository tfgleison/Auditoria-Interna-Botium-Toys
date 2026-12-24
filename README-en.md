# Internal Audit - Botium Toys

[Versão em português](README.md)

Imagine an online store where every employee can access customer card data, and that data moves and is stored without encryption. That was the scenario I found in this audit.

**What I did:** I analyzed the evidence from a fictional company, assessed 14 security controls and 12 compliance practices, identified the most serious risks, and organized an action plan by priority.

**What I found:** only **7 of 14 controls** were implemented, just **4 of 12 compliance practices** were met, and the overall risk score was **8/10**. The most critical problems were unrestricted access to sensitive data and unencrypted card data.

**Why it matters:** a weakness like this can expose customers, lead to fines, and disrupt operations. For anyone reviewing my work, this project shows that I can turn technical evidence into clear decisions: what to fix first, why, and by when.

> Course activity from Course 2 of the Google Cybersecurity Certificate (*Play It Safe: Manage Security Risks*), turned into a portfolio project. Fictional course scenario, not an audit of a real company.

## Why I turned this activity into a project

The audit began as an activity in Course 2 of the Google Cybersecurity Certificate. I turned the material into a portfolio project because I wanted to show the complete process, not just the result: scope, evidence, controls, compliance, risk-based prioritization, an action plan, and adaptation of the findings to Brazil's LGPD.

## What I learned

An audit is not just a list of problems. The same weakness can fail a company under several frameworks at once, as unrestricted access to card data does under PCI DSS, GDPR, and SOC. I also learned to separate absence of evidence from evidence of absence and to prioritize the root cause before the symptoms.

## Context

Botium Toys is a small US company that develops and sells toys from a single physical location (office, storefront, and warehouse). As online sales grew, the IT team faced greater operational pressure.

The IT manager requested an internal audit to support business growth, reducing risk and protecting customer data, online payments, and operations in the European Union (EU).

## Where the results came from

The results came from the Botium Toys scope, goals, and risk assessment report, provided by Coursera for the activity. The audit applied that report to the controls checklist (14) and the compliance checklist (12 practices from PCI DSS, GDPR, and SOC 1/2), using the NIST CSF framework.

Each Yes/No answer is based only on evidence present in the report. Where something is not stated, nothing was assumed. The audit is document-based; technical testing and on-site verification were out of scope.

## Results

| Indicator | Result |
|---|---|
| Controls implemented | **7 of 14** (2 deficient) |
| Compliance practices met | **4 of 12** |
| Risk score | **8/10 (high)** |

## Key findings

1. **Unrestricted access to sensitive data (critical):** all employees can access card data and PII/SPII.
2. **Card data without encryption (critical):** accepted, processed, transmitted, and stored without encryption.
3. **No backups and no recovery plan (high):** no backups of critical data and no plan.
4. Assets not inventoried or classified (high).
5. Weak password policy and no centralized password management (medium).
6. No IDS (medium).
7. Legacy systems without a formal routine (medium).

Findings 8 to 12, in the full report, are evidence gaps, not confirmed deficiencies.

## LGPD

If Botium Toys served data subjects in Brazil, the same findings would apply under the LGPD: Article 46 requires technical and administrative security measures to protect personal data, and Article 48 requires incident notification to the ANPD and to data subjects within 3 business days. In practice, encryption, access control, and asset inventory would remain critical, and the company would need a response plan with defined deadlines and owners.

## Skills developed

This project was my first end-to-end internal audit, from scope to action plan. What I developed:

- Security control assessment: classified 14 controls by category (administrative, technical, physical) and type (preventive, detective, corrective, deterrent), evaluating each against the evidence in the scope report: 7 implemented, 2 of them deficient.
- Compliance analysis (GRC): assessed the company against 12 PCI DSS, GDPR and SOC 1/2 practices (4 met), seeing in practice how each framework fails the same weakness from a different angle: unrestricted access to card data fails PCI DSS, GDPR and SOC at the same time.
- Evidence-based work, not assumptions: every Yes/No in the checklist points to a passage in the report. Where the report said nothing, I recorded an evidence gap (findings 8-12), not a confirmed deficiency. That distinction is what makes a finding defensible.
- **Risk-based prioritisation:** ranked findings by severity (critical/high/medium) and built an action plan with timeframes (0-30, 30-90, 90-180 days) instead of handing over a flat list of problems. The root cause: sensitive data with no encryption and no access control, drove what comes first.
- Cross-framework mapping: tied each gap to NIST CSF (Identify/Protect/Detect/Recover), ISO/IEC 27001:2022, CIS Controls v8 and the applicable regulation, so no recommendation stands alone.
- Adapting to the Brazilian context: translated the GDPR findings to the LGPD (art. 46, security measures; art. 48, incident notification to the ANPD within 3 business days), the regulation I will actually work under in Brazil.
- Communicating findings: writing the report so management understands the risk and what to do first, including recognising the strengths worth keeping (physical security, firewall, monitored antivirus), not only the problems.

The lesson that stays: tying every answer to evidence, prioritising by risk, and communicating in a way that makes the decision happen.

## What's in this repository

- `relatorio-auditoria-botium-toys.md`: full report, in Portuguese, with tables, detailed findings, NIST/ISO/CIS mapping, and action plan.
- `checklist-controles-conformidade.md`: completed controls and compliance tables, in Portuguese.
