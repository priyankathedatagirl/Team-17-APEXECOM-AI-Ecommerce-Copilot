# Customer Query Automation

## 1. Overview

Customer Query Automation is one of the four core business automation modules of the APEXECOM AI E-Commerce Copilot.

The purpose of this workflow is to help e-commerce businesses manage incoming customer enquiries, understand customer intent, retrieve relevant information, and route queries appropriately.

Common customer enquiries include order tracking, delivery status, cancellation requests, refund enquiries, and other customer support questions.

The workflow uses n8n to coordinate data retrieval, AI-based query classification, automated responses, database updates, and escalation notifications.

## 2. Business Problem

E-commerce businesses receive large numbers of customer enquiries every day.

Support teams often spend considerable time answering repetitive questions, especially those related to order tracking and delivery updates.

More complex or sensitive enquiries, such as cancellations, refunds, and complaints from angry customers, require additional attention from a manager.

Manually reviewing and routing every enquiry can increase response time and create additional workload for customer support teams.

## 3. Objectives

- Receive incoming customer enquiries through a webhook.
- Retrieve relevant customer and shipping information from Supabase.
- Classify customer intent using AI.
- Handle routine enquiries through automated responses where verified information is available.
- Identify sensitive or high-priority enquiries.
- Escalate cases requiring human assistance.
- Update ticket status and maintain a tracking record.
- Provide visibility into customer queries through the dashboard.

## 4. Workflow Architecture – n8n

### Step 1: Webhook Trigger

A webhook receives the incoming customer query and starts the workflow.

The incoming query acts as the input for the automation process.

### Step 2: Retrieve Customer Records

The workflow queries Supabase to retrieve relevant customer records and shipping details.

This allows the AI processing stage to use available business information rather than relying only on the customer's message.

### Step 3: AI Classification and Routing

The customer query is passed to a Groq Chat Model through a Basic LLM Chain.

The AI analyses the customer's intent and determines the appropriate status and handling route.

Examples include:

- Routine order tracking enquiry.
- Delivery-related question.
- Cancellation request.
- Refund enquiry.
- Complex or sensitive customer complaint.

### Step 4: Automated Actions

Based on the classification and routing result, the workflow:

- Updates the ticket status in Supabase.
- Sends an automated response to the customer.
- Notifies the manager through email when escalation is required.
- Logs the final status into a tracking Google Sheet.

## 5. Dashboard Experience

The Customer Query module provides business owners with a centralized view of incoming customer enquiries.

The dashboard supports:

- Monitoring incoming customer tickets.
- Viewing AI classification results.
- Identifying routine enquiries and complex escalations.
- Reviewing automated responses sent to customers.
- Viewing high-priority cases in a **Needs Attention** queue.
- Reviewing escalated tickets and taking appropriate action.
- Marking escalated tickets as resolved after the manager has handled them.

This provides visibility into the customer support process and helps managers monitor unresolved enquiries.

## 6. Human-in-the-Loop Escalation

Not every customer enquiry should be handled automatically.

High-priority or sensitive cases, including cancellation requests, refund enquiries, and angry customers, are flagged for manual manager review.

The manager can review the ticket, take the appropriate action, and mark it as resolved in the dashboard.

The workflow must not invent order status or perform consequential actions without appropriate authorization.

## 7. Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration. |
| Supabase | Customer records, shipping details, and ticket status. |
| Groq Chat Model | AI-powered customer intent classification. |
| Gmail | Manager escalation notifications. |
| Google Sheets | Tracking final ticket status. |
| Lovable | Customer query dashboard and management interface. |

## 8. Expected Business Value

- Reduces repetitive manual customer support work.
- Helps customers receive responses to routine enquiries faster.
- Improves visibility into unresolved customer tickets.
- Helps managers identify sensitive cases requiring attention.
- Creates a more structured customer query handling process.
- Maintains a record of ticket status and escalation activity.

## 9. Workflow Evidence

Add the following project evidence to this folder:

- Customer Query Automation n8n workflow screenshot.
- Customer Query Automation JSON export.
- Dashboard screenshots showing query classification and ticket management.
- Execution screenshots showing successful processing and escalation, where available.

## 10. Implementation Notes

The workflow documentation is based on the supplied APEX AI Copilot Detailed Use Case Workflows document.

The documented workflow uses a webhook, Supabase record retrieval, Groq AI classification, automated customer replies, manager email notifications, and Google Sheets tracking.

Detailed node configurations, prompts, and exact input/output schemas can be added alongside the actual workflow export.

## Conclusion

Customer Query Automation helps e-commerce businesses manage customer enquiries through AI-powered classification, automated responses, and human-assisted escalation.

It combines automation with manager oversight to make customer support more organized and efficient.

---
## Dashboard Screenshots

The Customer Queries dashboard provides a consolidated view of customer enquiries and their processing status. It helps businesses monitor customer requests, track query handling and view the results of automated query processing.

### Customer Queries Dashboard – Overview

![Customer Queries Dashboard Overview](../../07-Screenshots-and-Testing/Customer-Query%20Dashboard-1.png)

*Fig 2. Customer Queries Dashboard – Overview of customer enquiry records and query status*

### Customer Queries Dashboard – Detailed View

![Customer Queries Dashboard Detailed View](../../07-Screenshots-and-Testing/Customer-Query%20Dashboard-2.png)

*Fig 3. Customer Queries Dashboard – Detailed view of query management and processing*

### Workflow JSON Export

[Download Customer Query Automation JSON](../../06-n8n-Workflow-Exports/Customer-Queries/Customer-Query-Automation.json)





