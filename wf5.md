
#  **SOW — Workflow 5: Automated Follow-up Logic (7-Day Follow-up + OOO Return-Date Follow-up)**

## **1. Objective**

Implement an automated follow-up workflow in n8n that sends:

1. **Standard follow-up emails** to leads who haven’t replied or booked a meeting after 7 days.
2. **OOO-based follow-ups** exactly 3 days after the lead is expected to return from an out-of-office message.

All follow-ups will be sent from the central inbox **[Victoria@openevent.io](mailto:Victoria@openevent.io)**, using LLM-generated personalized content.

---

# **2. Scope of Work**

## **2.1 Trigger**

* Scheduled **daily cron** execution (recommended: every morning).
* Two independent processes inside the same workflow:

  * **Part A** – Standard 7-day follow-up
  * **Part B** – OOO return-date follow-up

---

# **2.2 Part A – Standard 7-Day Follow-up**

### **DB Query**

Fetch up to N leads that meet all conditions:

* `status = "responded"`
* `victoria_stage IN ("first_reply", "waiting_for_meeting")`
* `meeting_booked = false`
* `ooo_return_date IS NULL`
* `last_reply_at <= now() - 7 days`
* `status != "lost"`

### **LLM Prompt + Drafting**

For each lead:

* Generate a short, friendly follow-up referencing the previous conversation:

  * Acknowledge they may be busy
  * Re-offer a call
  * Use placeholder `[MEETING_LINK]`
* Keep tone warm, simple, human, non-salesy
* No invented facts

### **Email Sending**

* Replace `[MEETING_LINK]` with real booking URL (Google Calendar link).
* Send via Victoria’s inbox as a new reply in the thread.

### **Update DB**

* `victoria_stage = "follow_up_sent"`
* `follow_up_sent_at = now()` (optional)
* `last_reply_at = now()` (optional consistency update)

---

# **2.3 Part B – OOO Return-Date Follow-up (3 days after return)**

### **DB Query**

Fetch OOO leads requiring follow-up:

* `victoria_stage = "ooo_waiting"`
* `ooo_return_date IS NOT NULL`
* `ooo_followup_sent = false`
* `current_date >= ooo_return_date + 3 days`
* `status != "lost"`

### **LLM Prompt + Drafting**

Generate short, warm follow-up:

* Reference that they were out of office
* Mention the return date lightly and politely
* Briefly reintroduce Openevent value
* Invite to a short call
* Include `[MEETING_LINK]` placeholder

### **Email Sending**

* Replace `[MEETING_LINK]` with real booking URL.
* Send from Victoria inbox.

### **Update DB**

* `ooo_followup_sent = true`
* `victoria_stage = "waiting_for_meeting"` (or `follow_up_sent`)
* `last_reply_at = now()`

---

# **2.4 Error Handling**

* If LLM fails → retry once then skip lead
* If email sending fails → log to error table
* All failures must not break entire workflow
* Add notes in n8n for debugging

---

# **2.5 Performance Constraints**

* Use SplitInBatches node (e.g., 20 leads/batch).
* Limit daily follow-ups to prevent spam (optional cap: 100/day).
* Ensure workflow finishes within n8n execution window.

---

# **3. Deliverables**

* Fully configured **n8n Workflow 5**:

  * Cron trigger
  * Two branches (7-day + OOO logic)
  * DB queries
  * LLM generation
  * Email send nodes
  * DB update nodes
  * Notes & documentation

* Environment variable setup:

  * LLM key
  * Supabase credentials
  * Victoria inbox connection

* Test cases:

  * At least 3 dummy 7-day leads
  * At least 3 dummy OOO leads

---

# **4. Out of Scope**

* Detecting OOO messages (handled in Workflow 3)
* Managing Instantly campaigns
* LinkedIn automation tasks
* Meeting scheduling automation

---

# **5. Assumptions**
* Victoria inbox is available and connected
* OOO return date extraction is already performed in Workflow 3
* Booking link is static


## **Clarification Questions**

### **1. Lead Source & Input**

* How will the leads be provided? (CSV, Google Sheet, API, webhook?)
* Are lead lists coming from multiple sources or a single source?

### **2. Enrichment Requirements**

* Which enrichment sources should be used? (Clearbit, Apollo, PDL, Snov.io, custom scraper?)
* What specific data fields do you want enriched? (email, phone, title, company size, industry, LinkedIn URL, etc.)
* Do we need fallback logic if enrichment fails?

### **3. Email Generation**

* What type of email tone/style? (casual, professional, Variant A/B?)
* Do you want 1 email per lead or multiple variations?
* Should personalization reference social posts/news/events or only job role/company info?

### **4. Email Delivery**

* Which email service will we use? (Gmail API, Outlook API, SMTP, SendGrid?)
* Daily sending limit?
* Do we need throttling/queueing to avoid spam triggers?

### **5. Response Handling**

* Where should replies be captured? (Gmail/Outlook → n8n → Sheet/CRM)
* Do we categorize responses? (positive, bounce, out-of-office, not interested?)
* Should follow-up emails be automated? If yes, after how many days?


### **8. Technical Requirements**

* Any rate limits or API quotas we must respect?
* Should the workflow run on schedule or be triggered manually?
