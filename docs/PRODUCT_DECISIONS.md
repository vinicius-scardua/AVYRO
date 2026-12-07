# AVYRO — Product Decisions

This document records important product decisions made during AVYRO's development and the reasoning behind them.

It highlights how user needs, financial concepts, usability, and product requirements influenced the platform's design.

## 1. Monthly Availability vs. Bank Balance

**Decision:** Monthly availability represents income minus expenses within the selected month, not the user's actual bank balance.

**Reasoning:** A monthly cash flow indicator should communicate financial performance during a specific period. Mixing it with bank balances could create misleading information.

**Product impact:** Users can understand how much remains from their monthly income without confusing this indicator with their total financial resources.

## 2. Receivables Separate from Regular Income

**Decision:** Amounts owed by other people are managed in a dedicated Receivables module.

**Reasoning:** Reimbursements and shared expenses represent the return of money previously paid, rather than new income.

**Product impact:** Monthly income calculations remain more consistent, while users can track outstanding amounts, partial repayments, and payment history.

## 3. Assets Separate from Monthly Cash Flow

**Decision:** Manually registered financial assets and balances do not automatically affect monthly income or expenses.

**Reasoning:** Asset tracking and cash flow management represent different financial concepts.

**Product impact:** Users can monitor their accumulated assets without distorting monthly financial indicators.

## 4. Preservation of Historical Recurring Transactions

**Decision:** Changes to recurring transactions should apply to the selected period and future occurrences, while preserving historical records.

**Reasoning:** Updating a recurring expense should not rewrite financial information from previous months.

**Product impact:** Users can correct future payment values, dates, or recurrence settings without losing historical accuracy.

## 5. Scheduled vs. Completed Transactions

**Decision:** Scheduled financial events are distinguished from completed transactions.

**Reasoning:** An expected payment or receipt should not be represented as something that has already happened.

**Product impact:** Users gain visibility into upcoming financial commitments while maintaining a clearer view of actual financial activity.

## 6. Customizable Dashboard

**Decision:** Dashboard cards can be hidden or displayed according to user preference, while essential financial information remains available.

**Reasoning:** Not every user needs to monitor every financial module with the same frequency.

**Product impact:** The overview becomes more adaptable without requiring the removal of underlying records or functionality.

## 7. Mobile-First Experience and Responsive Navigation

**Decision:** AVYRO supports both desktop and mobile experiences, including navigation adapted to smaller screens.

**Reasoning:** Personal finance management is an everyday activity that should be accessible across devices.

**Product impact:** Users can manage their finances through a consistent interface whether using a computer or smartphone.

## 8. Manual Asset Management Instead of Open Finance

**Decision:** The initial asset management experience uses manually registered balances and contributions rather than automatic bank integrations.

**Reasoning:** This approach keeps the initial product scope focused and avoids introducing external financial integrations as a dependency.

**Product impact:** Users retain control over the information they register, while the product can evolve independently of Open Finance integrations.

## 9. Independent AVYRO Friends Environment

**Decision:** A separate version of AVYRO was created to explore multi-user access and independent financial data.

**Reasoning:** The original product was developed around an individual use case. Testing with other users requires an environment that does not interfere with personal financial records.

**Product impact:** AVYRO Friends provides a separate environment for a small group of users to explore the platform and provide feedback.

## 10. AI-Assisted Product Development

**Decision:** AI-assisted tools are used throughout the development process.

**Reasoning:** These tools support implementation, troubleshooting, refinement, and exploration of technical solutions.

**Product impact:** Product requirements, business rules, prioritization, and validation decisions remain central to the development process, while AI assists with technical execution.

## 11. Continuous Product Evolution

**Decision:** AVYRO is developed iteratively, with improvements introduced as needs and opportunities are identified.

**Reasoning:** Product development requires continuous evaluation of functionality, usability, and user needs.

**Product impact:** The platform can evolve through incremental improvements instead of relying on a fixed initial scope.

---

## Documentation Note

These decisions reflect the product direction established during development. They may be reviewed and updated as implementation evolves and feedback becomes available.
