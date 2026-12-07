# AVYRO — Business Rules

This document describes the main business rules that guide AVYRO's financial calculations, transaction management, and product behavior.

The purpose is to ensure consistency across the platform and prevent financial information from being duplicated, misclassified, or incorrectly represented.

## 1. Monthly Cash Flow

### 1.1 Monthly Availability

Monthly availability represents the difference between income and expenses within the selected month.

**Formula:**

`Monthly Availability = Monthly Income - Monthly Expenses`

This indicator does not represent the user's actual bank account balance or total financial assets.

### 1.2 Income

Income records represent money received or expected from regular financial sources.

Income must be associated with a date, amount, and relevant classification.

Scheduled income and completed income must be distinguished.

### 1.3 Expenses

Expenses represent financial commitments or payments registered by the user.

Each expense should contain relevant information such as amount, category, date, and payment status.

### 1.4 Transaction Status

Transactions may be scheduled or completed.

- **Scheduled:** a future financial event that has not yet been confirmed as completed.
- **Completed:** a financial event that has already occurred or been confirmed by the user.

Scheduled transactions must not be treated as completed payments or receipts.

## 2. Recurring Transactions

Recurring transactions represent financial events that repeat according to a defined frequency.

Examples include rent, subscriptions, insurance, and regular services.

### 2.1 Editing a Recurring Transaction

When a recurring transaction is edited for a selected month, the intended behavior is to apply the changes to that occurrence and subsequent occurrences.

Historical occurrences must remain unchanged.

### 2.2 Deactivating a Recurring Transaction

When a recurring transaction is deactivated from a selected month:

- The selected month's generated occurrence is removed when applicable.
- Future occurrences are no longer generated.
- Historical records are preserved.

These rules ensure that changes to future commitments do not rewrite financial history.

## 3. Installment Management

Installment purchases represent expenses divided into multiple payments over time.

The platform must distinguish between:

- The original purchase.
- The individual installments.
- The installments already completed.
- The installments scheduled for future months.

Future installments must remain visible to support financial planning.

Installment tracking must avoid treating the full purchase amount as a new expense in every installment month.

## 4. Receivables

Receivables represent amounts that other people owe the user.

Examples include:

- Shared purchases.
- Travel expenses paid on behalf of others.
- Personal loans.
- Reimbursements.

### 4.1 Separation from Regular Income

Receivables must remain separate from regular income.

A reimbursement is not automatically considered new income because it represents the return of money previously paid by the user.

### 4.2 Partial Repayments

A receivable may be settled through multiple partial payments.

The platform should maintain payment history and update the outstanding amount accordingly.

**Formula:**

`Outstanding Amount = Original Amount - Total Repayments`

### 4.3 Receivable Status

The receivable status should reflect whether the amount is:

- Outstanding.
- Partially paid.
- Fully paid.

## 5. Assets and Financial Balances

The Assets module is intended for manually registered financial balances and contributions.

Examples include:

- Bank balances.
- Fixed-income investments.
- Other personal financial assets.

### 5.1 Independence from Cash Flow

Asset balances must not automatically affect monthly income or expenses.

Registering an asset or contribution is not equivalent to recording regular income.

### 5.2 Contributions and Earnings

The platform may distinguish between:

- Total contributions.
- Current asset balance.
- Accumulated earnings.

These indicators help users understand the evolution of their manually tracked assets.

## 6. Budget Planning

Budgets are organized by spending category and selected period.

The platform should allow users to compare planned amounts with actual expenses.

**Basic calculation:**

`Remaining Budget = Planned Budget - Actual Expenses`

Budget calculations must use the relevant period and category.

A budget indicator should not be confused with the user's total available balance.

## 7. Credit Cards

Credit card expenses and invoices must be organized in a way that helps users monitor their commitments.

Card invoices should provide visibility into:

- Total invoice amount.
- Individual card expenses.
- Payment status.
- Relevant billing period.

Credit card spending must be represented consistently to avoid double-counting expenses in monthly cash flow calculations.

## 8. Travel Expenses

Travel-related expenses are organized to help users understand the financial impact of each trip.

The platform should distinguish travel-related records from the general financial overview while allowing relevant expenses to be analyzed.

Travel expenses must not be counted twice when displayed in both travel-specific and general financial views.

## 9. Dashboard Indicators

Dashboard indicators must reflect their defined financial meaning.

Examples include:

| Indicator | Business meaning |
|---|---|
| Monthly Availability | Income minus expenses in the selected month |
| Income | Income registered for the selected period |
| Expenses | Expenses registered for the selected period |
| Savings Rate | Relationship between income and the amount retained |
| Upcoming Payments | Scheduled expenses |
| Scheduled Income | Expected income |
| Receivables | Amounts owed by other people |
| Assets | Manually tracked financial balances |

Dashboard cards may be customizable, but hiding a card must not delete its underlying financial records.

## 10. Data Integrity Principles

AVYRO follows these principles when handling financial information:

- Preserve historical records when future transactions change.
- Avoid duplicate financial entries.
- Keep different financial concepts separated.
- Ensure calculations use the correct period.
- Distinguish scheduled events from completed transactions.
- Avoid presenting manually tracked assets as cash flow.
- Maintain consistency between dashboard indicators and detailed modules.

## 11. Documentation Scope

This document describes the intended business logic of AVYRO.

Specific implementation details may evolve as the product develops. When a business rule changes, the corresponding functionality and documentation should be reviewed together.
