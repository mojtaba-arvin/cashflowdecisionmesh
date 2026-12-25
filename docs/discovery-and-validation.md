# Discovery and validation

## Purpose

This document records questions and proposed validation expectations that remain open for the CashFlowDecisionMesh product concept. It is not an approved execution plan, financial methodology, architecture, regulatory assessment, or release gate.

## Users and short-horizon decisions

- Who is the primary buyer and day-to-day user?
- Which small-business types and operating contexts should be considered first?
- Which cash decisions occur within the initial short-horizon period?
- What does a useful approximately 30-day cash view mean to intended users?
- Which current manual work should the product reduce, and how would that improvement be measured?

## Financial data and permissions

- Which banks, financial institutions, and jurisdictions are in scope?
- What permissions are needed for bank and financial-record access?
- Which invoice, receivable, payable, check, and payment sources are relevant?
- Who owns each record and what rights exist to access and use it?
- How should revoked permissions, deleted records, and unavailable sources be handled?
- What security, access, retention, and deletion expectations apply to sensitive financial information?

## Data quality and interpretation

- How should transactions and financial records be categorized and reconciled?
- How should duplicate, missing, stale, disputed, or contradictory records be represented?
- How should expected and actual payment dates be distinguished?
- Which assumptions are necessary when payment timing is unknown?
- How should users see the origin and status of each amount or date?

## Cash position and scenario analysis

- How should cash position be defined for the initial product use cases?
- Which inflows and outflows belong in the short-horizon view?
- How should receivables, payables, checks, and payment timing affect scenario comparisons?
- Which scenario assumptions should users be able to inspect or change?
- How should uncertainty and sensitivity to assumptions be communicated?
- Which evaluation cases reflect real small-business cash decisions?

## Product and regulated-service boundaries

- Is the intended initial product strictly informational decision support?
- Which jurisdictions and user types are in scope?
- What future functionality, if any, could constitute regulated financial advice?
- How will the product avoid implying guaranteed cash outcomes or personalized investment recommendations?
- Which legal, privacy, and financial-services reviews are needed before expanding scope?

## Proposed validation expectations

The product research suggested the following categories as possible checks. They are retained as proposed validation expectations, not approved requirements or evidence of existing implementation.

1. Only financial records authorized for the intended business purpose should enter the workflow.
2. Cash views and scenarios should be traceable to the relevant records, dates, statuses, and assumptions.
3. Missing, malformed, unauthorized, stale, disputed, or contradictory information should be surfaced rather than silently reconciled into false certainty.
4. Scenario comparisons should make material assumptions and uncertainty visible to the business owner.
5. The product should not initiate payments, approve financial commitments, change accounting records, or take custody of funds.
6. Customer and tenant boundaries, data permissions, retention, deletion, and access expectations should be testable.

## Evidence required before claims are made

Do not claim cash-forecast accuracy, financial savings, improved liquidity, reduced borrowing, payment-risk detection, regulated status, privacy compliance, or production readiness without evidence appropriate to the exact claim and context.

Useful evidence may eventually include authorized representative records, human-reviewed reconciliation examples, expected inflow/outflow cases, stale and disputed data scenarios, scenario-sensitivity examples, permission and deletion tests, and feedback from intended small-business users. The exact evidence set, sample scope, and pass criteria have not been selected.

## Decisions intentionally left open

No architecture or implementation decision is established by this document. It does not choose a technology stack, bank or accounting provider, financial-data connector, data model, reconciliation formula, cash-position calculation, forecasting method, scenario algorithm, database, API, payment integration, deployment platform, delivery form, or release process.

Those decisions should follow validated user needs, financial-data permissions, the decision-support boundary, applicable review, and measurable evidence requirements rather than being inferred from this discovery note.
