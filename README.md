# O2C-reconciliation-automation
Automated cross-system invoice reconciliation framework using Excel and Power Query.
# O2C Reconciliation Automation & Audit Control Framework

> Automated a cross-system invoice reconciliation process using Excel and Power Query to identify material billing variances, strengthen audit readiness, and reduce manual review effort by approximately 70%.

![Control Overview](images/control-overview.png)

![Review Summary](images/review-summary.png)

---

## Executive Summary

Designed and implemented an automated reconciliation framework to compare invoice data between two operational systems used for billing.

Billing amounts were generated in a service management system and flowed one-way to a billing platform for invoice generation. Because changes made in the billing platform did not flow back to the source system, periodic reconciliation was required to ensure invoice integrity and identify material discrepancies.

The solution used Power Query to apply rule-based filtering logic, isolate exceptions above a materiality threshold, and generate an audit-ready summary report.

The project was recognized by the CFO as one of the most impactful analytical solutions developed within the finance organization and was adopted as a standard internal control framework.

---

## Business Challenge

The organization relied on two operational systems with a one-way data flow:

- **Service Management System (System of Record):** Generates Time & Materials billing amounts.
- **Billing Platform:** Receives released billing data and generates customer invoices.

Because updates made in the billing platform did not flow back to the source system, discrepancies could arise due to:

- Timing differences
- Interface issues
- Manual downstream adjustments
- Incorrect release status

Finance needed a scalable control to identify and explain material variances between the two systems.

---

## Solution Overview

I developed an automated reconciliation model in Excel and Power Query that:

1. Imports source data from both systems
2. Applies rule-based filtering logic
3. Compares invoice amounts
4. Flags variances above a materiality threshold
5. Generates pivot-based summaries
6. Produces audit-ready conclusions

---

## Control Logic

### Part 1 – Source System to Billing Platform

- Extract all Time & Materials billing records
- Exclude zero-value transactions
- Exclude fixed-price jobs
- Compare amounts between systems
- Flag variances greater than the review threshold
- Investigate material exceptions

### Part 2 – Billing Platform to Source System

- Identify invoices present in the billing platform but not reflected in the source system
- Exclude known non-reconciling items
- Highlight completeness exceptions requiring follow-up

---

## Sample Results

For one quarterly review:

- **14,095** total records extracted
- **1,148** in-scope Time & Materials records
- **111** records with identified variances
- **66** exceptions exceeding the materiality threshold

The solution reduced thousands of transactions into a concise list of actionable exceptions requiring investigation.

---

## Impact

- Reduced manual reconciliation effort by ~70%
- Improved audit readiness and consistency
- Standardized a recurring internal control
- Accelerated identification of material billing discrepancies
- Recognized by the CFO and adopted as a standard control framework

---

## Technical Architecture

### Tools Used

- Microsoft Excel
- Power Query (M)
- Pivot Tables
- Dynamic formulas

### Key Techniques

- Rule-based flag logic
- Cross-system joins
- Threshold-based exception filtering
- Pivot-driven summaries
- Dynamic file path handling

---

## My Role

I led the design and development of the reconciliation framework, including:

- Defining business rules and control logic
- Building Power Query transformations
- Creating summary dashboards and review outputs
- Drafting audit-ready documentation
- Presenting results to finance leadership and auditors

---

## Skills Demonstrated

`Power Query` `Excel Automation` `Financial Controls` `Audit Support`
`Variance Analysis` `Process Improvement` `FP&A` `Revenue Operations`

---

## Confidentiality Note

This project is a generalized representation of a real-world internal control framework. All company-specific information, data, and identifiers have been removed or anonymized.
