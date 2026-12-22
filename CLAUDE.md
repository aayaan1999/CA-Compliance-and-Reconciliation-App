# CA Compliance and Reconciliation App

Helps Indian CA firms decide which compliance forms a company must file, prepare them from
Tally data, reconcile the books against what was filed, and review the results.

The full plan is in `docs/plan.md`. Before starting a task, read "Shared foundation" and the
section for the spec you are working on. If the code and the plan disagree, say so; don't
silently pick one.

## Status

The repo is new. Update this file when a command, folder or decision below becomes real or changes.

## Specs and build order

One developer works on this, directing Claude. Ignore the owner names and the parallel
timeline in the plan. Build in this order:

1. Shared foundation: repo, Go server, PostgreSQL, login, data model, React shell
2. First slice, end to end: one test company, Tally pull, GSTR-1 against the filed return,
   findings shown on a basic review screen
3. Spec 1: company onboarding and form decision
4. Spec 2: remaining form preparation, reconciliation and Tally push
5. Spec 3: full CA review dashboard and risk flags
6. Spec 4: reporting dashboards

Work on one step at a time. Don't start a later step, or build ahead for it, unless asked.

## Rules that must never be broken

1. **Money is whole paise in `int64`.** Never use floating point, in Go, SQL or TypeScript.
2. **Code calculates, the LLM does not.** The LLM never calculates amounts, compares values or
   decides findings. It only suggests label matches and field mappings, or reads text.
3. **Mask before calling the LLM.** Remove PAN, GSTIN, names and amounts. All LLM calls go
   through one shared client that does the masking; never call the model directly.
4. **In offline mode, client data stays on the office network.** The masked LLM snippet is the
   only exception. Do not add telemetry, crash reporting or CDN assets.
5. **No client data in logs, test fixtures or commits.** Use invented companies.
6. **Tax thresholds, rates and due dates are data, not code.** Store them in PostgreSQL with
   effective dates. Never fill in one from memory: if it is not in the plan, ask.
7. **Only the CA role approves forms and Tally pushes.** Enforce this on the server, not just in the UI.
8. **Tally pushes need** CA approval, a preview, a reference tag, a log entry, and a re-pull to confirm.
9. **The audit log is append-only.** Record user, time, old value and new value.
10. **Findings say "differs by X", never "wrong".** Show both values and their sources.
11. **Leave unknown form fields blank and highlighted.** Never guess a value.

## Stack

- Backend: Go, chi, PostgreSQL 17, pgx, sqlc, goose, River, slog
- Frontend: React, TypeScript, Vite, shadcn/ui, TanStack Query and Table, React Hook Form, Zod
- Windows: Tauri 2, kardianos/service
- LLM: Gemma 4 on vLLM through its OpenAI-compatible API

Ask before adding a dependency that is not in `docs/plan.md`.

One codebase serves both modes: the offline Windows app and the cloud web app. Keep differences
behind configuration or interfaces. Everything must build for Windows and Linux.

## Proposed layout

```
cmd/server/           Go server (Windows service or Linux container)
cmd/tally-connector/  Small Windows service for web mode
internal/platform/    Shared: database, auth, audit log, LLM client, money
internal/onboarding/  Spec 1
internal/tally/       Spec 2: pull and push
internal/forms/       Spec 2: form preparation
internal/recon/       Spec 2: reconciliation and liability ledger
internal/review/      Spec 3
internal/reports/     Spec 4
db/migrations/        goose migrations
db/queries/           sqlc queries
web/                  React app
desktop/              Tauri shell
docs/plan.md          The full plan
```

## Commands

Add the real commands for run, build, test, lint, migrate and sqlc once the setup exists.

## Working practice

- For anything larger than a small fix, propose a plan and wait for approval before coding.
- Use a short-lived branch per task, such as `spec2/tally-pull`. Merge to `main` only when tests
  pass and the developer has approved.
- Every tax rule needs a passing and a failing test. Every match pair and form needs tests,
  including clean data that must produce zero findings.
- Run the tests before saying a task is done, and report any failures.
- Never edit a migration that has been merged; add a new one.
- Support both old and new income-tax form numbers (for example 26Q and Form 140).
- Mark tax rules and form mappings as "needs CA check" until a CA has confirmed them.
