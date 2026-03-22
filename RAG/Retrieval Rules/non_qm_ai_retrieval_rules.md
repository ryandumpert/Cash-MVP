# Non-QM AI Retrieval Rules

## Purpose of This Document

This document provides **retrieval guidance for AI systems using the Non-QM knowledge base**. It defines which document should be consulted when answering specific categories of questions.

The goal is to improve **retrieval accuracy, reduce hallucinations, and ensure the AI references the correct authoritative document** when responding to users.

These rules are designed for Retrieval-Augmented Generation (RAG) systems that query the Non-QM knowledge base.

---

# Retrieval Principles

1. Each topic should retrieve **the single most relevant document first**.
2. Secondary documents should only be retrieved if additional context is needed.
3. Avoid retrieving multiple documents that cover overlapping concepts unless the question explicitly requires comparison.
4. Prefer documents that contain **concept explanations** for general questions and **calculation documents** for math or financial analysis questions.

---

# Document Retrieval Mapping

## General Non-QM Questions

Use when questions involve the overall Non-QM lending space.

Retrieve:

Document 1 — Non-QM Lending Foundations and Market Context

Examples:

- "What is a non-QM loan?"
- "Why do non-QM loans exist?"
- "Who uses non-QM mortgages?"

---

## Non-QM Loan Types

Use when questions involve **types of non-QM loan programs**.

Retrieve:

Document 2 — Non-QM Loan Product Taxonomy and Classification

Examples:

- "What types of non-QM loans exist?"
- "What is the difference between DSCR and bank statement loans?"

---

## DSCR Loan Concepts

Use when questions involve **DSCR loan purpose or qualification philosophy**.

Retrieve:

Document 3 — DSCR Loans – Concepts and Qualification

Examples:

- "What is a DSCR loan?"
- "Who qualifies for DSCR loans?"
- "What properties can use DSCR financing?"

---

## DSCR Calculations

Use when questions involve **DSCR formulas or financial calculations**.

Retrieve:

Document 4 — DSCR Loan Underwriting and Calculation Framework

Examples:

- "How do you calculate DSCR?"
- "What income is used in DSCR?"
- "What does a DSCR of 1.2 mean?"

---

## No-Ratio / DSCR-0 Loans

Use when questions involve **loans that do not require DSCR or income ratios**.

Retrieve:

Document 5 — No-Ratio (DSCR-0) Investment Loans

Examples:

- "What is a no-ratio loan?"
- "What is a DSCR-0 loan?"

---

## Self-Employed Borrower Loans

Use when questions involve **bank statement income qualification**.

Retrieve:

Document 6 — Bank Statement Loans – Self-Employed Borrower Qualification

Examples:

- "How do bank statement loans work?"
- "Can self-employed borrowers qualify without tax returns?"

---

## Fix & Flip Loan Structure

Use when questions involve **bridge loans, rehab loans, or renovation financing structure**.

Retrieve:

Document 7 — Fix & Flip (Bridge / Rehab) Loans

Examples:

- "What is a fix and flip loan?"
- "How do rehab loans work?"

---

## Fix & Flip Deal Financial Analysis

Use when questions involve **flip deal profitability or investment feasibility**.

Retrieve:

Document 8 — Fix & Flip Loan Financial Analysis and Feasibility

Examples:

- "How do you analyze a flip deal?"
- "What is ARV in a flip project?"

---

## BRRRR Strategy Process

Use when questions involve **how the BRRRR strategy works operationally**.

Retrieve:

Document 9 — BRRRR Strategy Financing

Examples:

- "What is the BRRRR strategy?"
- "How does BRRRR financing work?"

---

## BRRRR Financial Modeling

Use when questions involve **BRRRR investment returns or capital recovery**.

Retrieve:

Document 10 — BRRRR Investment Financial Modeling

Examples:

- "How does BRRRR recover capital?"
- "How do you calculate BRRRR ROI?"

---

## Refinance Questions

Use when questions involve **refinancing strategies and loan replacement**.

Retrieve:

Document 11 — Non-QM Refinance Structures

Examples:

- "What is a cash-out refinance?"
- "How do investors refinance rental properties?"

---

## Rental Property Financial Performance

Use when questions involve **cash flow, rental income, or NOI analysis**.

Retrieve:

Document 12 — Investment Property Cash Flow and Rental Analysis

Examples:

- "How do you calculate rental property cash flow?"
- "What is NOI?"

---

## Borrower Risk Evaluation

Use when questions involve **how lenders evaluate borrower risk**.

Retrieve:

Document 13 — Non-QM Borrower Risk Factors and Underwriting Principles

Examples:

- "What do lenders look for when approving loans?"
- "How do lenders evaluate risk in non-QM loans?"

---

## Investor Financing Strategy

Use when questions involve **how investors structure financing to grow portfolios**.

Retrieve:

Document 14 — Investor Real Estate Financing Strategies

Examples:

- "How do investors scale real estate portfolios?"
- "What financing strategies do real estate investors use?"

---

# Multi-Document Retrieval Rules

Certain questions may require combining two documents.

Common pairings include:

DSCR concept + DSCR math

Retrieve:

Document 3 + Document 4

---

Fix & flip loan structure + flip deal analysis

Retrieve:

Document 7 + Document 8

---

BRRRR process + BRRRR financial modeling

Retrieve:

Document 9 + Document 10

---

Rental property performance + DSCR analysis

Retrieve:

Document 12 + Document 4

---

# Retrieval Priority Guidance

When multiple documents are relevant:

1. Retrieve the **most specific document first**.
2. Retrieve conceptual explanations before financial modeling unless the user specifically asks for calculations.
3. Avoid retrieving more than **two documents per response** unless necessary.

---

# Summary

These retrieval rules ensure that the AI system consistently selects the correct knowledge source for Non-QM lending questions. By mapping user intent to specific documents, the system can provide more accurate answers while minimizing irrelevant context and hallucinated information.

