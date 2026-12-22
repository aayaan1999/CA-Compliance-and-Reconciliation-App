# CA Compliance and Reconciliation App

An app for Chartered Accountant (CA) firms in India. It turns a company's uploaded documents into books of account. From those books it generates every statutory form the company has to file (GST, TDS/TCS, MCA, payroll and labour), and it reconciles each form backward to the books and forward to every form that depends on it.

> **Status:** planning. The agreed requirement is in [`docs/plan.md`](docs/plan.md) (version 4, December 2026). No production code yet.

---

## Why

A CA firm files about 90–100 forms a year for a small company and several hundred for a large one. These forms depend on each other: books → GSTR-1 → GSTR-3B → GSTR-9, and books → TDS challan → Form 140 → ITR-6. When a receipt turns out to be wrong, nobody can easily see which filed forms are now wrong too. This app keeps a record of where every figure came from, so one click shows the whole chain.

## How it works

1. **Collect documents.** The company or its CA uploads the mandatory documents: one-time, monthly, yearly, and extras for large companies and particular sectors.
2. **Onboard.** Company details are entered and the onboarding questions answered. Later questions appear only when an earlier answer makes them relevant.
3. **Decide applicable forms.** The answers run through applicability rules and produce the company's form list and compliance calendar.
4. **Build the books.** Receipts, invoices, bank statements and payroll become vouchers and a ledger. The balance sheet and P&L are generated monthly (provisional) and yearly (final). Tally/ERP exports can be imported instead.
5. **Generate backlog forms.** Every form that should already have been filed before onboarding is generated from the books. Forms already filed elsewhere are uploaded instead.
6. **Generate upcoming forms.** Each month, forms with approaching deadlines are generated.
7. **CA review.** Each form moves from **Draft** to **Acknowledged by CA** to **Filed** (acknowledgement number recorded).
8. **Reconcile.** Every form has a **Reconcile** button.

## Key features

- **Rule-driven applicability.** Thresholds (turnover, headcount, wage ceilings) are stored as data, not code, so a change in law is a data update.
- **Full provenance.** Every figure in every form records its source documents, ledger entries, earlier form fields and formula.
- **Backward reconciliation.** Each field is recalculated from the current books and any difference is flagged.
- **Forward reconciliation.** A wrong value is traced to every later form that used it, with corrected values for the whole chain.
- **Liability ledger.** Due, paid, outstanding and interest for each tax and period, with shortfalls carried forward (e.g. ₹100 due, ₹80 paid, ₹120 expected next month).
- **Correction routes.** For forms already filed, the app suggests the route (next return, amendment, revised or correction statement) and the CA decides.
- **New form numbers.** Follows the Income-tax Rules 2026 (Form 138, 140, 143, 130 and so on). FY 2025-26 work still uses the old forms.

## Forms covered

| Area | Forms |
| --- | --- |
| GST | GSTR-1 / IFF / 1A, GSTR-3B, PMT-06, GSTR-2B / IMS, GSTR-6, GSTR-9, GSTR-9C, ITC-04, e-invoice, e-way bill, LUT |
| Income tax | TDS/TCS challans, Form 138, 140, 143, 144, 130, 131, 133, 145/146, advance tax, Form 26 (tax audit), ITR-6, Form 48, Form 165, Form 66 |
| MCA | AOC-4 (XBRL / CFS), MGT-7 / 7A, MGT-8, ADT-1, DPT-3, MSME-1, DIR-3 KYC Web, CSR-2, CRA-2/4, INC-20A, PAS-6, BEN-2 |
| Labour | EPF ECR, ESIC, PT, LWF, Form XXIII, OSH Form XVII, Form IX, POSH report |
| FEMA | FLA return |

See `docs/plan.md` sections 4 and 5 for applicability rules, due dates and source data.

## Use of AI

The LLM is used only to:

- extract data from receipts, invoices and PDFs and suggest a ledger (with a confidence score; low-confidence items go to a person)
- draft a field mapping for a new form once (the CA approves it, then code fills the form)
- explain findings in plain language

**The LLM never calculates tax or decides a mismatch.** All calculations and reconciliation are done by code, so the same input always gives the same result.

| Model | Licence | Use |
| --- | --- | --- |
| Gemma 4 31B (first choice) | Apache 2.0 | Production extraction and mapping |
| Gemma 4 26B MoE | Apache 2.0 | Faster option on smaller GPUs |
| Gemma 4 E4B / E2B | Apache 2.0 | Local prototyping |
| gpt-oss-20b / 120b | Apache 2.0 | Comparison |

Models run on our own machine with no outbound internet access.

## Hosting

| Option | Setup | Cost |
| --- | --- | --- |
| Local | Workstation with RTX 5090 32 GB | About ₹7.5 lakh one time |
| Google Cloud (Mumbai) | g2-standard-8, 1 × L4 24 GB, pay-as-you-go | About ₹78/hour; about ₹1,100/week at 2 hours a day |

Development and pilot run on Google Cloud. Production offers both, for firms that won't send data to the cloud.

## Roadmap

| Phase | Weeks | Scope |
| --- | --- | --- |
| 0. Setup | 1–2 | Stack, repo, database, cloud LLM, security |
| 1. Onboarding | 3–6 | Company details, documents, questions, applicability rules, calendar |
| 2. Books | 7–14 | Document extraction, vouchers, ledger, balance sheet and P&L, Tally/ERP import |
| 3. Forms, first set | 15–20 | GSTR-1, GSTR-3B, TDS challan, Form 138/140, EPF, ESIC, backlog generation |
| 4. Reconciliation | 21–26 | Provenance, dependency chain, Reconcile button, liability ledger |
| 5. Forms, annual set | 27–32 | GSTR-9, Form 26, ITR-6, AOC-4, MGT-7A, DPT-3, MSME-1, Form 130/131 |
| 6. Pilot | 33–38 | 2–3 CA firms on real companies |

About 9 months to a working pilot, with 2 developers and a part-time CA.

## Repository layout (planned)

```
docs/
  plan.md        Agreed requirement (documents, rules, forms, reconciliation, timetable)
README.md
```

## Disclaimer

Form rules, thresholds and due dates change often and are frequently extended. Every rule must be checked against the official notification before use. The app prepares forms for a CA to review; it does not replace professional judgement.

## License

To be decided.
