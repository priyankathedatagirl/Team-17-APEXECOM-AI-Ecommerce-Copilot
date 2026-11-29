# Inventory Management – Inventory Intelligence & Replenishment Automation

## 1. Overview

Inventory Management is one of the four core business automation modules of the APEXECOM AI E-Commerce Co-Pilot.

The Inventory Intelligence solution helps e-commerce businesses monitor stock availability, identify products at risk of running out, receive automated low-stock alerts, and manage replenishment recommendations.

The solution combines Supabase, n8n, AI-assisted stockout analysis, Gmail notifications, and a Lovable dashboard to provide a centralized inventory monitoring and decision-making experience.

It consists of three major automation workflows:

1. Low Stock Alerts
2. Stockout Risk Detection
3. Replenishment & Procurement Approval

Together, these workflows help the Operations Manager identify inventory problems, prioritize products requiring attention, and review replenishment decisions while retaining human control over procurement approvals.

## 2. Business Problem

E-commerce businesses manage multiple products with changing stock quantities, sales velocities, reorder levels, and supplier lead times.

Manually monitoring inventory can make it difficult for operations teams to identify products approaching stockout conditions and determine when replenishment should be considered.

Delayed identification of low stock can lead to product unavailability and potential lost sales.

Businesses also need a reliable way to review replenishment recommendations before procurement decisions are approved.

The Inventory Intelligence solution addresses these challenges through automated stock monitoring, risk classification, notifications, and human-controlled procurement approval.

## 3. Objectives

- Monitor inventory quantities against configured reorder levels.
- Identify products requiring replenishment.
- Prevent repeated duplicate low-stock alerts.
- Calculate estimated days of stock remaining using sales velocity.
- Classify products according to stockout risk.
- Use AI to explain potential stockout risks.
- Notify the Operations Manager through Gmail.
- Display inventory information and recommendations through a centralized dashboard.
- Allow managers to review and approve replenishment requests.
- Keep procurement decisions under human control.

## 4. Data Integration – Supabase

Supabase acts as the central data storage and retrieval layer for the Inventory Intelligence solution.

The supplied implementation uses a sample dataset containing 20 inventory records across five products.

The data supports inventory monitoring and replenishment decisions.

The inventory solution also uses information relating to:

- Inventory records
- Sales history
- Supplier information
- Low-stock alert records
- Reorder levels and quantities
- Supplier lead times

These data points support stock monitoring, stockout-risk calculations, and replenishment recommendations.

## 5. Workflow 1 – Low Stock Alerts

### Purpose

The Low Stock Alerts workflow identifies products whose current stock quantity has reached or fallen below their configured reorder level.

It automatically records the alerts and sends a consolidated notification to the Operations Manager.

### Workflow Flow

**Supabase → Stock Validation → Deduplication → Save Alerts → Gmail**

### Step-by-Step Execution

**Step 1: Retrieve Inventory Data**

The workflow retrieves inventory records from Supabase.

**Step 2: Stock Validation**

The current stock quantity of each product is compared against its configured reorder level.

Products whose stock is at or below the reorder level are identified.

**Step 3: Deduplication**

The workflow handles duplicate alerts so that repeated processing does not unnecessarily create duplicate alert records.

**Step 4: Save Alerts**

The identified low-stock alerts are stored in Supabase for tracking and dashboard visibility.

**Step 5: Gmail Notification**

A consolidated low-stock alert notification is sent to the Operations Manager through Gmail.

### Expected Output

- List of products requiring replenishment attention.
- Low-stock alert records stored in Supabase.
- Consolidated email notification for the Operations Manager.

### Business Value

- Reduces manual inventory checking.
- Helps identify products requiring replenishment.
- Improves visibility into low-stock conditions.
- Avoids unnecessary duplicate alert records.
- Helps operations teams respond to stock shortages earlier.

## 6. Workflow 2 – Stockout Risk Detection

### Purpose

Low stock alerts identify products that have reached their reorder levels. Stockout Risk Detection goes further by considering sales velocity and estimating how many days the available stock may last.

This workflow combines inventory information and sales history to identify products that may run out of stock.

It also uses AI to generate explanations of potential stockout risks.

### Workflow Flow

**Inventory + Sales History → Stock Coverage Calculation → Risk Classification → AI Analysis → Gmail**

### Step-by-Step Execution

**Step 1: Retrieve Inventory and Sales History**

The workflow uses inventory quantities and sales history to understand current stock availability and product demand.

**Step 2: Calculate Average Daily Sales**

Sales history is used to calculate average daily sales for the products.

**Step 3: Calculate Stock Coverage**

The workflow calculates estimated days of stock remaining using current stock and sales velocity.

The general calculation is:

Estimated Stock Coverage = Current Stock Quantity / Average Daily Sales

**Step 4: Risk Classification**

Products are classified into risk categories according to their estimated stock coverage.

| Risk Category | Estimated Days of Stock Remaining |
|---|---|
| Critical | Less than 3 days |
| High Risk | 3–7 days |
| Medium Risk | 7–15 days |

These categories help the Operations Manager identify products requiring different levels of attention.

**Step 5: AI-Assisted Risk Analysis**

An AI model generates explanations of potential stockout risks based on the available inventory and sales information.

The AI analysis helps communicate why a product may require attention.

**Step 6: Gmail Notification**

The resulting stockout-risk report is emailed to the Operations Manager.

### Expected Output

- Calculated average daily sales.
- Estimated days of stock remaining.
- Stockout-risk classification.
- AI-generated explanations of potential stockout risks.
- Email report for the Operations Manager.

### Business Value

- Helps anticipate potential stockouts.
- Supports prioritization of high-risk products.
- Combines inventory quantities with sales trends.
- Provides explanations alongside numerical risk classifications.
- Helps operations teams make more informed replenishment decisions.

## 7. Workflow 3 – Replenishment & Procurement Approval

### Purpose

The Replenishment & Procurement Approval workflow connects the inventory dashboard with the n8n procurement process.

It allows the Operations Manager to review replenishment recommendations and initiate an approval request directly from the Lovable dashboard.

The workflow maintains human control over procurement decisions.

### Workflow Flow

**Lovable Approve Button → n8n Webhook → Approval Processing → Procurement Workflow**

### Step-by-Step Execution

**Step 1: Review Replenishment Recommendations**

The manager reviews the available product and replenishment information through the Lovable Inventory Intelligence Dashboard.

The information includes:

- Current stock.
- Reorder levels.
- Sales velocity.
- Recommended reorder quantities.
- Supplier lead times.
- Supplier details.

**Step 2: Manager Approval**

After reviewing the recommendation, the manager can click the Approve button.

**Step 3: Lovable Webhook Integration**

Lovable sends the product details and reorder information to an n8n webhook.

**Step 4: Approval Processing**

The n8n workflow receives and processes the approval request.

**Step 5: Procurement Workflow**

The approval request triggers the configured procurement workflow.

The manager remains responsible for the approval decision.

### Expected Output

- Replenishment recommendations available for review.
- Product and reorder details submitted through the approval action.
- Approval request processed by n8n.
- Procurement workflow initiated following the configured approval process.

### Business Value

- Creates a structured replenishment review process.
- Connects dashboard decisions with backend automation.
- Reduces manual coordination between inventory monitoring and procurement.
- Keeps human approval within the procurement process.
- Improves operational visibility and control.

## 8. Lovable Inventory Intelligence Dashboard

The Lovable dashboard provides a consolidated interface for inventory monitoring and decision-making.

It brings together inventory information, low-stock alerts, stockout risks, and replenishment recommendations.

### 8.1 Inventory Overview

The Inventory Overview section provides:

- Inventory KPI cards.
- Inventory health.
- Stock-risk distribution.
- Stock-versus-reorder-level comparisons.
- Top-selling products.

This gives the Operations Manager a high-level view of inventory conditions.

### 8.2 Low Stock Alerts

The Low Stock Alerts section displays products requiring replenishment.

Alert information is sourced from Supabase.

This helps managers monitor products that have reached or fallen below their configured reorder levels.

### 8.3 Stockout Risk

The Stockout Risk section highlights products requiring attention based on estimated stock coverage and risk classification.

Detailed dashboard results depend on the stockout analysis being connected to a suitable data source.

### 8.4 Replenishment Recommendations

This section displays:

- Suggested reorder quantities.
- Supplier details.
- Review Details action.
- Approve action.

Managers can review the recommendations and initiate the configured approval workflow.

### 8.5 Workflow Interaction

The dashboard approval actions connect to the n8n procurement workflow.

This allows the frontend and backend automation processes to work together while keeping the manager involved in procurement decisions.

## 9. End-to-End Inventory Intelligence Flow

The complete Inventory Intelligence solution follows this sequence:

1. Inventory, sales history, and supplier information are maintained in Supabase.
2. The Low Stock Alerts workflow retrieves inventory records.
3. Current stock is compared with configured reorder levels.
4. Duplicate alerts are handled and valid alerts are stored in Supabase.
5. Gmail sends consolidated low-stock notifications.
6. The Stockout Risk Detection workflow combines inventory and sales history.
7. Average daily sales and estimated stock coverage are calculated.
8. Products are classified into Critical, High Risk, and Medium Risk categories.
9. AI generates explanations of potential stockout risks.
10. A stockout-risk report is emailed to the Operations Manager.
11. The Lovable dashboard displays inventory information and replenishment recommendations.
12. The manager reviews the recommended replenishment details.
13. Clicking Approve sends the product and reorder details to an n8n webhook.
14. The procurement workflow processes the approval request.

## 10. Technology Stack

| Technology | Purpose |
|---|---|
| Supabase | Inventory, sales history, supplier information, and low-stock alert storage. |
| n8n | Workflow orchestration, stock validation, deduplication, risk calculations, notifications, and approval processing. |
| AI Model | AI-assisted explanations of potential stockout risks. |
| Gmail | Low-stock notifications and stockout-risk reports. |
| Lovable | Inventory dashboard, replenishment recommendations, and approval controls. |

## 11. Business Value and Key Differentiator

The Inventory Intelligence solution helps the Operations Manager:

- Identify low-stock products.
- Anticipate potential stockout risks.
- Prioritize replenishment activities.
- Review supplier and reorder information.
- Receive automated operational notifications.
- Manage procurement approval through a centralized dashboard.

### Key Differentiator

The main differentiator is the combination of:

1. Automated inventory monitoring.
2. AI-assisted stockout-risk analysis.
3. Human-controlled procurement approval.

Rather than simply notifying managers when stock becomes low, the solution also estimates stock coverage, explains potential risks, and connects replenishment recommendations to an approval process.

## 12. Workflow Evidence

The following evidence should be maintained in the Inventory Management project folders:

- Low Stock Alerts n8n workflow screenshot.
- Stockout Risk Detection n8n workflow screenshot.
- Replenishment & Procurement Approval n8n workflow screenshot.
- Corresponding n8n JSON exports.
- Inventory Intelligence dashboard screenshot.
- Low-stock alert email evidence.
- Stockout-risk report evidence.
- Approval workflow execution evidence.

## 13. Implementation Notes and Scope

This documentation is based on the supplied Inventory Details document.

The sample implementation described in the document uses 20 inventory records across five products.

The risk categories are based on estimated days of stock remaining:

- Critical: less than 3 days.
- High Risk: 3–7 days.
- Medium Risk: 7–15 days.

The document describes the dashboard sections and workflow interactions. Detailed n8n node configurations, exact calculation code, AI prompts, and database schemas should be documented using the actual workflow JSON exports.

Dashboard stockout-risk results require the analysis to be connected to a suitable data source.

The procurement approval process retains human control; an AI recommendation alone does not authorize a purchase.

## Conclusion

The APEXECOM Inventory Intelligence solution combines inventory monitoring, automated low-stock alerts, stockout-risk detection, AI-assisted explanations, and replenishment approval.

By integrating Supabase, n8n, Gmail, AI analysis, and the Lovable dashboard, it provides the Operations Manager with a more organized way to monitor inventory, anticipate stock risks, and review replenishment decisions.

Its central objective is to move inventory management from reactive stock monitoring towards proactive, data-driven inventory decision-making.

---

### Inventory Automation Workflow

![Inventory Automation Workflow](../../07-Screenshots-and-Testing/Screenshot%20-%20Inventory%20Workflow.png)

*Fig 1. n8n Orchestration for Inventory Management Automation*

### Procurement Approval Workflow

![Procurement Approval Workflow](../../07-Screenshots-and-Testing/Screenshot%20-%20Procument%20Approval%20button%20integration.png)

*Fig 2. Human-in-the-Loop Procurement Approval Workflow*

---

## Dashboard Screenshots

The Inventory Management dashboard provides a consolidated view of inventory health, stock availability, stockout risks and replenishment activities. It helps businesses monitor inventory levels and make informed stock management decisions.

### Inventory Dashboard – Overview

![Inventory Dashboard Overview](../../07-Screenshots-and-Testing/InventoryDashboard-1.png)

*Fig 3. Inventory Management Dashboard – Overview of inventory performance and stock status*

### Inventory Dashboard – Detailed View

![Inventory Dashboard Detailed View](../../07-Screenshots-and-Testing/Inventory%20Dashboard-2.png)

*Fig 4. Inventory Management Dashboard – Detailed inventory insights and monitoring*

## Workflow JSON Exports

The following n8n workflow exports are available for download:

1. [Download Low Stock Inventory Workflow JSON](../../06-n8n-Workflow-Exports/Inventory-Management/Inventory%20%E2%80%93%20LowStock_SB.json)
2. [Download Procurement Approval Workflow JSON](../../06-n8n-Workflow-Exports/Inventory-Management/Procurement%20Approval.json)
3. [Download Stockout Risk Detection Workflow JSON](../../06-n8n-Workflow-Exports/Inventory-Management/Stockout%20Risk_SB.json)

**Note:** Before executing an imported workflow, configure your own credentials, API connections, database access, and webhook URLs. Never share private credentials or API keys.
