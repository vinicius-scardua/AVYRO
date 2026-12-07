# AVYRO — Testing and Validation

## 1. Purpose

This document describes the testing and validation approach used during AVYRO's development.

The objective is to verify that product functionality behaves as expected, financial information remains consistent, and the user experience is reliable across supported devices.

## 2. Functional Testing

Each feature should be evaluated against its expected behavior and requirements.

Key areas include:

- Creating, editing, and deleting transactions.
- Registering income and expenses.
- Managing recurring transactions.
- Tracking installment purchases.
- Recording receivables and partial repayments.
- Creating and monitoring budgets.
- Managing credit card invoices.
- Organizing travel expenses.
- Tracking manually registered assets.
- Reviewing financial insights.
- Customizing dashboard cards.

## 3. Financial Calculation Validation

Financial calculations require particular attention because incorrect results can affect user decisions.

Important validation scenarios include:

| Area | Validation objective |
|---|---|
| Monthly availability | Confirm income minus expenses for the selected month |
| Savings rate | Verify the relationship between income and retained amounts |
| Budget | Confirm planned amounts are compared with actual expenses |
| Receivables | Confirm partial repayments reduce outstanding amounts |
| Installments | Ensure future installments are represented in the correct periods |
| Assets | Ensure manually tracked balances do not affect monthly cash flow |
| Credit cards | Avoid counting the same expense twice |

## 4. Historical Data Integrity

Changes to financial records must preserve the consistency of historical information.

Validation should consider:

- Editing recurring transactions.
- Deactivating recurring transactions.
- Updating future installments.
- Recording partial repayments.
- Changing transaction status.
- Reviewing historical financial periods.

The expected behavior is to prevent changes to future records from unintentionally rewriting historical data.

## 5. User Interface and Responsiveness

The platform should be reviewed across desktop and mobile layouts.

Validation areas include:

- Navigation and menu behavior.
- Dashboard card organization.
- Form usability.
- Text readability.
- Responsive layouts.
- Light and dark themes.
- Consistency of visual elements.
- Access to important actions on smaller screens.

## 6. Data Separation and Access Control

AVYRO Friends introduces a separate environment for multiple users.

Validation should include:

- Confirming that each user accesses their own account.
- Checking that financial records remain isolated between accounts.
- Reviewing access restrictions.
- Confirming that unauthorized users cannot access protected information.
- Testing behavior when users sign in and sign out.

Data isolation is a critical requirement and should be verified through controlled testing rather than assumed from interface behavior alone.

## 7. Error Investigation and Troubleshooting

When unexpected behavior occurs, the investigation should consider:

1. The action that triggered the issue.
2. The expected result.
3. The actual result.
4. Relevant business rules.
5. Potential effects on related modules.
6. The correction and subsequent retesting.

This process helps identify the source of issues and reduce the risk of introducing new inconsistencies.

## 8. User Feedback

Feedback from AVYRO Friends users can help identify:

- Usability difficulties.
- Unclear terminology.
- Missing functionality.
- Unexpected behavior.
- Opportunities for simplification.
- New product requirements.

Feedback should be evaluated and prioritized according to user impact and product relevance.

## 9. Validation Principles

AVYRO follows these validation principles:

- Test functionality against defined requirements.
- Prioritize financial calculation accuracy.
- Preserve historical data integrity.
- Verify access control and data separation.
- Review usability on desktop and mobile.
- Retest affected functionality after changes.
- Use feedback to guide product improvements.

## 10. Validation Status

Testing and validation are ongoing activities throughout product development.

The existence of a test scenario in this document does not necessarily mean that it has already been executed or passed.

Results should be documented as testing progresses.

---

**Project:** AVYRO  
**Focus:** Functional reliability, financial consistency, data integrity, and user experience.
