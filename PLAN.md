# Family continuity plan — v0.1

## Goal
Make the household's finances intelligible to a spouse or authorized representative during ordinary life, incapacity, or bereavement. Prioritize clear instructions, independent access, and a dependable printed backup over analytics.

## Research translated into requirements

| Source | Requirement |
|---|---|
| [FEMA emergency financial preparedness](https://www.ready.gov/financial-preparedness) and [critical-document checklist](https://www.fema.gov/sites/default/files/documents/fema_hm-safeguard-critical-documents-and-valuables_english.pdf) | Inventory household IDs, banking, obligations, insurance, property, vital documents and contacts. Record locations rather than storing copies or identifiers. |
| [CFPB guides for financial caregivers](https://www.consumerfinance.gov/consumer-tools/managing-someone-elses-money/) and [fiduciary duties](https://www.consumerfinance.gov/ask-cfpb/what-is-a-fiduciary-en-1769/) | Distinguish legal roles, ownership, account access and recordkeeping. |
| [CFPB debt after death](https://www.consumerfinance.gov/ask-cfpb/does-a-persons-debt-go-away-when-they-die-en-1463/) | Do not assume a surviving spouse owes every debt; shared debts and state law, including community property, may affect liability. Consult counsel. |
| [SSA death and survivor benefits](https://www.ssa.gov/personal-record/when-someone-dies) | Add employer benefits, survivor benefit inquiries and reporting to the emergency checklist. |
| [IRS final income returns](https://www.irs.gov/individuals/file-the-final-income-tax-returns-of-a-deceased-person) | Include tax preparer, return locations, deadlines and final return follow-up. |
| [Arizona Attorney General life care planning](https://www.azag.gov/issues/elder-affairs/life-care-planning) | Include location/status of healthcare directives and named decision-makers; do not generate legal documents or assume validity. |
| [CISA Secure Our World](https://www.cisa.gov/secure-our-world), [Bitwarden emergency access](https://bitwarden.com/help/emergency-access/), [MDN Web Crypto](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API) | Use separate password manager, strong unique secrets, tested recovery, authenticated encryption and offline backup. No secrets in Git or printable records. |

Sources reviewed December 30, 2026. The guidance is a starting point, not individualized legal or financial advice.

## Phase 1 — foundation
- Local encrypted vault and lock/unlock, backup and restore, idle timeout.
- Family overview: first contact, essential cash, document locations, recovery location and opening message.
- Separate emergency checklists for incapacity and death, with a legal-authority warning.
- 12 sections: contacts, banking, income/employment, bills/subscriptions, debts/property, investments/education savings, insurance, estate/legal, taxes, home/family, digital access, and personal wishes.
- Editable structured records, per-section checklist, review date, overview progress and record search.
- Selected-section print or PDF through browser print, cover and table of contents.

## Phase 2 — data collection, with the family
1. First contacts and emergency access rehearsal.
2. Household cash route, income, bills, insurance and employer benefits.
3. Complete accounts, liabilities, investments, educational savings, ownership and beneficiaries.
4. Confirm signed legal documents and guardianship wishes with an estate attorney.
5. Taxes, household arrangements and personal letter.
6. Ask spouse to independently find the essential items and restore the binder; print a copy and store it securely.

## Phase 3 — usability & security hardening
- Independent code and threat-model review; test mobile browser behavior, backup restore, print pagination and authentication edge cases.
- Decide trusted release/distribution model, ideally downloadable verified offline release; avoid relying on a public always-changing application.
- Improve structured money summary, essential monthly cash flow, due dates, review-age indicators, customizable print cover and optional field-level print exclusion.
- Evaluate safe multi-device strategy only after agreeing upon privacy and access model. No financial API integrations by default.
- Add explicit backup verification and versioning, passphrase change and migration procedures. Establish separate maintenance cadence and an annual emergency rehearsal.

## Definition of preparedness
Checklists reflect user-marked preparation tasks, not a legal assessment. Confirm provider ownership/beneficiary records and actual access; ensure the spouse can use their own device and appropriate authority. At all times, the printed binder must be usable independently of the app.

## Non-goals
No bank logins, passwords, recovery keys, SSNs, full card or account numbers, original documents, live transactions, estate advice, or automatically uploaded financial data.
