# Customer Feedback and Complaints Analysis

## 1. Overview

This use case demonstrates how AI-powered analysis and workflow automation can help e-commerce businesses understand customer feedback, identify recurring issues, and escalate complaints requiring human attention.

**Team Responsibility:** Priyanka Taklikar

## 2. Business Problem

E-commerce businesses receive customer reviews and complaints across different channels. Manually analysing large volumes of feedback makes it difficult to identify customer sentiment, recurring issues, and serious complaints that need immediate attention.

## 3. Proposed Solution

APEXECOM uses an OpenAI-powered n8n workflow to analyse customer feedback, classify sentiment, identify issue categories, extract key issues, assess severity, and flag selected records for escalation.

## 4. Workflow Approach

1. Receive customer feedback data.
2. Trigger the n8n analysis workflow.
3. Process feedback records.
4. Use OpenAI to analyse customer sentiment.
5. Classify feedback into relevant issue categories.
6. Extract key issues and assess severity.
7. Identify records requiring escalation.
8. Send Gmail notifications for configured escalation conditions.
9. Store analysed results in the connected database.
10. Display relevant insights through the feedback dashboard.

## 5. Key AI Capabilities

- Sentiment analysis.
- Issue classification.
- Key issue extraction.
- Severity assessment.
- Conditional complaint escalation.
- Human review notification.

## 6. Expected Benefits

- Faster understanding of customer sentiment.
- Better identification of recurring complaints.
- Improved visibility into customer issues.
- Prioritisation of serious complaints.
- Reduced manual feedback analysis.

## 7. Technology Used

- n8n – Workflow automation.
- OpenAI – AI-powered feedback analysis.
- Supabase – Database storage.
- Gmail – Escalation notifications.
- Lovable – Feedback dashboard and application interface.
- Google Sheets – Feedback data input where configured.

## 8. Project Evidence

Screenshots and testing evidence are maintained in `07-Screenshots-and-Testing/Customer-Feedback-Analysis/`.

Workflow exports are maintained in `06-n8n-Workflow-Exports/Customer-Feedback-Analysis/`.

