# plan.md — CA Compliance and Reconciliation App

Four specs. Each developer owns one spec; all coding and setup is done by Claude, with the developer directing, reviewing and testing.

---

# Spec 1 — Company Onboarding and Form Decision

**Goal:** onboard a company and decide, from its answers, which forms apply and when each is due.

## 1.1 Flow

1. Create the company and enter its details (1.2).
2. Answer the onboarding questions (1.3).
3. The applicability rules (1.4) produce the company's list of applicable forms.
4. A compliance calendar is built from the form list and due dates (1.5), including forms already due before the onboarding month (backlog).
5. The required document list (1.6) is shown; Tally users only upload what Tally does not hold.
6. Facts that change (employees, turnover, states, foreign clients) are re-checked monthly from incoming data; when a new form becomes applicable, it is added and the CA is alerted.

## 1.2 Company details

| Field | Required? |
| --- | --- |
| Legal name, trade name | Required |
| CIN, date of incorporation | Required |
| PAN; TAN | Required; TAN if deducts TDS |
| Registered office address and state | Required |
| Email and phone | Required |
| Each GSTIN with state, type and filing frequency (monthly / QRMP) | If GST registered |
| PF code, ESIC code, PT and LWF registrations per state | If applicable |
| Udyam number, IEC, DPIIT recognition number | If applicable |
| Directors: name, DIN, PAN, designation, email, mobile | Required |
| Authorised signatory, DSC holders and DSC expiry | Required |
| Statutory auditor details | Required |
| Accounting software (Tally / other / none) and books maintained up to | Required |
| Assigned trainee and manager in the CA firm | Required |

## 1.3 Onboarding questions

Asked in branches; a question appears only when an earlier answer makes it relevant.

**A. Type and age:** entity type (Pvt Ltd / Public / OPC / LLP / Partnership / Proprietorship); date of incorporation; subsidiary or has subsidiaries; small company under the Companies Act; DPIIT start-up; MSME category.

**B. Sector and business:** sector (IT/services, manufacturing, trading, real estate, healthcare, insurance, NBFC, e-commerce, other); goods, services or both; sells on marketplaces; holds stock; job work.

**C. Size:** last year's and expected turnover; paid-up capital, net worth, net profit; employees in total and per state; employees earning ₹21,000 a month or less; contract labour; number of states with offices.

**D. GST:** registered and number of GSTINs; monthly or QRMP; turnover above ₹5 crore; exports and LUT; common costs across GSTINs; reverse-charge services.

**E. Income tax and TDS:** tax regime; above tax-audit limit and cash above 5%; payment types (salary, rent, contractors, professionals, commission, interest, non-residents); collects TCS; transactions with foreign group companies; advance tax; SFT transactions; foreign tax paid.

**F. Company law:** last AGM date; loans or deposits taken; micro/small suppliers unpaid beyond 45 days; CSR thresholds; cost-audit sector; foreign investment in or by the company.

**G. Labour:** PF and ESIC registered; states with PT or LWF; 10 or more employees.

**H. History:** forms already filed this year (with acknowledgement numbers); previous CA and software; open notices or demands; known unpaid tax dues.

## 1.4 Applicability rules

Thresholds are stored as data, not code, so a change in law changes a value, not the program. Every rule is checked by a CA before go-live and has a passing and a failing test.

| If the answer is… | These forms apply |
| --- | --- |
| Company (always) | ITR-6, AOC-4, MGT-7 or MGT-7A, ADT-1, DIR-3 KYC, DPT-3, advance tax (if payable) |
| Small company | MGT-7A instead of MGT-7 |
| Paid-up ≥ ₹10 crore or turnover ≥ ₹50 crore | MGT-8 |
| Paid-up ≥ ₹5 crore or turnover ≥ ₹100 crore | AOC-4 XBRL |
| Has subsidiaries | AOC-4 CFS |
| Meets CSR thresholds | CSR-2 |
| Cost-audit sector | CRA-2, CRA-4 |
| MSE dues beyond 45 days | MSME-1 |
| Foreign investment | FLA return |
| GST registered | GSTR-1, GSTR-3B per GSTIN |
| QRMP | Quarterly GSTR-1 / GSTR-3B, monthly PMT-06 |
| GST turnover above ₹2 crore | GSTR-9 |
| GST turnover above ₹5 crore | E-invoicing, GSTR-9C |
| Exports | LUT (RFD-11) |
| Common costs across GSTINs | GSTR-6 |
| Job work | ITC-04 |
| Deducts TDS | Monthly TDS challan |
| Pays salaries | Form 138 (old 24Q), Form 130 (old 16) |
| Pays residents (rent, contractors, professionals, etc.) | Form 140 (old 26Q), Form 131 (old 16A) |
| Pays non-residents | Form 144 (old 27Q), Form 145/146 (old 15CA/CB) |
| Collects TCS | Form 143 (old 27EQ) |
| Above tax-audit limit | Form 26 (old 3CA/3CB/3CD) |
| Foreign group transactions | Form 48 (old 3CEB) |
| Pays MAT | Form 66 (old 29B) |
| SFT transactions | Form 165 (old 61A) |
| Foreign tax paid | Form 67 |
| 20+ employees | EPF ECR |
| 10+ employees and any earning ≤ ₹21,000 | ESIC contribution |
| Employees in PT / LWF states | PT, LWF per state |
| Any employees | Unified annual labour return |
| 10+ employees | POSH annual report |
| Contract labour | Contract labour returns |

Old and new income-tax form numbers are both supported (FY 2025-26 uses the old forms).

## 1.5 Due dates (standard; often extended)

| Form | Due |
| --- | --- |
| GSTR-1 | 11th of next month (QRMP: 13th after the quarter) |
| GSTR-3B | 20th of next month (QRMP: 22nd/24th after the quarter) |
| TDS/TCS challan | 7th of next month (30 April for March) |
| Form 138 / 140 / 144 | 31 Jul, 31 Oct, 31 Jan, 31 May |
| Form 143 | 15th after the quarter |
| EPF ECR, ESIC | 15th of next month |
| Advance tax | 15 Jun, 15 Sep, 15 Dec, 15 Mar |
| Form 130 | 15 June |
| DPT-3 | 30 June |
| MSME-1 | 30 April, 31 October |
| Form 26 | 30 September |
| ITR-6, Form 48 | 31 October |
| AOC-4 / MGT-7 | 30 / 60 days after the AGM |
| GSTR-9 / 9C | 31 December |
| FLA return | 15 July |

## 1.6 Required documents

| When | Documents |
| --- | --- |
| Once | PAN, CIN certificate, MOA/AOA, TAN, GST certificates, directors' PAN/DIN/Aadhaar, bank account details, shareholding list, last year's audited financials, ITR and tax audit report, opening trial balance (if mid-year), PF/ESIC/PT/LWF registrations, Udyam, LUT |
| Monthly (only if not in Tally) | Bank statements, sales invoices, purchase bills and expense receipts, salary register, tax challans |
| Monthly (always) | GST portal downloads: filed GSTR-1/3B, GSTR-2B |
| Yearly | Form 168 (old 26AS) and AIS, customer TDS certificates, fixed-asset register, stock statement, related-party list, board/AGM minutes |
| Large companies (extra) | ERP exports, per-GSTIN data, e-invoice/e-way bill registers, state payroll, contractor records, transfer pricing documents, subsidiary financials, CSR records |

## 1.7 Done when

- 5 test company profiles (small IT services, startup, manufacturer, multi-state large company, healthcare) produce the correct form list, calendar, backlog and document list.
- A company onboarded in September shows every form due from April to August as backlog.

---

# Spec 2 — Tally Integration and Reconciliation

**Goal:** read the books from Tally, write data back to Tally when needed, and reconcile the books against what was filed.

## 2.1 Tally connection

- TallyPrime's built-in HTTP server (XML/JSON), switched on once in Tally: F1 → Settings → Advanced Configuration → enable HTTP Server (default port 9000).
- Runs on the same computer or office network only; no data goes to the internet.
- Setups: Tally on the CA's network (direct); Tally on the client's machine (small connector installed there, or the client sends a Tally backup/export file); no Tally (documents uploaded via Spec 1).
- Tally must be open with the company loaded during a sync.
- Customised Tally field names are matched to standard fields through an alias list; unknown names go to a person to confirm once.

## 2.2 Pull from Tally

| Data | Used for |
| --- | --- |
| Company, ledgers, groups, parties (GSTIN, PAN), stock items | Master data |
| All vouchers (sales, purchase, payments, receipts, journals, credit/debit notes) | Books, GST and TDS checks |
| Trial balance, P&L, balance sheet by month and year | Source of truth |
| GST reports and return files prepared in Tally | Compare with what was filed |
| TDS deductions and payroll (if in Tally) | TDS, PF, ESI checks |
| Outstanding bills | MSME-1, receivables and payables |

Sync modes: full sync at onboarding, then incremental sync (changed vouchers only) on demand or on a schedule.

## 2.3 Push to Tally

Used when our processing produces entries that Tally must hold, so that Tally's own GST and TDS reports and forms reflect them.

| What is pushed | Example |
| --- | --- |
| Adjustment journals | Correcting a reconciliation difference approved by the CA |
| Tax liability entries | GST or TDS shortfall carried forward (e.g. ₹20 of a ₹100 liability) |
| Missing vouchers | An invoice found in GSTR-2B but missing in the books, once the CA approves it |
| Masters | New ledger or party needed by a pushed entry |

**Safeguards for every push:**

1. Only entries approved by the CA in Spec 3 are pushed.
2. A preview shows exactly what will be created in Tally before sending.
3. Pushed entries carry a tag (voucher type or narration with our reference) so they can be found and reversed.
4. Every push is logged with user, time and Tally's response; failures are retried or shown, never silent.
5. After a push, the affected Tally data is pulled again and re-reconciled to confirm it landed correctly.

## 2.4 Other side of the reconciliation (not in Tally)

| Data | Source |
| --- | --- |
| Returns as filed (GSTR-1, GSTR-3B, TDS returns, ITR) | GST and Income Tax portals (upload) |
| GSTR-2B | GST portal (upload) |
| Form 168 (old 26AS), AIS | Income Tax portal (upload) |
| Form 26 (3CD), Form 66 (29B), Form 67, computation | CA's tax software (upload) |

## 2.5 Reconciliation process

1. **Match pairs:**
    - Tally books vs filed GSTR-1 / GSTR-3B.
    - Tally purchases vs GSTR-2B (invoice by invoice).
    - Tally TDS vs Form 168 and filed TDS returns.
    - Tally trial balance vs financial statements, Form 26 (3CD), Form 66 (29B) and ITR.
2. **Backward check:** each figure in a form is traced to the Tally entries it came from, recalculated, and compared.
3. **Forward check:** when a figure differs, every later form that used it is marked as affected, with the reason (e.g. "GSTR-1 turnover differs, so GSTR-3B and GSTR-9 are affected").
4. **Liability ledger:** for each tax and period: due (from Tally), paid (from challans), outstanding, interest. A shortfall carries forward: ₹100 due, ₹80 paid → ₹20 outstanding → ₹120 expected next month.
5. **Findings:** each difference shows both values, the difference, the source entries or document page, and the forms affected. The app never says "wrong", only "differs by X".
6. **Re-run:** after a correction (new Tally data or a pushed adjustment), reconciliation runs again; fixed findings close, returning ones reopen.

Calculations and comparisons are done by code, so the same data always gives the same result.

## 2.6 Done when

- A test company's books arrive from Tally with no manual upload, and incremental sync picks up a changed voucher.
- Planted differences (turnover, ITC, TDS, carried-forward shortfall) are all found, with zero false findings on clean data.
- An approved adjustment is pushed to Tally, appears there, and the re-run closes the finding.

---

# Spec 3 — CA Review Dashboard and Risk Flags

**Goal:** give the CA one place to review work across all clients, see risks, approve or change forms, and have approved changes applied automatically.

## 3.1 Screens

1. **Client overview:** all clients with risk score, open findings, forms due soon, overdue forms, and assigned trainee; sorted by risk.
2. **Review task queue:** every item waiting for the CA: generated forms, reconciliation findings, Tally push previews, new-form alerts from Spec 1.
3. **Risk flag window:** for one finding: both values, difference, source entries or document page, the chain of affected forms, and suggested correction.
4. **Form view:** the form with each field's source and formula; changed fields highlighted.

## 3.2 Risk flags

| Level | Example |
| --- | --- |
| High | Tax shortfall; form overdue; filed return differs from books |
| Medium | ITC in books not in GSTR-2B; TDS in books not in Form 168 |
| Low | Rounding or timing differences within tolerance |

Risk score per client = count and value of open flags by level, plus overdue forms.

## 3.3 Review actions

| Action | What the app does |
| --- | --- |
| Approve | Applies the change: updates the form and every affected later form (forward chain), and queues the Tally push if one is needed (Spec 2) |
| Edit and approve | CA changes the value; the app recalculates dependent fields and forms, then applies |
| Reject | Keeps the form unchanged; reason required |
| Ask client | Sends the item to the client query list; stays open |
| Accept difference | Closes the flag with a reason (e.g. timing difference) |

Form statuses: Draft → Under review → Approved → Filed (acknowledgement number recorded). Changing an Approved form sends it back to Under review.

## 3.4 Control

- Roles: CA (approve), manager (review), trainee (prepare). Only the CA approves forms and Tally pushes.
- Every action is logged with user, time, old and new values.

## 3.5 Done when

- The CA can clear a test client's review queue end to end.
- Approving a change updates the form and all affected forms, and the Tally push is queued and confirmed.

---

# Spec 4 — Reporting Dashboards

**Goal:** find out which reports CAs and companies actually need, then build them.

## 4.1 Research

- Interview 5–10 CAs and 3–5 company finance heads: which reports they make today, how often, for whom, and in which format.
- Collect sample reports they use (Excel / PDF).
- Rank the reports by how often they are needed and how much time they save.

## 4.2 Starting list (to confirm through research)

| Report | For | Shows |
| --- | --- | --- |
| Compliance status | CA, company | Each form: due date, status, filed date, acknowledgement number |
| Due-date calendar and overdue list | CA | Forms due this week / month; overdue with possible late fees |
| Tax due vs paid | CA, company | GST, TDS, PF, ESI by month: due, paid, outstanding, interest |
| Reconciliation summary | CA | Differences by type and value; open vs closed |
| GST ITC report | CA, company | Books vs GSTR-2B: matched, missing, excess |
| TDS credit report | CA, company | Books vs Form 168: matched and missing |
| Client risk trend | CA | Risk score per client over months |
| Team workload | CA | Clients, tasks and overdue items per trainee |
| Monthly MIS | Company | P&L, balance sheet and key ratios by month from Tally |
| Filing history | CA, company | All filings with acknowledgement numbers, by year |

## 4.3 Build

- Every report has filters (client, period, form type) and exports to Excel and PDF.
- Reports read from Spec 1–3 data only; no separate data entry.

## 4.4 Done when

- The research is written up and the CA team approves the final report list.
- The approved reports run on test data and match hand-calculated figures.

---

# Timeline

Each developer owns one spec and directs Claude, which does all coding, setup and automated testing. The tester joins from week 2. Week numbers count from the start.

| Week | Developer 1 | Developer 2 | Developer 3 |
| --- | --- | --- | --- |
| 1 | Shared setup by Claude (repo, database, data model shared by all specs); Spec 1: company details and questions | Spec 2: Tally connection and pull | Spec 3: screens with sample data |
| 2 | Spec 1: applicability rules, due dates, calendar and backlog | Spec 2: incremental sync; portal-file upload; matching pairs | Spec 3: review queue, risk flags and scoring |
| 3 | Spec 1: document list, monthly re-check, tests on 5 profiles — **Spec 1 done** | Spec 2: backward/forward checks, liability ledger, findings | Spec 3: review actions, form statuses, roles and log |
| 4 | Spec 4: research (interviews, sample reports, final list) | Spec 2: push to Tally with safeguards; re-run — **Spec 2 done** | Spec 3: connect to real Spec 1 and Spec 2 data — **Spec 3 done** |
| 5 | Spec 4: build approved reports and exports — **Spec 4 done** | Integration fixes | Integration fixes |
| 6 | All: full test with the tester on test companies, CA review of rules and results, fixes | ← | ← |

**About 6 weeks for all four specs.** The one item Claude cannot speed up is the CA checking the tax rules and results, so a CA should be available from week 1.
