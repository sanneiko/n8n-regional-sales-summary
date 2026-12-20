# Regional Sales Summary Automation with n8n

An automated sales reporting workflow built with n8n, data integration, and aggregation.

## Project Overview

This project demonstrates how to automate regional sales reporting using n8n.

The workflow retrieves order data from an external source, combines it with customer information, processes sales records, and generates regional sales summaries.

## Workflow Architecture

![Regional Sales Summary Workflow](workflow.png)

## Workflow Steps

1. **Retrieve Order Data** — retrieves sales order information from an external source.
2. **Get Customer Data** — retrieves customer information from a Data Table.
3. **Merge Data** — combines order data with customer information.
4. **Process Data** — organizes and prepares sales records for reporting.
5. **Sort Orders** — sorts orders by total value.
6. **Summarize by Region** — groups orders by region and calculates total sales and order counts.

## Tools & Technologies

- n8n
- HTTP Request
- Data Tables
- Merge
- Sort
- Summarize

## Results

The workflow successfully processed 30 orders across 4 regions.

| Region | Orders | Total Sales |
|---|---:|---:|
| Europe | 12 | $3,590.54 |
| Americas | 9 | $2,110.08 |
| Asia | 7 | $1,588.73 |
| Oceania | 2 | $297.17 |
| **Total** | **30** | **$7,586.52** |

## Project Goal

To demonstrate practical n8n automation skills, including data integration, data transformation, aggregation, and automated sales reporting.
