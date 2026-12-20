# Regional Sales Summary Automation (n8n)

## Overview

An automated n8n workflow designed to process sales order data and generate regional sales reports.

The workflow combines order and customer data, groups orders by region, and calculates key sales metrics.

## Workflow Features

- Retrieve order data from an external source
- Combine order data with customer information
- Process and organize sales records
- Sort orders by total value
- Group orders by region
- Calculate total sales using Sum
- Count orders using Count
- Generate regional sales summaries

## Tools & Technologies

- n8n
- HTTP Request
- Data Tables
- Merge
- Sort
- Summarize

## Results

Successfully processed 30 orders across 4 regions.

| Region | Orders | Total Sales |
|---|---:|---:|
| Europe | 12 | $3,590.54 |
| Americas | 9 | $2,110.08 |
| Asia | 7 | $1,588.73 |
| Oceania | 2 | $297.17 |
| **Total** | **30** | **$7,586.52** |

## Purpose

Demonstrates workflow automation, data integration, aggregation, and regional sales reporting using n8n.
