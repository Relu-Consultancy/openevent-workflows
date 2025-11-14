# **Statement of Work (SOW) – Workflow 2: Personalized Cold Email Generation**

## **1. Project Overview**

Workflow 2 will automatically generate personalized cold emails for each enriched lead produced by Workflow 1. The system will use an AI model to craft tailored outreach messages based on lead data (industry, services, location, pain points, and online presence). Emails will be formatted, stored, and then pushed to the email sending workflow (Workflow 3).

---

## **2. Objectives**

* Generate high-quality, personalized cold emails for each lead.
* Use AI to adapt tone, structure, and personalization using available lead data.
* Store generated email drafts in a structured format.
* Ensure emails are ready for automated delivery through n8n or a connected email system.

---

## **3. Inputs**

* Lead list from Workflow 1, containing:

  * Business name
  * Contact person (if available)
  * Email address
  * Business category
  * Location
  * Website/social media links
  * Notes/enrichment data (followers, ratings, description, etc.)

* Branding & messaging requirements from Openevent:

  * Value proposition
  * Product features
  * Target verticals (wedding planners, corporate event managers, etc.)
  * Call-to-action (CTA)

* Optional client-supplied materials:

  * Email templates
  * Tone & style guidelines
  * Approved messaging phrases

---

## **4. Workflow Description**

### **Step 1: Trigger**

* Workflow is triggered automatically after new leads are enriched in Workflow 1 OR manually on demand.

### **Step 2: Lead Data Preparation**

* Extract relevant fields from each lead
* Sanitize and clean data (name formatting, missing fields, etc.)
* Determine lead type and best messaging angle (e.g., event organizer, venue, planner)

### **Step 3: Prompt Construction**

* Build a structured AI prompt containing:

  * Lead details
  * Openevent’s value proposition
  * Selected tone/style
  * CTA
  * Custom personalization (IG stats, ratings, service description, etc.)

### **Step 4: AI Email Generation**

* AI model generates:

  * Subject line
  * First-line personalization
  * Body copy
  * CTA
  * Short alternative versions (optional)

### **Step 5: Quality Validation**

* Remove placeholders
* Check for missing variables
* Ensure email length & tone is consistent
* Ensure no spam-trigger words if possible

### **Step 6: Output Formatting**

* Final email is formatted as:

  * Subject
  * Body
  * Personalization score (optional)
  * Lead ID

### **Step 7: Storage**

* Save results to:

  * Google Sheets
  * Airtable
  * CRM
  * n8n Data Store

### **Step 8: Handoff to Workflow 3**

* Send clean email drafts to the "Email Sending Workflow" as JSON or record updates.

---

## **5. Deliverables**

* Fully automated AI-powered email generation workflow in n8n
* Reusable prompt templates for each lead category
* Auto-formatted email drafts ready for delivery
* Storage system for drafts with versioning
* Logging & error-handling setup
* Optional: multi-version email generation (A/B templates)

---

## **6. Out of Scope**

* Email sending system (covered in Workflow 3)
* Email deliverability optimization (SPF/DKIM, warmups)
* Manual copywriting not automated by the workflow

---

## **7. Assumptions**

* Lead data provided by Workflow 1 will be reliable and complete enough for personalization
* Client will provide Openevent brand messaging, value props, and tone guidelines
* AI credits/keys will be supplied by the client

---

## **8. Technical Stack**

* n8n
* OpenAI GPT (or Llama/Claude based on request)
* Google Sheets / Airtable / CRM
* Python micro-scripts (optional but not mandatory)




Here are the **concise clarification questions** for **Workflow 2: Personalized Cold Email Generation**.

---

# **Concise Clarification Questions — Workflow 2 (Cold Email Generation)**

### **1. Email Goals & Positioning**

* What is the primary CTA? (Book demo, reply, visit website, signup?)
* What value propositions should we highlight?
* Any specific industries to tailor messaging for?

### **2. Tone & Style**

* Preferred tone? (Professional, friendly, casual, direct, salesy?)
* Should emails be short, medium, or long?
* Do you want A/B variants for subject lines or full emails?

### **3. Personalization Rules**

* What level of personalization is required?

  * Basic (name, category, city)
  * Medium (social stats, reviews)
  * Deep (website content, description)
* Any mandatory personalization elements?

### **4. Templates & Branding**

* Do you have existing email templates to follow?
* Any brand words or phrases that must/must not be used?

### **5. Lead Inputs**

* Which fields from Workflow 1 should be used for personalization?
* Should missing data be replaced with defaults or skipped?

### **6. Filters**

* Should emails be generated only for leads with email?
* Any categories to exclude from cold emails?


### **8. Volume & Frequency**

* How many emails generated per batch?
* Should the workflow run automatically after Workflow 1?

### **9. AI Model Preference**

* OpenAI GPT, Claude, Llama, or custom model?