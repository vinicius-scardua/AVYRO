# AVYRO — Known Limitations

## 1. Purpose

This document records known product limitations, areas under development, and aspects that require further validation.

Its purpose is to maintain transparency about the current state of AVYRO and provide visibility into opportunities for improvement.

## 2. Financial Data Entry

AVYRO currently relies on user-provided financial information for its core financial management experience.

**Limitation:**
- Financial records require manual registration or supported import workflows.
- Automatic synchronization with bank accounts is not part of the current product scope.

**Future opportunity:**
- Evaluate additional ways to simplify financial data entry.

## 3. Credit Card Invoice Processing

AVYRO supports PDF attachment and import functionality for credit card invoices.

**Validation considerations:**
- Review the accuracy of extracted information.
- Check how different invoice layouts are handled.
- Verify imported records before they affect financial calculations.
- Prevent duplicate expenses.

**Future opportunity:**
- Improve document processing and review workflows.

## 4. Intelligent Financial Assistance

Contextual financial questions and answers are part of the product's development roadmap.

**Current limitation:**
- The intelligent assistance experience is not yet fully implemented and validated across the Overview and Insights sections.

**Future opportunity:**
- Expand contextual answers based on the user's financial information.
- Improve the relevance and clarity of generated insights.

## 5. Scheduled Financial Commitments

AVYRO already distinguishes scheduled transactions from completed transactions.

**Current limitation:**
- The dedicated experience for managing scheduled pending commitments is still part of the development roadmap.

**Future opportunity:**
- Improve the organization and visibility of upcoming financial obligations.

## 6. Notifications and Reminders

**Current limitation:**
- Advanced contextual alerts and PWA push notifications remain opportunities for further development.

**Future opportunity:**
- Evaluate reminders for relevant financial events.
- Improve the timing and usefulness of notifications.

## 7. Manual Asset Management

The Assets module relies on manually registered balances and contributions.

**Limitation:**
- Automatic synchronization with financial institutions is not currently part of the product scope.

**Future opportunity:**
- Evaluate additional ways to simplify balance updates while preserving user control.

## 8. Multi-User Validation

AVYRO Friends was created to explore an environment with multiple independent users.

**Validation considerations:**
- Confirm that each account accesses only its own financial records.
- Test access restrictions between different accounts.
- Evaluate usability with different users.
- Collect feedback about the experience.

The existence of separate accounts does not, by itself, establish that all data isolation scenarios have been independently validated.

## 9. Product Scope

AVYRO focuses on personal financial organization rather than replacing banking applications or providing regulated financial services.

The platform is designed to support organization, monitoring, and analysis of user-provided financial information.

## 10. Continuous Improvement

Known limitations should be reviewed as the product evolves.

New issues may be identified through:

- Functional testing.
- User feedback.
- Troubleshooting.
- Changes in product requirements.
- Evaluation of new use cases.

Limitations should be updated when functionality is implemented and validated.

---

**Project:** AVYRO  
**Status:** Active development and continuous improvement.
