#  **SOW — Workflow 4: LinkedIn Outreach Runner (With Daily Caps)**

## **1. Objective**

Implement an n8n workflow that automatically processes LinkedIn outreach tasks (connection requests, profile visits, likes, welcome DMs) while strictly respecting platform safety limits and daily caps.
This workflow operates on the `linkedin_tasks` queue and updates the `leads` table accordingly.

---

# **2. Scope of Work**

## **2.1 Trigger**

* Run on a cron schedule (recommended: every 60 minutes).
* Each execution processes a **small safe batch** (e.g., 5–10 tasks).

---

## **2.2 Fetch Pending LinkedIn Tasks**

* Query `linkedin_tasks` where:

  * `status = "pending"`
  * `action IN ("connect_and_like", "send_welcome_dm")`
* Limit results based on:

  * Defined daily caps
  * Remaining quota for the day

---

## **2.3 LinkedIn Tool Integration**

* Integrate with the selected LinkedIn automation tool:

  * Phantombuster
  * Dripify
  * Captain Data
  * TexAu
* Use tool actions for:

  * Profile search
  * Sending connection requests with notes
  * Visiting profiles
  * Liking recent posts
  * Sending follow-up/welcome DMs (if action = `send_welcome_dm`)

---

## **2.4 Processing “connect_and_like” Tasks**

For each selected task:

### **Steps**

1. Fetch lead info:

   * First name
   * Last name
   * Company
   * Email
2. Search for LinkedIn profile.
3. Save found profile URL to `leads.linkedin_profile_url`.
4. Send connection request with a short personalized note.
5. Optionally:

   * Visit profile
   * Like 1–2 recent posts (if allowed by tool)
6. Update:

   * `linkedin_requested = true`
   * `linkedin_tasks.status = "done"`

---

## **2.5 Processing “send_welcome_dm” Tasks**

Triggered once a connection request is accepted.

### **Steps**

1. Retrieve lead data + thread context if available.
2. Generate a personalized welcome message using:

   * A stored template **or**
   * LLM (OpenAI)
3. Send DM via automation tool.
4. Update:

   * `linkedin_connected = true`
   * `linkedin_tasks.status = "done"`

---

## **2.6 Daily Safety Limits (Hard-Stop Logic)**

Workflow will enforce daily caps such as:

### **Per LinkedIn Account Daily Limits**

* **20–30** new connection requests
* **30–40** profile actions (visits/likes)
* **10–20** welcome DMs

### **Implementation**

* Maintain counters in:

  * Supabase table `linkedin_daily_usage`, or
  * In-memory tracked via tool’s API
* Stop execution when limits are reached.
* Reset counters at midnight automatically.

---

## **2.7 Error Handling**

* Handle API failures gracefully:

  * Retry up to 2 times
  * If still failing → mark task as `"failed"`
* If profile not found:

  * Mark task as `"failed"` with reason `"profile_not_found"`
* If daily limit reached:

  * Stop execution for the day
  * Log event

---

## **2.8 Updates to Database**

For each processed lead & task, update:

### **linkedin_tasks**

* `status = "done"` or `"failed"`
* `updated_at = now()`

### **leads**

* `linkedin_profile_url`
* `linkedin_requested`
* `linkedin_connected`
* `updated_at`

---

# **3. Deliverables**

* Fully configured n8n workflow:

  * Cron trigger
  * DB queries
  * LLM (optional)
  * LinkedIn automation integrations
  * Safety limit logic
  * Error handling blocks
* Environment variable setup:

  * LinkedIn API keys
  * DB credentials
* Documentation:

  * Setup instructions
  * Maintenance notes
  * Safety warning notes
* Testing:

  * With 5–10 sample leads
  * Confirmed LinkedIn actions in sandbox/test mode

---

# **4. Out of Scope**

* Manual LinkedIn account warming
* Bypassing LinkedIn safety systems
* Building a custom LinkedIn scraper (only automation tool integration)

---

# **5. Assumptions**

* LinkedIn automation tool subscription provided.
* User provides login credentials / API
* LinkedIn accounts are warmed and safe to use.

Here are the **concise clarification questions** for **Workflow 4 – LinkedIn Outreach Runner**.
Short, clear, and client-ready.

---

# **Clarification Questions**

### **1. LinkedIn Automation Tool**

* Which tool should we integrate?
  Phantombuster / Captain Data / Dripify / TexAu / Other?

### **2. Account Access**

* How many LinkedIn accounts will be used?
* Will you provide API keys / cookies / session tokens?
* Should we rotate between multiple accounts or use one?

### **3. Daily Safety Limits**

* Preferred daily caps for each LinkedIn account:

  * Connection requests/day?
  * Profile visits/day?
  * Post likes/day?
  * DMs/day?
* Should the workflow stop automatically when limits are reached?

### **4. Search Method**

* How should we find profiles?

  * Email-based search?
  * Name + company search?
  * LinkedIn Sales Navigator (if available)?

### **5. Connection Request Message**

* Should the note be:

  * Static (one template)?
  * LLM-generated per lead?
  * Personalized with company name?

### **6. Welcome DM Message**

* Should welcome DMs:

  * Follow a single template?
  * Use LLM + short personalization?
* Any constraints on tone (formal / casual)?

### **7. Actions per Task**

For `connect_and_like`:

* Send connection request only?
* Or also:

  * Visit profile?
  * Like one recent post?

For `send_welcome_dm`:

* Single DM or DM + follow-up?

