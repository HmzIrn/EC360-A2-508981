# QuickCart Microservices — Product Backlog & Jira Seeding Guide

**Course:** EC360 - Software Engineering  
**Institution:** Department of Computer & Software Engineering, CEME, NUST  
**Semester / Class:** DE-46 (B) | Fall 2026  
**Project Key:** `QM` (`QuickCart Microservices`)  

## Author Details
* **Name:** Hamza Imran
* **Student ID / CMS ID:** 508981
* **GitHub Repository:** `EC360-A2-508981`

---

## Overview

This repository houses the source code and Agile project documentation for **QuickCart Microservices**, an e-commerce platform architected around decoupled microservices. The product backlog is structured into **4 Architectural Epics** and **16 User Stories** (totaling **76 Story Points**), complete with Connextra user story formatting, Gherkin acceptance criteria, and interactive Definition of Ready (DoR) and Definition of Done (DoD) checklists.

The backlog is automatically provisioned into a Company-Managed Jira Cloud Scrum project using the Atlassian REST API (`seed_jira_scrum.py`).

---

## Architectural Epics

The system is organized into four core domain microservices:

| Epic ID | Epic Summary | Scope & Architectural Responsibility |
| :--- | :--- | :--- |
| **EPIC-1** | User Authentication & Profile Microservice | JWT authentication, OAuth2/SSO, TOTP MFA, RBAC, and user profile/address management. |
| **EPIC-2** | Product Catalog & Elastic Search Service | High-performance catalog browsing, Elasticsearch edge-ngram indexing, faceted filtering, and real-time stock visibility. |
| **EPIC-3** | Cart & Checkout Session Microservice | Redis-backed cart state synchronization, guest-to-user cart merging, coupon validation engine, and checkout session locking. |
| **EPIC-4** | Payment Gateway & Asynchronous Notification Service | PCI-DSS compliant Stripe & PayPal payment integrations, webhook handling, and Kafka-driven email notifications. |

---

## Agile Quality Gates (DoR & DoD)

Every refined user story in the active execution pipeline enforces strict governance checklists embedded directly into the Jira issue description via Atlassian Document Format (ADF):

### Definition of Ready (DoR)
- [ ] User story adheres to Connextra template (*As a... I want... So that...*)
- [ ] Acceptance Criteria defined in Gherkin (*Given-When-Then*) format
- [ ] Estimated in Fibonacci Story Points and sized appropriately
- [ ] Technical and architectural dependencies identified and documented

### Definition of Done (DoD)
- [ ] Unit Test Coverage $\ge 80\%$ with all automated build tests passing
- [ ] Peer Code Review approved by at least 2 team members (PR merged)
- [ ] Acceptance Criteria verified and demoed in Staging environment
- [ ] Security & SonarQube quality gate passed (zero high vulnerabilities)
- [ ] API documentation and release notes updated in Confluence

---

## Product Backlog Breakdown (16 Stories | 76 Story Points)

### 1. QC Sprint 1 - Core MVP (5 Stories | 26 Story Points)
*Pre-loaded into active Sprint 1 by the seeding script. Goal: Deliver Auth & Catalog core endpoints with $\ge 80\%$ test coverage.*

| Story Summary | Epic | Points | Priority | DoR State | DoD State | Technical Notes / Dependencies |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Customer Registration with Email Verification** | EPIC-1 | 3 | Highest | `DONE` | `TODO` | SendGrid SMTP Relay; 24-hr signed HMAC token; Gherkin AC included. |
| **JWT Token Refresh and Session Expiration Handling** | EPIC-1 | 5 | Highest | `DONE` | `TODO` | Access token TTL 15 mins; Refresh token TTL 7 days in `HttpOnly` cookie. |
| **Faceted Product Filtering by Category and Price** | EPIC-2 | 5 | Highest | `DONE` | `TODO` | Target query response time $< 150\text{ms}$ under 50 concurrent requests. |
| **Full-text Elasticsearch Indexing for Products** | EPIC-2 | 8 | Highest | `DONE` | `TODO` | Elasticsearch index mapping with `edge-ngram` analyzers for typo tolerance. |
| **Persistent Guest to User Shopping Cart Merge** | EPIC-3 | 5 | Highest | `DONE` | `TODO` | Redis cart session reconciliation using UUID cookie keys. |

### 2. Sprint 2 Candidate Stories (5 Stories | 24 Story Points)
*Seeded at the top of the Product Backlog for Sprint 2 planning. Story `QM-10` serves as the completed DoR exemplar, while the remaining 4 stories require Gherkin Acceptance Criteria completion and DoR verification.*

| Story Summary | Epic | Points | Priority | DoR State | DoD State | Technical Notes / Dependencies |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Guest Checkout Session Initialization** *(Exemplar)* | EPIC-3 | 3 | Highest | `DONE` | `TODO` | 30-min locked checkout session token; reserves warehouse stock. |
| **Secure Credit Card Checkout via Stripe Gateway** | EPIC-4 | 8 | Highest | `TODO` | `TODO` | Stripe Elements tokenization (PCI-DSS Level 1); Stripe PaymentIntents v3. |
| **User Multi-Factor Authentication (MFA) via TOTP** | EPIC-1 | 8 | High | `TODO` | `TODO` | Google Authenticator / Authy TOTP integration for profile protection. |
| **Promotional Discount Code Calculation Engine** | EPIC-3 | 3 | Medium | `TODO` | `TODO` | Percentage and flat discount calculation applied dynamically at checkout. |
| **Asynchronous Order Confirmation Email Dispatch** | EPIC-4 | 2 | High | `TODO` | `TODO` | Event-driven via Kafka topic `orders.completed` consumed by Notification Worker. |

### 3. Unassigned Product Backlog (6 Stories | 26 Story Points)
*Raw, unrefined future scope queued in the Product Backlog without DoR/DoD checklists.*

| Story Summary | Epic | Points | Priority | Notes |
| :--- | :--- | :---: | :---: | :--- |
| **Real-Time Product Stock Inventory Level Display** | EPIC-2 | 3 | High | Live stock counts and "Low Stock" indicators on product detail pages. |
| **Customer Saved Items Wishlist Management** | EPIC-2 | 3 | Medium | Private product bookmarking for authenticated users. |
| **Social Single Sign-On (SSO) with Google and GitHub** | EPIC-1 | 5 | High | OAuth2 authentication flows for Google and GitHub providers. |
| **PayPal Express Checkout Integration** | EPIC-4 | 5 | High | Digital wallet checkout flow for international buyers. |
| **Automated Abandoned Cart Reminder Webhook** | EPIC-3 | 5 | Medium | Dispatches reminder notifications 4 hours post-abandonment. |
| **Delivery Address Book with Autocomplete Validation** | EPIC-1 | 5 | High | Multi-address storage validated via Google Places API autocomplete. |

---

## Automated Jira Seeding (`seed_jira_scrum.py`)

The `seed_jira_scrum.py` automation script interacts with the **Jira Cloud REST API v3** and **Jira Agile REST API v1.0** to build a clean Scrum workspace from scratch:

1. **Workspace Reset:** Checks for any existing `QM` project, deletes it for a clean state, and provisions a fresh Company-Managed Scrum project (`com.pyxis.greenhopper.jira:gh-simplified-scrum-classic`).
2. **Board & Field Discovery:** Dynamically resolves the Scrum Board ID and custom Story Point estimation field IDs.
3. **Hierarchical Issue Creation:** Seeds the 4 Epics, links all 16 User Stories to their parent Epics, assigns native priorities and Fibonacci story points, and converts Markdown/Gherkin descriptions plus DoR/DoD checklists into native interactive Atlassian Document Format (`taskList` / `taskItem`) nodes.
4. **Sprint Allocation:** Cleans up empty template sprints, creates **QC Sprint 1 - Core MVP**, and pre-loads the 5 core MVP stories (26 points).


## Repository Structure & Branching Workflow

```text
EC360-A2-[YourStudentID]/
├── README.md           # Backlog architecture, quality gates, and workflow documentation
├── auth_service.py     # Customer registration & authentication implementation (QM-5)
└── test_auth.py        # Automated unit & integration test suite (QM-5)
```

* **`main`**: Stable baseline branch.
* **`feature/QM-5-auth`**: Feature branch for implementing *Customer Registration with Email Verification* (`QM-5`), merged into `main` via `--no-ff` to preserve commit graph history and maintain bidirectional traceability with Jira Cloud.