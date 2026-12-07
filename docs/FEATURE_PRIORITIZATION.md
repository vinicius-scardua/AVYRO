# AVYRO — Feature Prioritization

## 1. Purpose

This document describes the approach used to prioritize features and improvements throughout AVYRO's development.

The objective is to ensure that development efforts address relevant user problems, maintain product consistency, and support the platform's long-term evolution.

## 2. Prioritization Principles

Feature prioritization considers five main factors:

### User Impact

How much does the feature improve the user's ability to manage personal finances?

### Functional Importance

Does the feature address a core product requirement or improve an existing financial workflow?

### Dependencies

Does the feature depend on another functionality, technical change, or business rule?

### Implementation Effort

How much development and testing effort is required?

### Data Integrity and Risk

Could the change affect financial calculations, historical records, or user data access?

Changes involving financial integrity or security require particular attention.

## 3. Prioritization Framework

AVYRO uses a qualitative assessment to organize development priorities.

| Priority | Description | Approach |
|---|---|---|
| Critical | Issues affecting data integrity, security, or essential functionality | Address as soon as possible |
| High | Improvements with significant user or operational impact | Prioritize in the development cycle |
| Medium | Valuable improvements that enhance usability or functionality | Schedule according to dependencies and capacity |
| Low | Enhancements with limited immediate impact | Consider for future iterations |

This framework supports decision-making without treating every feature request as equally urgent.

## 4. Feature Evaluation

Before prioritizing a feature, the following questions should be considered:

1. What user problem does it solve?
2. Who benefits from the improvement?
3. What is the expected outcome?
4. Does it depend on existing functionality?
5. Could it affect financial calculations or historical data?
6. How much effort is required to implement and validate it?
7. Is there a simpler alternative?

The answers help determine whether a feature should be developed immediately, scheduled for a future iteration, or reconsidered.

## 5. Current Development Priorities

The following priorities reflect the current product direction.

### Completed

- [x] PDF attachment and import support for credit card invoices.

### Next Priorities

**1. Intelligent Financial Assistance**

- Enable contextual questions in Overview and Insights.
- Provide answers based on relevant financial information.
- Improve access to financial insights.

**2. Scheduled Financial Commitments**

- Develop a dedicated experience for scheduled pending transactions.
- Improve visibility into upcoming financial obligations.
- Clarify the relationship between scheduled and completed transactions.

**3. Insights and Notifications**

- Expand contextual financial alerts.
- Improve visibility into relevant financial events.
- Evaluate PWA notifications and reminders.

## 6. Managing the Backlog

New ideas, issues, and improvement requests should be documented before implementation.

Each backlog item should include:

- Title.
- Problem or opportunity.
- Expected outcome.
- Priority.
- Dependencies.
- Acceptance criteria.
- Current status.

This structure helps maintain visibility and reduces the risk of implementing isolated changes without considering their impact on the overall product.

## 7. Reprioritization

Priorities may change when:

- A critical issue is identified.
- User feedback reveals a more urgent need.
- A technical dependency changes.
- A new requirement affects existing functionality.
- Testing reveals unexpected behavior.

Reprioritization should consider both immediate needs and long-term product consistency.

## 8. Prioritization Philosophy

AVYRO prioritizes solving meaningful problems over simply increasing the number of features.

The goal is to develop a coherent product in which each improvement contributes to usability, reliability, and a better financial management experience.

---

**Project:** AVYRO  
**Approach:** Impact-based, iterative feature prioritization.
