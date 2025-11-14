
#  **Statement of Work (SOW) – Workflow 3: Automated Email Sending & Tracking**

## **1. Project Overview**

Workflow 3 is responsible for **sending** the personalized cold emails generated in Workflow 2. It will automatically deliver emails through the chosen email infrastructure, monitor delivery status, manage batching, handle throttling, log results, and push replies back into the CRM or tracking sheet.

This workflow ensures high deliverability, safe sending limits, and full visibility into email performance.

---

## **2. Objectives**

* Automatically send personalized cold emails at a safe, controlled pace.
* Support multiple mailbox accounts if needed.
* Track delivery, opens, clicks, and replies (depending on email provider).
* Update CRM or Google Sheets with statuses.
* Handle bounce prevention, daily limits, and throttling.

---

## **3. Inputs**

* Final email drafts from Workflow 2 containing:

  * Lead email address
  * Subject line
  * Email body
  * Lead ID / attributes
* Client-supplied:

  * Email sending account(s)
  * SMTP/API credentials
  * Sending rules (limits, timing, daily caps)

---

## **4. Workflow Description**

### **Step 1: Trigger**

* Activated when new email drafts appear in the database OR run on schedule.

### **Step 2: Email Eligibility Check**

* Validate lead email format
* Check if lead already contacted
* Skip leads marked as “Do Not Contact”
* Check daily sending limit

### **Step 3: Email Sending**

* Send emails using selected channel:

  * SMTP (Gmail, Outlook)
  * Provider API (SendGrid, Mailgun, Amazon SES)
  * Gmail API / Outlook Graph API
* Apply:

  * Rate limits
  * Random delays (to mimic human sending)
  * Multi-account rotation (optional)

### **Step 4: Logging & Storage**

* Save:

  * Email sent timestamp
  * Message ID
  * Sending account used
  * Status (sent, queued, failed)

### **Step 5: Status Tracking**

* Using provider APIs or IMAP:

  * Delivery success/failure
  * Open tracking
  * Click tracking
  * Bounce detection

### **Step 6: Reply Handling**

* Check inbox via IMAP/Gmail API
* Extract replies
* Link replies back to lead record
* Mark lead as “Responded”
* Optional: push replies to CRM or Slack

### **Step 7: Error Handling**

* Failed send → retry 2–3 times
* Automatic backoff for rate limit errors
* Escalate issues via notification (email/Slack)

---

## **5. Deliverables**

* Fully automated email sending module in n8n
* Sending with rate-limit protection
* Complete delivery + open + reply tracking
* Logs stored in CRM/Sheets
* Automatic tagging of leads (Sent, Opened, Clicked, Replied)
* Optional: multi-mailbox load balancing

---

## **6. Out of Scope**

* Writing email copy (covered in Workflow 2)
* Cold email warmup services
* DNS tasks (SPF/DKIM/DMARC setup)

---

## **7. Assumptions**

* Client provides valid email sending credentials
* Sending volume is within acceptable limits for the provider
* Tracking pixels allowed by email provider
* Leads have valid email addresses from Workflow 1

---

## **8. Technical Stack**

* n8n
* Gmail API / Outlook API / SMTP
* SendGrid / Mailgun / SES (if selected)
* Google Sheets / Airtable / CRM
* IMAP for reply tracking


Here are the **concise clarification questions** for **Workflow 3: Automated Email Sending & Tracking**.

---

# **Clarification Questions**

### **1. Email Sending Method**

* Which sending method should we use?

  * Gmail API / Outlook API
  * SMTP
  * SendGrid / Mailgun / SES
* Single mailbox or multiple rotating accounts?

### **2. Sending Limits**

* What is the daily sending limit per mailbox?
* Should we apply random delays between emails?
* Batch size per run?

### **3. Tracking Requirements**

* Track opens?
* Track clicks?
* Track replies automatically?
* Track bounces + failures?



### **6. Eligibility Rules**

* Skip leads already contacted?
* Skip leads missing email?
* Any categories to exclude?

### **7. Throttling & Safety**

* Max sends per hour?
* Retry attempts for failed emails?
* Do we pause on rate-limit errors?

### **9. Notification Preferences**

* Should failures or replies trigger alerts?
* If yes, via which channel (Slack, Email, WhatsApp API)?
