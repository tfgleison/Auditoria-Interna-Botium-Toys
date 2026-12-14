# Internal Audit - Botium Toys

[Versão em português](README.md)

A documented internal audit case study on information security and compliance (GRC).

> Course activity from Course 2 of the Google Cybersecurity Certificate (*Play It Safe: Manage Security Risks*), turned into a portfolio project — Gleison Trevisol Furini, Systems Analysis and Development (ADS) student at Unip, Ribeirão Preto, Brazil.
> **Fictional course scenario, not an audit of a real company. Activity already submitted on Coursera.**

## Context

Botium Toys is a small US company that develops and sells toys from a single physical location (office, storefront, and warehouse). As online sales grew, the IT team faced greater operational pressure.

The IT manager requested an internal audit to support business growth, reducing risk and protecting customer data, online payments, and operations in the European Union (EU).

## Where the results came from

The results came from the Botium Toys **scope, goals, and risk assessment report**, provided by Coursera for the activity. The audit applied that report to the controls checklist (14) and the compliance checklist (12 practices from PCI DSS, GDPR, and SOC 1/2), using the NIST CSF framework.

Each Yes/No answer is based only on evidence present in that report. Where the report did not state something, nothing was assumed. The audit is document-based — technical testing and on-site verification were out of scope.

Findings 8 to 12, in the full report, are evidence gaps — not confirmed deficiencies in the Botium Toys report.

## Results

| Indicator | Result |
|---|---|
| Controls implemented | **7 of 14** (2 deficient) |
| Compliance practices met | **4 of 12** |
| Risk score | **8/10 (high)** |

## Key findings

1. **Unrestricted access to sensitive data (critical)** — all employees can access card data and PII/SPII.
2. **Card data without encryption (critical)** — accepted, processed, transmitted, and stored without encryption.
3. **No backups and no recovery plan (high)** — no backups of critical data and no plan.
4. **Assets not inventoried or classified (high)**.
5. **Weak password policy and no centralized password management (medium)**.
6. **No IDS (medium)**.
7. **Legacy systems without a formal routine (medium)**.

Findings 8 to 12, in the full report, are evidence gaps — not confirmed deficiencies.

## LGPD

If Botium Toys served data subjects in Brazil, the same findings would apply under the LGPD, Brazil's data protection law (the equivalent of the GDPR in Brazil): Article 46 requires technical and administrative security measures to protect personal data, and Article 48 requires incident notification to the ANPD and to data subjects within 3 business days. In practice, encryption, access control, and asset inventory would remain critical, and the company would need a response plan with defined deadlines and owners.

## Skills developed

This project was my first end-to-end internal audit, from scope to action plan. What I developed by doing it:

- **Security control assessment** — classified 14 controls by category (administrative, technical, physical) and type (preventive, detective, corrective, deterrent), evaluating each against the evidence in the scope report: 7 implemented, 2 of them deficient.
- **Compliance analysis (GRC)** — assessed the company against 12 PCI DSS, GDPR and SOC 1/2 practices (4 met), seeing in practice how each framework fails the same weakness from a different angle: unrestricted access to card data fails PCI DSS, GDPR and SOC at the same time.
- **Evidence-based work, not assumptions** — every Yes/No in the checklist points to a passage in the report. Where the report said nothing, I recorded an evidence gap (findings 8–12), not a confirmed deficiency. That distinction is what makes a finding defensible.
- **Risk-based prioritisation** — ranked findings by severity (critical/high/medium) and built an action plan with timeframes (0–30, 30–90, 90–180 days) instead of handing over a flat list of problems. The root cause — sensitive data with no encryption and no access control — drove what comes first.
- **Cross-framework mapping** — tied each gap to NIST CSF (Identify/Protect/Detect/Recover), ISO/IEC 27001:2022, CIS Controls v8 and the applicable regulation, so no recommendation stands alone.
- **Adapting to the Brazilian context** — translated the GDPR findings to Brazil's LGPD (art. 46, security measures; art. 48, incident notification to the ANPD within 3 business days), the regulation I will actually work under in Brazil.
- **Communicating findings** — writing the report so management understands the risk and what to do first, including recognising the strengths worth keeping (physical security, firewall, monitored antivirus), not only the problems.

The lesson that stays: an audit is not ticking Yes/No on a checklist. It is tying every answer to evidence, prioritising by risk, and communicating in a way that makes the decision happen.

## What's in this repository

- `relatorio-auditoria-botium-toys.md` — full report, in Portuguese, with tables, detailed findings, NIST/ISO/CIS mapping, and action plan.
- `checklist-controles-conformidade.md` — completed controls and compliance tables, in Portuguese.
- This README is only the summary. The work is in the report and the checklist.
