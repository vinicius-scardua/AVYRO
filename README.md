# AVYRO
### Your money, your plans, your pace.

**A Personal Finance Management Platform | Product Case Study**

AVYRO is an independent digital product initiative designed to simplify personal financial management through structured data, meaningful insights, and an intuitive user experience.

The project started with a personal need: bringing financial information together in one place and turning it into something easier to understand, organize, and act upon.

Rather than building another expense tracker, the goal was to develop a more complete financial management experience.

## Product Preview

![AVYRO Overview](assets/screenshots/overview.png)

*Screenshot featuring real financial data, anonymized for portfolio demonstration.*

---

## 1. The Problem

Personal financial information is often scattered across spreadsheets, banking applications, notes, and disconnected tools.

This fragmentation makes it difficult to:

- Understand actual monthly financial performance.
- Track recurring expenses and future installments.
- Plan budgets and monitor spending categories.
- Manage shared expenses and reimbursements.
- Evaluate travel costs without losing visibility of everyday finances.
- Compare financial performance over time.

The challenge was not simply recording transactions. It was creating a clearer way to understand and organize financial life.

## 2. The Solution

AVYRO brings different aspects of personal financial management into a single platform.

Its core capabilities include:

- **Financial Management:** income, expenses, transfers, and transaction history.
- **Recurring Transactions:** structured management of scheduled financial commitments.
- **Installment Tracking:** organization of purchases and future payment obligations.
- **Budget Planning:** category-based budgets and spending analysis.
- **Travel Management:** organization and analysis of travel-related expenses.
- **Receivables:** tracking amounts owed by other people, including partial repayments.
- **Financial Insights:** historical comparisons, indicators, and interactive visualizations.
- **Personalization:** configurable dashboard cards and user preferences.

## 3. Product Thinking & Business Rules

A central part of AVYRO's development was defining how financial information should be interpreted.

Some examples of product decisions:

- Monthly available funds represent income minus expenses for the selected month, rather than the user's total bank balance.
- Scheduled transactions are distinguished from completed financial movements.
- Receivables are tracked separately from regular income.
- Asset balances are managed independently from monthly cash flow.
- Installments and recurring expenses require consistent rules to preserve historical records.

These decisions help ensure that the interface communicates financial information accurately instead of simply displaying numbers.

## 4. Technology Stack

- React
- TypeScript
- TanStack Router
- Tailwind CSS
- Recharts
- Lovable Cloud
- PostgreSQL-based database infrastructure

Development involved AI-assisted tools alongside iterative implementation, technical review, and product decision-making.

## 5. Product Development

AVYRO was developed through an iterative process involving:

- Problem identification and product definition.
- Feature discovery and requirements organization.
- Business rule definition.
- Interface and user experience decisions.
- Implementation and refinement.
- Testing and troubleshooting.
- Continuous product evolution.

The project demonstrates the intersection of product thinking, operational organization, technology, and AI-assisted development.

## 6. Product Evolution

The project evolved into two distinct environments:

**AVYRO Personal**

The original application, developed around individual financial management needs and used as the foundation for the product's business rules and experience.

**AVYRO Friends**

An independent multi-user version created to explore the transition from a personal application to a product that can serve different users with separate accounts and financial data.

This version is being introduced to a small group of users for practical feedback and further evaluation.

## 7. Documentation

The repository includes documentation covering the product's strategy, requirements, business rules, development process, and technical organization.

| Document | Description |
|---|---|
| [Product Overview](docs/PRODUCT_OVERVIEW.md) | Product vision, audience, and value proposition |
| [Business Rules](docs/BUSINESS_RULES.md) | Financial logic and operational rules |
| [Product Decisions](docs/PRODUCT_DECISIONS.md) | Key product decisions and their rationale |
| [Product Requirements](docs/PRODUCT_REQUIREMENTS.md) | Functional and non-functional requirements |
| [Feature Prioritization](docs/FEATURE_PRIORITIZATION.md) | Prioritization principles and framework |
| [Development Process](docs/DEVELOPMENT_PROCESS.md) | Product development approach |
| [User Flows](docs/USER_FLOWS.md) | Main user journeys and interactions |
| [Technical Overview](docs/TECHNICAL_OVERVIEW.md) | Technology stack and technical organization |
| [Testing & Validation](docs/TESTING_AND_VALIDATION.md) | Testing and validation strategy |
| [Project History](docs/PROJECT_HISTORY.md) | Product evolution and lessons learned |
| [Known Limitations](docs/KNOWN_LIMITATIONS.md) | Current limitations and considerations |

See the [Product Roadmap](ROADMAP.md) for planned improvements and future development priorities.

## 8. Privacy & Demonstration

This repository is intended for portfolio and demonstration purposes.

- Screenshots may contain real financial values that have been anonymized for demonstration.
- Personal names, financial institutions, and identifiable information are removed from published screenshots.
- No credentials, private account information, or personal financial records are included in the repository.
- The documentation focuses on product decisions, architecture, development, and learning outcomes.

## 9. Project Status

**Active development and user validation.**

AVYRO continues to evolve through feature improvements, usability refinements, and feedback from real-world usage.

---

**Built as an independent product initiative by Vinícius Scardua.**
