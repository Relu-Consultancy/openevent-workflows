# **SOW – Workflow 1: Lead Scraper & Normalizer**

## **1. Purpose**

Workflow 1 automatically **scrapes**, **enriches**, **cleans**, and **stores** new leads into the Supabase database with `status = "new"`.
It runs on a schedule and prepares high-quality leads for the next workflows.

---

## **2. Scope of Work**

### **2.1 Scheduled Execution**

* Trigger: **Cron** (daily or every few hours; configurable).
* Batch size: **~50 leads per run** to ensure performance and cost control.

---

### **2.2 Lead Scraping**

The workflow collects event-venue leads from:

* Directory websites
* Country-specific venue portals
* Competitor review pages

**Minimum scraped fields:**

* company_name
* website
* type_of_venue
* country
* city
* source (directory name)

**Scraper requirements:**

* Handle pagination
* Output structured JSON
* Basic field validation (non-empty, correct format)

---

### **2.3 Lead Enrichment**

For each scraped record, enrich using an API (Clearbit, PDL, Apollo, etc.):

**Required enriched fields:**

* first_name
* last_name
* role (event manager, event coordinator, etc.)
* email (verified if API supports)

**Rules:**

* If multiple results → choose highest confidence
* If email not found → skip or mark incomplete (configurable)
* Continue workflow even if a single enrichment fails

---

### **2.4 Cleaning & Normalization**

* Normalize capitalization and spacing
* Ensure website has correct protocol (https://)
* Standardize city/country
* Clean venue type into consistent categories
* Remove broken characters, HTML artifacts

---

### **2.5 Deduplication**

Before inserting into Supabase:

**Duplicates identified by:**

* email
  or
* company_name + website

If a match exists → skip insertion (no overwrite).

---

### **2.6 Database Insert (Supabase)**

Insert each valid lead into the `leads` table.

**Required fields to write:**

* company_name
* website
* country
* city
* type_of_venue
* first_name
* last_name
* role
* email
* source
* status = `"new"`
* created_at = now()
* updated_at = now()

**Insert behavior:**

* New lead → INSERT
* Duplicate → SKIP with log

---

## **3. Non-Functional Requirements**

* Workflow must run under **5 minutes**.
* Must use **SplitInBatches** to avoid timeouts.
* API failures should not stop the workflow (retry + continue).
* Credentials stored in **environment variables** only.
* Workflow should be modular and easy to modify.

---

## **4. Deliverables**

* n8n workflow (.json) ready to import
* Environment variable list
* Short README on setup + API config
* Test run showing 50 inserted leads

---

## **5. Acceptance Criteria**

Workflow 1 is accepted when:

* Scheduled run executes successfully without manual intervention
* Scrapes at least ~50 new leads per run
* Enriches majority of leads with name + role + email
* Inserts only non-duplicate leads into Supabase
* Produces consistent, normalized data ready for Workflow 2

Here is a **concise, client-friendly clarification list** for Workflow 1.

---

#  **Clarification Questions**

### **1. Lead Sources**

* Which platforms should we scrape?
  (Google Search, Google Maps, Instagram, LinkedIn, Facebook, Event websites, Company websites)

### **2. Target Criteria**

* Which industries? (Event planners, venues, decorators, DJs, etc.)
* Which countries/cities?
* What keywords should be used?

### **3. Data Fields Needed**

* Basic: Name, category, address, website, description
* Contact: Email, phone, WhatsApp, contact-person name
* Social: IG username, followers, LinkedIn URL, Facebook page
* Other: Google rating, reviews, services

### **4. Volume**

* How many leads per run?
* Frequency: Daily, weekly, or on-demand?

### **5. Enrichment**

* Which enrichment should we apply?

  * Email enrichment (business or personal?)
  * Social metrics (followers, ratings)
  * Domain/company data (employee count, revenue)

### **6. Filters**

* Any qualification filters?
  (e.g., must have email, minimum followers, specific categories)
