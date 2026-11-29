# Customer Feedback Analysis – n8n Workflow

## 1. Overview

This folder contains the n8n workflow export for the APEXECOM Customer Feedback Analysis and Intelligent Escalation automation.

The workflow uses AI to analyse customer reviews, classify sentiment, identify issue categories, assess severity, prevent duplicate analysis records, and notify the operations team when human intervention is required.

**Workflow Name:** `CustomerFeedback_Analysis`

**Workflow File:** `FinalCustomerFeedback_Analysis.json`

## 2. Workflow Architecture

The workflow consists of the following major processing stages:

1. **Workflow Trigger:** Supports manual execution and an HTTP POST webhook.
2. **Feedback Retrieval:** Fetches customer feedback records from the Supabase `Feedback` table.
3. **Processing Limit:** Restricts processing to a maximum of 20 records per execution.
4. **AI Analysis:** Uses OpenAI GPT-5 mini to analyse customer reviews.
5. **Structured Output:** Uses a Structured Output Parser to obtain consistent analysis fields.
6. **Business Rule Processing:** JavaScript applies severity and escalation rules.
7. **Duplicate Verification:** Checks whether the feedback ID already exists in the `feedback_analysis` table.
8. **Database Insertion:** Stores new analysis records in Supabase.
9. **Escalation Decision:** An IF node checks the `escalation_required` condition.
10. **Email Notification:** Gmail sends an escalation notification when required.

## 3. Technology and Integrations

| Component | Technology |
|---|---|
| Workflow Automation | n8n |
| AI Model | OpenAI GPT-5 mini |
| Output Validation | Structured Output Parser |
| Business Logic | JavaScript |
| Source Database | Supabase – Feedback |
| Analysis Database | Supabase – feedback_analysis |
| Notifications | Gmail |

## 4. AI Analysis Output

The AI analysis generates the following fields:

- `sentiment`
- `category`
- `key_issue`
- `severity`

The JavaScript processing node additionally prepares:

- `recommended_action`
- `escalation_required`
- `escalation_reason`
- `analysis_status`

## 5. Severity and Escalation Rules

| Severity | Workflow Action |
|---|---|
| Low | Record and monitor feedback |
| Medium | Escalate for customer support review |
| High | Request urgent human review |

An additional business rule upgrades negative feedback with a one-star rating to high severity.

The IF node checks whether `escalation_required` is true before sending an email through Gmail.

## 6. Database Configuration

**Source Table:** `Feedback`

Used to retrieve customer reviews and related feedback information.

**Destination Table:** `feedback_analysis`

Stores the AI-generated analysis and business-rule results.

The workflow uses `customer_feedback_id` for duplicate checking to reduce repeated database entries.

## 7. Workflow Export

The following JSON file contains the exported n8n workflow:

[Download FinalCustomerFeedback_Analysis.json](FinalCustomerFeedback_Analysis.json)

The workflow can be imported into another n8n instance for inspection and configuration.

## 8. Import and Configuration Instructions

1. Open your n8n instance.
2. Navigate to Workflows.
3. Select Import from File.
4. Upload `FinalCustomerFeedback_Analysis.json`.
5. Configure your OpenAI credentials.
6. Configure your Supabase credentials and verify the required tables.
7. Configure your Gmail credentials and notification recipient.
8. Verify the webhook URL and path.
9. Test the workflow using sample feedback records before activation.

**Important:** Credentials, API keys, database connections, webhook URLs and environment-specific settings must be configured in your own n8n instance. Never publish private credentials in the repository.

## 9. Related Project Documentation

- [Customer Feedback Analysis – Business Use Case](../../04-Use-Cases/Customer-Feedback-Analysis/README.md)
- [All n8n Workflow Exports](../README.md)

---

**Project:** APEXECOM AI E-Commerce Co-Pilot  
**Module:** Customer Feedback Analysis & Intelligent Escalation  
**Automation Platform:** n8n  
**AI Model:** OpenAI GPT-5 mini  
**Database:** Supabase  
**Notification:** Gmail
