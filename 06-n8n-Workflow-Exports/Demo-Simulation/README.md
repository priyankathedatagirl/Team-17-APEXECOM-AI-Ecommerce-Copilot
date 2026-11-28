# Demo Simulation – AI Opportunity Discovery

## 1. Overview

The Demo Simulation is a prospect-facing feature of the APEX E-Commerce AI Copilot.

It allows prospective customers to experience how AI can analyse business data and identify potential AI and automation opportunities.

Unlike the main vendor dashboard, this simulation operates independently and uses sample business data to demonstrate the opportunity discovery process.

A prospective customer does not need a full subscription or vendor account to experience the simulation.

The workflow is orchestrated through n8n and uses a Groq Chat Model to analyse the sample business data and generate realistic business opportunities.

## 2. Business Objective

The objective of the Demo Simulation is to demonstrate the value of AI-powered business analysis to prospective customers before they commit to using the platform.

It helps prospects understand how APEXECOM can:

- Analyse business information.
- Identify potential operational inefficiencies.
- Discover areas where AI and automation may help.
- Generate relevant business opportunities.
- Present AI-generated insights through a simulated interface.

## 3. User Journey

The Demo Simulation follows this process:

### Step 1: Submit the Enquiry Form

A prospective customer visits the APEX website and submits the Enquiry Form.

### Step 2: Receive the Welcome Email

After submitting the form, the prospect receives an automated welcome email containing a unique link to the Demo Simulation.

### Step 3: Open the Demo Simulation

The prospect clicks the link in the email and is redirected to a simulated web environment.

### Step 4: Experience AI Opportunity Discovery

The simulation analyses sample business data and generates realistic opportunities where AI and automation could improve business operations.

### Step 5: View the Results

The generated opportunities are returned to the simulation interface so the prospect can explore the potential value of AI-powered automation.

## 4. n8n Workflow Architecture

The Demo Simulation workflow acts as the intelligence engine that discovers where AI can be applied to a business.

### Step 1: Webhook Trigger

A webhook is activated when the prospect clicks the unique simulation link received in the welcome email.

This initiates the simulation workflow.

### Step 2: Cache Lookup – Performance Optimization

The workflow checks whether the prospect has already run the simulation.

A Cache Lookup node verifies whether previously generated results are available.

- If cached data exists, the workflow immediately returns the saved results through the **Respond Cached** node.
- This avoids unnecessary repeated AI processing.
- It helps reduce API costs and execution time.

### Step 3: Analyse Business Data

If no cached result is available, the workflow loads the configured **Test Scenario Data**.

The data is formatted and passed to the Groq Chat Model.

The AI analyses the sample business information and generates realistic business opportunities.

### Step 4: Prepare the AI Response

The AI-generated response is parsed and prepared into a summary suitable for the simulation interface.

### Step 5: Return and Remember the Results

The prepared summary is returned to the webhook so that the results can be displayed on the prospect's screen.

At the same time, the generated results are saved to the cache for future visits.

This helps avoid repeating the same AI analysis unnecessarily.

## 5. Workflow Processing Summary

| Stage | Processing | Purpose |
|---|---|---|
| 1 | Webhook Trigger | Starts the simulation when the prospect opens the unique link. |
| 2 | Cache Lookup | Checks whether previous simulation results are available. |
| 3 | Respond Cached | Returns saved results when available. |
| 4 | Load Test Scenario Data | Retrieves sample business data when no cache exists. |
| 5 | Groq Chat Model | Analyses the sample data and identifies opportunities. |
| 6 | Prepare AI Output | Formats the generated opportunities into a summary. |
| 7 | Return Response | Sends the results back to the simulation interface. |
| 8 | Save Cache | Stores results for future visits. |

## 6. Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration and automation. |
| Groq Chat Model | AI-powered analysis of sample business data. |
| Webhook | Connects the simulation interface with the backend workflow. |
| Cache Lookup | Checks for previously generated simulation results. |
| Test Scenario Data | Provides sample business information for the demonstration. |
| Lovable / APEX website | Provides the enquiry form and simulated user interface, as configured. |

## 7. Business Value

The Demo Simulation provides several benefits:

- **Product Experience:** Allows prospective customers to experience the APEXECOM platform before subscribing.
- **Opportunity Discovery:** Demonstrates how AI can identify potential automation opportunities.
- **Reduced Entry Barrier:** Does not require a full subscription or vendor account setup.
- **Cost Optimization:** Uses caching to avoid repeated AI processing when saved results are available.
- **Faster Demonstration:** Returns cached results when available, reducing repeated processing time.
- **Customer Engagement:** Connects the enquiry form and welcome email with an interactive product demonstration.

## 8. Relationship with the Main AI Analyser

The Demo Simulation and Main AI Analyser are related but separate workflows.

| Main AI Analyser | Demo Simulation |
|---|---|
| Designed for the main vendor dashboard. | Designed for prospective customers. |
| Retrieves business data from five Supabase sources. | Uses configured Test Scenario Data. |
| Uses Gemini AI. | Uses Groq Chat Model. |
| Identifies opportunities from available business datasets. | Demonstrates opportunity discovery using sample data. |
| Prepares results for the central dashboard. | Returns results to the simulation interface and saves them in cache. |

The Main AI Analyser supports business data analysis for the vendor dashboard, while the Demo Simulation demonstrates the platform's opportunity discovery capabilities to prospective customers.

## 9. Workflow Evidence

The following evidence should be maintained in this folder:

- Demo Simulation n8n workflow screenshot.
- Demo Simulation JSON export.
- Screenshots of the simulation interface.
- Relevant workflow execution screenshots, where available.

The Demo Simulation workflow diagram is included in the supplied document, *Apex Copilot – CQ & Demo Simulation*, on page 3.

## 10. Implementation Notes

This documentation follows the supplied APEX Copilot use-case document.

The documented workflow includes a webhook trigger, cache lookup, cached response handling, sample data processing, Groq AI analysis, response preparation, and cache storage.

The exact node-level configuration, AI prompt, cache storage implementation, and response schema have not been fully specified in the supplied document. These details can be added after reviewing the actual n8n JSON export.

## Conclusion

The Demo Simulation provides prospective customers with a practical introduction to the APEXECOM AI E-Commerce Copilot.

By combining an enquiry form, automated welcome email, sample business data, AI-powered opportunity discovery, and caching, it demonstrates how the platform can help businesses discover potential areas for AI and automation before adopting the full solution.

