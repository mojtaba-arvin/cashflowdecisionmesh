# Product scope

## Product boundary

CashFlowDecisionMesh is intended to support short-horizon cash-flow decisions for small businesses by consolidating authorized bank, invoice, receivable, payable, check, and payment context into liquidity visibility and explainable financial scenarios.

The product focus is cash-flow decision support. It is not a replacement for accounting systems, a money-movement service, a custodian, or a provider of regulated personalized financial advice.

## Context categories in the product concept

| Context category | Intended purpose | Documentation status |
|---|---|---|
| Bank information | Provide relevant cash-position and transaction context. | Part of the stated product concept; institutions, permissions, and coverage remain open. |
| Invoices | Include invoice records relevant to expected inflows and obligations. | Part of the stated product concept; ingestion and status interpretation remain open. |
| Receivables | Consider expected incoming cash and payment timing. | Part of the stated product concept; uncertainty and overdue treatment remain open. |
| Payables | Consider obligations and expected outflows. | Part of the stated product concept; due-date and status definitions remain open. |
| Checks | Include check-related context relevant to short-term cash decisions. | Part of the stated product concept; processing and timing rules remain open. |
| Payments | Use payment context to understand cash movements and outstanding obligations. | Part of the stated product concept; sources and reconciliation rules remain open. |

## Intended capability areas

The concept points toward:
- short-horizon cash-position visibility;
- understanding the timing of expected inflows and outflows;
- considering receivables and payables in a shared cash context;
- comparing financial scenarios under explicit assumptions; and
- explaining which source records and uncertainties contribute to a scenario.

These are intended capability areas, not claims that the repository already contains bank integrations, financial reconciliation, forecasting software, or recommendations.

## Product-level expectations

Future outputs should be:
- grounded in financial information that the business is authorized to provide;
- clear about dates, amounts, status, assumptions, and uncertainty;
- explicit when records are missing, stale, disputed, or contradictory;
- traceable to the relevant financial records and processing context;
- understandable to the business owner or authorized finance user; and
- presented as decision support rather than an instruction to make a financial transaction.

These are product expectations to validate, not measured properties or existing implementation guarantees.

## Human decision boundary

Business owners and authorized finance personnel retain control over:
- approving invoices and payables;
- deciding when and how to make payments;
- choosing whether to pursue financing or other funding options;
- changing accounting records;
- approving financial commitments; and
- making other consequential business-finance decisions.

CashFlowDecisionMesh is not documented as a payment executor, custodian, or autonomous finance decision-maker.

## Non-goals and boundaries

- **Not an accounting replacement.** The product concept does not replace bookkeeping, accounting records, or financial statements.
- **Not a bank or custodian.** It does not hold business funds or operate bank accounts.
- **Not a payment processor.** No payment initiation or movement of money is established.
- **Not regulated financial advice.** No legal or regulatory classification or advice authority is claimed.
- **Not a guaranteed forecast.** Scenario outputs depend on source information and assumptions and are not guaranteed outcomes.
- **Not a proven deployed product.** This documentation does not establish implementation, customer adoption, production operation, or measured financial benefits.

## Scope still to be resolved

Initial business types and users; supported jurisdictions, banks, and currencies; authorized financial-data sources; the cash-position definition and forecast period; invoice and payment status rules; uncertainty and reconciliation handling; scenario assumptions and explanation requirements; data permissions and privacy; and measurable evaluation criteria remain open.

## Relationship to implementation

This document describes only the product-level scope currently supported by the concept. It intentionally does not prescribe financial-data connectors, bank APIs, accounting integrations, databases, data schemas, forecasting formulas, scenario algorithms, payment rails, programming languages, or deployment topology.
