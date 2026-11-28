# System Architecture

## 1. Architecture Overview

APEXECOM follows an integrated architecture in which the frontend application, database, AI services, and workflow automation work together to support e-commerce business operations.

The architecture connects vendor-facing interfaces with backend services and automation workflows.

## 2. High-Level Architecture

### Layer 1: User Interface

**Technology: Lovable**

- Main APEXECOM website.
- Vendor Gateway.
- Simulation Mode.
- Team and use-case dashboards.

### Layer 2: Workflow Automation

**Technology: n8n**

- Receives data through configured triggers and webhooks.
- Processes business information.
- Executes the relevant automation workflows.
- Connects with AI services and external applications.

### Layer 3: AI Intelligence

**Technology: OpenAI**

- Analyses customer feedback.
- Identifies sentiment and issue categories.
- Extracts key issues.
- Supports severity assessment and escalation decisions.

### Layer 4: Database

**Technology: Supabase**

- Stores relevant application and workflow data.
- Supports data retrieval for connected dashboards.
- Maintains structured records for business use cases.

### Layer 5: Integrations and Notifications

- **Gmail:** Email notifications and escalation alerts.
- **Notion:** Documentation and tracking.
- **Google Sheets:** Data preparation and spreadsheet-based inputs where configured.

## 3. Architecture Flow

1. A vendor interacts with the APEXECOM application.
2. Business information is submitted through the relevant interface.
3. Configured webhooks or triggers send information to n8n.
4. n8n processes the information using the relevant workflow.
5. OpenAI supports AI-based analysis where required.
6. Processed information is stored in Supabase or the configured data source.
7. Gmail notifications are triggered when configured conditions are met.
8. Relevant information is presented through connected dashboards.

## 4. Design Considerations

- Modular workflows for the four business use cases.
- Integration between frontend and backend services.
- Structured data storage.
- Human review for cases requiring additional attention.
- Separation of application interfaces and automation workflows.
- Secure handling of credentials and business data.

## 5. Architecture Scope

This document describes the high-level architecture of the project. Individual workflow configurations and implementation details are maintained in their respective repository folders.

