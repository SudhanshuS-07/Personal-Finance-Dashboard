# Personal Finance Dashboard

A private, local-first personal finance workspace for tracking income, expenses and spending patterns. Designed for everyday budgeting without connecting bank accounts or sending financial records to a server.

## Development status

Day 1 (December 17, 2026): product scope, dashboard structure and visual foundation. The current page is a static empty-state preview; transaction management and persistence are not implemented yet.

## Eight-day plan

| Day | Milestone |
| --- | --- |
| 1 | Product scope, accessible dashboard shell, responsive design foundation |
| 2 | Transaction model, validation, add/edit/delete flows |
| 3 | Local storage, safe recovery and empty/error states |
| 4 | Month navigation, category summaries and balance calculations |
| 5 | Budgets and spending insights |
| 6 | Search, filters, CSV export and import validation |
| 7 | Keyboard and mobile refinement, edge-case regression tests |
| 8 | Comprehensive verification, documentation and release preparation |

## Stack

HTML, CSS and browser-native JavaScript. No frameworks, build tools, paid services or external data providers. Open `index.html` in a modern browser. Browser storage behavior for local file URLs can vary; serving the files over a static HTTP origin is recommended when persistence is implemented.

## Engineering decisions

- Model monetary amounts as integer minor units, not floating-point sums.
- Use a single currency (INR) across the workspace initially; no exchange-rate conversions.
- Keep transaction, budget and storage logic independently testable.
- Validate imported and persisted data before use. Never render user input as HTML.
- Distinguish income and expense categories and show empty totals honestly.
- Provide accessible form labels, visible focus, keyboard-friendly controls and responsive layouts.
- No banking integration, investment advice or financial forecasting.

## Verification

Day 1 is an interface foundation. Browser rendering and interaction tests are pending. Later milestones will add dependency-free regression tests for currency parsing, aggregation, filtering and persistence.
