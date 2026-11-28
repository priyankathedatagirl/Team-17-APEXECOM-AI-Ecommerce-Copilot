# APEXECOM – End-to-End Vendor Journey

## 1. Overview

The APEXECOM vendor journey demonstrates how a small e-commerce business can enter the platform, submit an enquiry, receive communication, and explore the available automation demonstration.

The journey connects the vendor-facing application experience with workflow automation and communication services.

## 2. Vendor Journey – Step by Step

### Step 1 – Visit the APEXECOM Website

The vendor visits the main APEXECOM website to understand the project and its AI-powered e-commerce automation concept.

Website: https://apex-ecom-copilot.lovable.app

### Step 2 – Submit a Business Enquiry

The vendor accesses the enquiry form and submits the relevant business information.

### Step 3 – Enquiry Processing Through n8n

The submitted enquiry is received and processed through the configured n8n workflow.

### Step 4 – Enquiry Tracking Through Notion

The workflow sends relevant enquiry information to Notion for tracking and documentation.

### Step 5 – Email Communication Through Gmail

Gmail is used to send the configured acknowledgement and notification messages.

### Step 6 – Explore Simulation Mode

The acknowledgement email provides access to the Simulation Mode experience.

Simulation Mode uses sample-store data and is intended for demonstration. It does not trigger live business workflows for real vendors.

Simulation: https://apexecom-demo.vercel.app/

### Step 7 – Explore the Vendor Gateway

The vendor can access the Vendor Gateway to explore its available interface and onboarding experience.

Vendor Gateway: https://apex-vendor-copilot-gateway.lovable.app

## 3. Vendor Journey Flow

Vendor
→ APEXECOM Website
→ Enquiry Form
→ n8n Workflow
→ Notion Tracking and Gmail Notification
→ Simulation Mode
→ Vendor Gateway

## 4. Business Value

The vendor journey demonstrates:

- A structured entry point for business enquiries.
- Automated processing of submitted information.
- Centralised enquiry tracking through the configured Notion integration.
- Email communication and acknowledgement.
- Access to a controlled automation demonstration.
- A connected experience across multiple application components.

## 5. Technology Used

| Technology | Purpose |
|---|---|
| Lovable | Website and Vendor Gateway interfaces |
| n8n | Enquiry workflow automation |
| Notion | Enquiry tracking |
| Gmail | Email acknowledgement and notifications |
| Vercel | Simulation Mode deployment |

## 6. Demonstration Scope and Limitations

The Simulation Mode operates using sample-store data.

The Vendor Gateway demonstrates the vendor-facing experience, but it should not be represented as a fully deployed live vendor-specific automation environment unless that functionality has been independently verified.

## 7. Supporting Evidence

Screenshots of the following stages will be maintained in:

`07-Screenshots-and-Testing/Website-and-Vendor-Journey/`

- Main website.
- Enquiry form.
- Enquiry submission.
- Gmail acknowledgement.
- Vendor Gateway.
- Simulation Mode.
- Relevant n8n execution evidence.
