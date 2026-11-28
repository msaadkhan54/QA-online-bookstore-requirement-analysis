# Online Book Store — Requirement Analysis & Sprint Planning

**Author:** Muhammad Saad Khan  
**Track:** QA Internship (Manual + Automation)  
**Deliverable Document:** [`Online_Book_Store_Requirement_Analysis_Muhammad_Saad_Khan.docx`](./Online_Book_Store_Requirement_Analysis_Muhammad_Saad_Khan.docx)

---

## Project Overview
This repository contains the complete **Software Requirement Analysis, User Stories, Gherkin Acceptance Criteria, and Sprint Planning** documentation for an **Online Book Store** e-commerce platform. The analysis translates end-user book discovery, affordability, stock visibility, and home delivery expectations into structured, testable QA artifacts.

---

## Document Contents

1. **Requirement Understanding & User Expectations (S1)**
   - Business goal and centralized e-commerce bookstore workflows
   - Core user expectations (content evaluation via reviews, budget-friendly vs. standard edition pricing, live stock checks, unified multi-genre discovery, and doorstep home delivery)
2. **Functional Requirements (S2)**
   - `FR-01`: User Registration & Email OTP Verification (8-character password validation, green highlight/checkmark states, and missing-field pop-up alerts)
   - `FR-02`: User Login, Authentication & Personalized Dashboard (user-specific cart badge count, saved address profile, and payment history)
   - `FR-03`: Book Search & Multi-Criteria Filtering (search by title/author/category; filter by author, genre, rating, price, and latest/oldest release; empty-state handling)
   - `FR-04`: View Book Details, Reviews & Stock Availability (clear headings, book summary, remaining stock count, star ratings, and written customer reviews)
   - `FR-05`: Add Book to Shopping Cart & Quantity Management (hover highlight, live cart badge and bottom-right total updates, and `+`/`-` quantity controls)
3. **Non-Functional Requirements (S3)**
   - `NFR-01`: Automated Horizontal Scaling & Load Balancing
   - `NFR-02`: Performance Optimization (Redis Caching, Sticky Sessions & Persistent Cart Recovery across browser exits)
   - `NFR-03`: Security & Data Protection (TLS encryption, password hashing, and OTP expiration rules)
4. **Agile User Stories (S4)**
   - 6 structured user stories (`US-01` to `US-06`) written in standard `As a ... I want ... so that ...` format
5. **Acceptance Criteria — Gherkin Syntax (S5)**
   - 8 BDD test scenarios (`Given / When / Then`) covering positive, negative, boundary, and session-persistence flows
6. **Sprint Planning & QA Execution Roadmap**
   - 2-Sprint agile delivery and QA testing plan covering Requirement Traceability Matrix (RTM), manual functional/negative testing, load/cache verification, and regression automation

---

## Repository Structure
```text
├── Online_Book_Store_Requirement_Analysis.docx
└── README.md
