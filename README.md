# Warehouse Order Automation with n8n

An automated warehouse order processing workflow built with n8n, API integration, JavaScript, and Discord.

## Project Overview

This project demonstrates how to automate warehouse order processing and error monitoring using n8n.

The main workflow retrieves order data from an external API, checks order statuses, routes data based on conditions, updates order records, calculates order statistics, and sends notifications to Discord.

An additional error monitoring workflow detects execution failures and automatically sends error alerts to Discord.

## Workflow Architecture

![Warehouse Order Automation Workflow](workflow.png)

## Workflow Steps

1. **Trigger** — starts the workflow manually or on a scheduled basis.
2. **Retrieve Order Data** — fetches order information from an external API.
3. **Process Data** — processes and prepares order records.
4. **Check Order Status** — evaluates order statuses and routes data based on conditions.
5. **Update Order Records** — updates order information.
6. **Calculate Statistics** — calculates order statistics.
7. **Discord Notifications** — sends relevant notifications to Discord.

## Error Monitoring

An additional workflow named `Monitor Report Errors` provides automated error monitoring.

### Error Monitoring Features

- Detects failed production executions.
- Captures workflow names and error messages.
- Identifies the last executed node.
- Provides execution URLs for debugging.
- Sends automatic error notifications to Discord.

### Error Monitoring Architecture

![Error Monitoring Workflow](error-monitoring.png)

## Tools & Technologies

- n8n
- HTTP Request
- JavaScript
- Conditional Logic
- Data Processing
- Discord Webhook
- Error Trigger
- Edit Fields (Set)

## Project Goals

- Automate warehouse order processing.
- Reduce manual operations.
- Process and organize order data.
- Calculate order statistics.
- Monitor workflow execution errors.
- Improve automation reliability through Discord notifications.
