# Customer Feedback Analysis & Intelligent Escalation

## 1. Overview

Customer Feedback Analysis is one of the four core business automation use cases developed as part of the **APEXECOM AI E-Commerce Co-Pilot**.

The solution helps e-commerce businesses understand customer feedback by using AI to analyse reviews, identify customer sentiment, classify issues, assess severity, and determine whether human intervention is required.

Instead of manually reviewing every customer review, the workflow processes feedback records, generates structured AI analysis, stores the results in Supabase, and sends email notifications when a complaint requires attention.

The analysed information is presented through the Customer Feedback Intelligence dashboard, allowing business owners and operations teams to monitor customer experience and identify recurring problems.

### Key capabilities

- AI-powered sentiment analysis.
- Automatic customer issue classification.
- Key issue extraction from review text.
- Low, medium, and high severity assessment.
- Duplicate feedback checking before database insertion.
- Automated storage of analysis results in Supabase.
- Conditional escalation through Gmail.
- Dashboard-based monitoring and review of analysed feedback.
- Human intervention for complaints requiring further attention.

---

## 2. Business Problem

E-commerce businesses receive customer feedback through product reviews, ratings, service comments, and complaints.

When feedback is collected in large quantities, manually reviewing each record can become time-consuming. Important complaints may not receive timely attention, and businesses may find it difficult to identify recurring customer problems.

Common challenges include:

1. **Manual review of feedback:** Employees must read individual reviews to understand customer experiences.
2. **Difficulty identifying sentiment:** Positive, neutral, and negative feedback may be mixed together.
3. **Unclassified complaints:** Businesses may not immediately know whether a complaint relates to product quality, delivery, payment, pricing, or customer service.
4. **Delayed escalation:** Serious complaints may require immediate attention from the operations or customer support team.
5. **Duplicate records:** Reprocessing the same feedback can create duplicate analysis entries.
6. **Limited visibility:** Business owners need a central dashboard to understand feedback trends and identify areas requiring improvement.

### Proposed solution

APEXECOM introduces an AI-assisted feedback analysis workflow that converts customer review text into structured business information.

The workflow combines AI analysis with deterministic business rules and human review. This allows routine feedback to be recorded automatically while complaints requiring attention are escalated.

---

## 3. Business Objectives

The primary objectives of this use case are:

- Reduce manual effort involved in reviewing customer feedback.
- Automatically identify customer sentiment.
- Categorise feedback into meaningful business issue types.
- Extract a concise summary of the main customer issue.
- Assess complaint severity.
- Identify feedback requiring human review.
- Avoid duplicate analysis records.
- Maintain analysed feedback in a structured database.
- Notify the relevant team about complaints requiring attention.
- Present feedback insights through a central dashboard.

---

## 4. Solution Architecture and Technology

The solution uses the following technologies:

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration and automation |
| OpenAI GPT-5 mini | AI-powered feedback analysis |
| Structured Output Parser | Enforces a structured AI response |
| JavaScript Code Node | Applies business rules and determines escalation |
| Supabase | Retrieves source feedback and stores analysis results |
| Gmail | Sends escalation notifications |
| Lovable | Provides the Customer Feedback Intelligence dashboard |

### High-level architecture

1. Customer feedback is stored in the Supabase `Feedback` table.
2. The n8n workflow is initiated through a webhook or manual trigger.
3. The workflow retrieves feedback records from Supabase.
4. A Limit node restricts processing to a maximum of 20 records per run.
5. OpenAI analyses each review.
6. The Structured Output Parser returns the required analysis fields.
7. JavaScript applies severity and escalation rules.
8. A duplicate-check process checks whether the feedback has already been analysed.
9. New analysis records are inserted into the Supabase `feedback_analysis` table.
10. An IF node checks whether escalation is required.
11. Gmail sends an alert for feedback requiring human attention.
12. The dashboard displays the analysed feedback and related insights.

---

## 5. n8n Workflow Design

### Workflow name

`CustomerFeedback_Analysis`

### Workflow entry points

The workflow supports two entry points:

**A. Webhook Trigger**

- Receives a POST request.
- Uses the configured webhook path `apex-feedback-analysis`.
- Allows the application or an external caller to initiate the workflow.

**B. Manual Trigger**

- Allows the workflow to be started manually from the n8n editor.
- Useful for controlled testing and running customer analysis.

Both entry points connect to the feedback retrieval process.

### Node-by-node explanation

#### 5.1 Webhook

**Node:** Webhook

**Purpose:** Provides an HTTP entry point for initiating customer feedback analysis.

- HTTP method: POST
- Webhook path: `apex-feedback-analysis`

The webhook enables an external application to trigger the workflow.

#### 5.2 Run Customer Analysis

**Node:** Manual Trigger

**Purpose:** Provides a manual execution option for testing and controlled processing.

The workflow can be started directly from the n8n editor without requiring an external request.

#### 5.3 Get Many Rows

**Node:** Supabase – Get Many Rows

**Purpose:** Retrieves source feedback records from the Supabase database.

- Source table: `Feedback`
- Operation: Get All

The retrieved records contain customer and review information used by the AI analysis process.

The workflow uses fields such as:

- Customer Feedback ID
- Order ID
- Product ID
- Product Name
- Rating
- Customer Sentiment
- Review Text
- Review Date

#### 5.4 Limit

**Node:** Limit

**Purpose:** Controls the number of feedback records processed during a single execution.

- Maximum records: 20

This limit helps keep execution volume controlled during testing and demonstration.

#### 5.5 Basic LLM Chain

**Node:** Basic LLM Chain

**Purpose:** Sends customer feedback details to the AI model for analysis.

The prompt instructs the AI to examine the actual review text and identify the customer's experience, complaint, issue, and potential business improvement area.

The AI is instructed to return four fields:

1. `sentiment`
2. `category`
3. `key_issue`
4. `severity`

The review text is treated as the primary evidence. The model is instructed not to invent facts or assume an industry from the product name.

#### 5.6 OpenAI Chat Model

**Node:** OpenAI Chat Model

**Model:** GPT-5 mini

**Purpose:** Performs the language-based analysis of customer reviews.

The model interprets the review text and generates structured feedback insights.

#### 5.7 Structured Output Parser

**Node:** Structured Output Parser

**Purpose:** Ensures that the AI response follows the expected structured format.

The expected output contains:

- Sentiment
- Category
- Key issue
- Severity

This makes the output suitable for downstream JavaScript processing and database storage.

#### 5.8 Code in JavaScript

**Node:** Code in JavaScript

**Purpose:** Applies deterministic business rules to the AI-generated analysis.

The node combines the AI output with the original feedback record.

It prepares the following fields:

- `customer_feedback_id`
- `product_id`
- `rating`
- `product_name`
- `review_text`
- `sentiment`
- `issue_category`
- `key_issue`
- `severity`
- `recommended_action`
- `escalation_required`
- `escalation_reason`
- `analysis_status`

**Important business rules implemented:**

- Positive feedback is generally treated as low severity.
- Negative feedback with a one-star rating is upgraded to high severity.
- High-severity feedback requires urgent human review.
- Medium-severity feedback is assigned to customer support for review.
- Low-severity negative feedback receives a recommended review action but does not automatically require escalation.
- Positive or neutral low-severity feedback can be recorded and monitored.

The node determines the final status:

- `Escalation Required`
- `Analysed by AI`

This separation of AI interpretation and JavaScript business rules helps keep the escalation decision consistent.

#### 5.9 duplicate-check

**Node:** Supabase – Get All

**Purpose:** Checks whether the current feedback ID already exists in the `feedback_analysis` table.

The node searches using:

`customer_feedback_id`

This helps prevent the same feedback from being inserted again during repeated workflow executions.

#### 5.10 Merge Analysis + Duplicate Check

**Node:** Merge

**Purpose:** Combines the AI analysis output with the duplicate-check result.

The merge configuration uses:

- Matching field: `customer_feedback_id`
- Join mode: Keep Non-Matches
- Output data: Input 1

This allows records without a matching existing analysis record to continue towards insertion.

#### 5.11 Insert New Feedback into Supabase

**Node:** Supabase – Create Row

**Purpose:** Saves the processed feedback analysis in the database.

**Destination table:** `feedback_analysis`

The workflow maps the following fields:

| Database field | Information stored |
|---|---|
| customer_feedback_id | Original feedback identifier |
| product_id | Product identifier |
| rating | Customer rating |
| sentiment | AI-determined sentiment |
| issue_category | Classified issue category |
| key_issue | Main issue summary |
| severity | Low, medium, or high |
| recommended_action | Suggested next action |
| escalation_required | Boolean escalation decision |
| escalation_reason | Reason for escalation |
| analysis_status | Final analysis status |

The stored analysis becomes available to the application dashboard.

#### 5.12 IF

**Node:** IF

**Condition:** `escalation_required` is true.

**Purpose:** Determines whether an email notification should be sent.

- True branch: Sends an escalation email.
- False branch: Does not send an escalation email.

#### 5.13 Send a Message

**Node:** Gmail

**Purpose:** Sends an automated customer complaint notification to the configured operations email inbox.

The email includes:

- Feedback ID
- AI severity assessment
- Sentiment
- Issue category
- Product or service name
- Product ID
- Customer rating
- Original customer review
- Identified customer issue
- AI-recommended action
- Reason for escalation

This gives the operations team the information needed to investigate the complaint.

---

## 6. AI Analysis and Classification Logic

The AI model analyses the actual customer review and classifies it using the following fields.

### 6.1 Sentiment classification

| Sentiment | Meaning |
|---|---|
| Positive | Customer expresses satisfaction or a favourable experience |
| Neutral | Feedback is unclear, mixed, or does not clearly express positive or negative sentiment |
| Negative | Customer expresses dissatisfaction or reports a problem |

### 6.2 Issue categories

The configured AI prompt supports the following categories:

| Category | Example issue |
|---|---|
| product_quality | Defective or damaged product |
| delivery | Late or unsuccessful delivery |
| customer_service | Staff behaviour or support experience |
| pricing | Pricing-related concerns |
| payment | Payment failure or transaction issue |
| returns_refunds | Return or refund problem |
| usability | Difficulty using a product or service |
| availability | Product or service availability |
| packaging | Packaging-related concern |
| booking | Booking-related issue |
| service_quality | Poor service experience |
| other | Feedback that does not fit the defined categories |

The category is selected based on the review text rather than assumptions about the business.

### 6.3 Severity assessment

| Severity | Interpretation | Workflow response |
|---|---|---|
| Low | Positive feedback or a minor issue | Record and monitor |
| Medium | Complaint requiring customer support review | Escalate for human review |
| High | Serious issue or high-priority complaint | Urgent human review |

**Additional JavaScript rule:** Negative feedback with a one-star rating is assigned high severity, even if the AI model returned a different severity.

### 6.4 Recommended actions

The workflow generates actions based on the final sentiment and severity.

Examples:

- Record feedback and monitor.
- Review complaint and identify corrective action.
- Assign to customer support for review.
- Urgent human review; contact customer as appropriate.

The recommended action is intended to guide the business team. It does not independently execute refunds, replacements, or other customer-impacting decisions.

---

## 7. Duplicate Prevention

Repeated execution of an analysis workflow can result in duplicate database records if existing feedback is not checked.

To reduce this risk, the workflow includes a duplicate-check process.

### How it works

1. AI analysis generates the customer feedback ID.
2. The duplicate-check node searches the `feedback_analysis` table.
3. The Merge node compares the analysis record and duplicate-check result using `customer_feedback_id`.
4. The configured Keep Non-Matches mode allows unmatched records to continue.
5. New records are sent to the Supabase insertion node.

This is designed to avoid unnecessary duplicate analysis records.

---

## 8. Dashboard – Customer Feedback Intelligence

The Customer Feedback Intelligence dashboard is developed using Lovable.

It provides a central view of analysed customer feedback, helping business owners understand customer sentiment and identify issues that need attention.

### 8.1 Dashboard summary cards

The demonstration dashboard displays the following sample metrics:

| Metric | Displayed value |
|---|---:|
| Total Feedback | 20 |
| Average Rating | 3.4 / 5 |
| Positive Sentiment | 45% |
| Negative Sentiment | 35% |
| Analysed by AI | 100% |

These figures represent the sample dashboard data shown in the project demonstration, not independently validated live-business results.

### 8.2 Feedback Volume

The feedback volume chart provides a visual representation of feedback records over time.

It helps users observe the volume and distribution of customer feedback.

### 8.3 Sentiment Split

The sentiment chart displays the distribution of:

- Positive feedback
- Neutral feedback
- Negative feedback

This gives the business team a quick understanding of overall customer sentiment.

### 8.4 Top Themes

The Top Themes section highlights frequently identified customer issue themes.

For example, the demonstration dashboard highlights Product Quality as a leading theme.

This helps the business identify areas that may require product or operational improvements.

### 8.5 Ratings by Product

The ratings-by-product visualisation helps compare customer ratings across products.

It can help identify products receiving comparatively weaker customer feedback.

### 8.6 Feedback Records Table

The feedback table displays individual analysed records.

The visible columns include:

- Feedback ID
- Product
- Sentiment
- Severity
- Issue
- Status
- View Details action

The status helps distinguish feedback handled by AI from feedback escalated for human review.

### 8.7 View Details Panel

Selecting View Details opens a panel with the analysis for an individual feedback record.

The panel can show:

- Feedback ID
- Product or service
- Severity
- Key issue
- Recommended action
- Reason for escalation, when applicable
- Escalation email information, when applicable

This allows the business team to inspect an individual customer issue without reviewing the complete database record.

---

## 9. Human-in-the-Loop Escalation

APEXECOM uses a human-in-the-loop approach for complaints that require additional attention.

AI helps identify and classify feedback, but the business team remains responsible for investigating serious customer issues and deciding the appropriate resolution.

### Escalation process

1. AI analyses the review.
2. The JavaScript node determines the final severity.
3. The workflow sets the `escalation_required` field.
4. The IF node checks the escalation condition.
5. If the condition is true, Gmail sends an alert.
6. The operations team reviews the customer feedback and recommended action.
7. The team takes the appropriate corrective action.

### Example: High-severity complaint

A customer reports that a product's print faded after its first wash.

The workflow can identify:

- Sentiment: Negative
- Category: product_quality
- Severity: High
- Key issue: Print faded after first wash
- Recommended action: Urgent human review; contact customer as appropriate
- Escalation status: Required

The operations team receives an email containing the original review and AI analysis.

### Example: Medium-severity complaint

A customer reports that a product's size is smaller than expected.

The workflow can identify:

- Sentiment: Negative
- Category: Other or the applicable configured category
- Severity: Medium
- Recommended action: Assign to customer support for review
- Escalation status: Required

The operations team can investigate the issue and consider improvements to product sizing information.

---

## 10. Project Evidence and Screenshots

The screenshots below document the workflow, dashboard, feedback records, AI resolution panel, escalation panel, and Gmail notification.

### 10.1 n8n Workflow

![Customer Feedback Analysis n8n Workflow](../../07-Screenshots-and-Testing/Customer-Feedback-Analysis/Customer-Feedback-Analysis-Workflow.png)

The workflow screenshot shows the main automation, including the triggers, Supabase retrieval, AI analysis, duplicate checking, database insertion, conditional escalation, and Gmail notification.

### 10.2 Customer Feedback Dashboard

![Customer Feedback Intelligence Dashboard](../../07-Screenshots-and-Testing/Customer-Feedback-Analysis/Customer-Feedback-Dashboard.png)

The dashboard screenshot shows summary metrics, feedback volume, sentiment split, top themes, and ratings by product.

### 10.3 Analysed Feedback Records

![Customer Feedback Records Table](../../07-Screenshots-and-Testing/Customer-Feedback-Analysis/Customer-Feedback-Records.png)

The records table displays feedback IDs, products, sentiment, severity, issue summaries, and processing status.

### 10.4 AI Resolution Details

![AI Resolution Details](../../07-Screenshots-and-Testing/Customer-Feedback-Analysis/AI-Resolution-Details.png)

This screenshot demonstrates the individual feedback details panel for a record handled by AI.

### 10.5 Escalated Feedback Details

![Escalated Customer Feedback](../../07-Screenshots-and-Testing/Customer-Feedback-Analysis/Escalated-Feedback-Details.png)

This screenshot demonstrates a high-severity feedback record, its recommended action, escalation reason, and the associated operations email information.

### 10.6 Gmail Escalation Notification

![Customer Feedback Escalation Email](../../07-Screenshots-and-Testing/Customer-Feedback-Analysis/Gmail-Escalation-Email.png)

The Gmail screenshot shows the notification generated by the workflow, including the original review, customer rating, AI-identified issue, recommended action, and escalation reason.

---

## 11. Workflow JSON Export

The n8n workflow export is maintained in the project repository.

**Workflow file:** `FinalCustomerFeedback_Analysis.json`

[Download Customer Feedback Analysis – n8n Workflow JSON](../../06-n8n-Workflow-Exports/Customer-Feedback%20Analysis/FinalCustomerFeedback_Analysis.json)

The JSON export can be imported into an n8n instance after configuring the required credentials and environment-specific settings.

Before importing or running it, configure the relevant OpenAI, Supabase, and Gmail connections.

---

## 12. Testing and Demonstration

The project demonstration uses sample customer feedback records to show the workflow's analysis and escalation behaviour.

The demonstrated functionality includes:

| Test area | Expected behaviour |
|---|---|
| Feedback retrieval | Retrieves source records from Supabase |
| Processing limit | Processes a maximum of 20 records per run |
| Sentiment analysis | Classifies feedback as positive, neutral, or negative |
| Issue classification | Identifies the applicable issue category |
| Key issue extraction | Produces a concise summary of the review |
| Severity assessment | Assigns low, medium, or high severity |
| One-star negative review | JavaScript rule upgrades severity to high |
| Duplicate checking | Checks for an existing analysis record |
| Database insertion | Stores new analysis in Supabase |
| Escalation condition | Checks whether human review is required |
| Gmail notification | Sends an email for escalated feedback |
| Dashboard visibility | Displays analysed feedback and status |

---

## 13. Business Value

The Customer Feedback Analysis solution demonstrates how AI and workflow automation can support customer experience management.

### Operational benefits

- Reduces the need to manually read and classify every review.
- Organises customer feedback into structured categories.
- Makes high-priority complaints easier to identify.
- Provides a consistent escalation process.
- Reduces duplicate analysis through feedback ID checking.
- Makes analysed feedback accessible through a central dashboard.

### Business insights

The dashboard can help business owners identify:

- Products receiving negative feedback.
- Repeated quality-related complaints.
- Delivery and service-related concerns.
- Changes in customer sentiment.
- Feedback requiring human attention.

These insights can support better decisions about product quality, customer support, and operational improvements.

---

## 14. Scope and Limitations

The documented implementation demonstrates AI-assisted feedback classification, database storage, dashboard visibility, and email escalation.

The following boundaries should be understood:

1. The workflow processes up to 20 records per run according to the configured Limit node.
2. AI classification depends on the review text and the configured prompt.
3. The JavaScript node applies additional severity and escalation rules.
4. Escalation emails notify the configured operations inbox; they do not automatically resolve customer complaints.
5. Human review remains necessary for escalated issues.
6. The dashboard metrics shown are based on the demonstration data.
7. The sample workflow requires valid credentials and environment configuration before it can be run in another n8n instance.

---

## 15. Conclusion

The APEXECOM Customer Feedback Analysis use case demonstrates how AI can transform unstructured customer reviews into actionable business information.

By combining OpenAI-based sentiment and issue analysis, JavaScript business rules, Supabase storage, duplicate checking, Gmail notifications, and a Lovable dashboard, the solution provides a structured approach to understanding customer feedback.

The most important feature is the combination of automation and human oversight: routine feedback can be analysed and recorded, while medium- and high-severity complaints are brought to the attention of the operations team.

This helps businesses move from manually reading individual reviews towards a more organised, insight-driven customer feedback process.

---

**Project:** APEXECOM AI E-Commerce Co-Pilot  
**Use Case:** Customer Feedback Analysis & Intelligent Escalation  
**Automation Platform:** n8n  
**AI Model:** OpenAI GPT-5 mini  
**Database:** Supabase  
**Notification:** Gmail  
**Dashboard:** Lovable
