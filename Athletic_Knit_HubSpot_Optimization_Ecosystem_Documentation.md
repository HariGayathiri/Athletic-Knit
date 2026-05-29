# Athletic Knit – HubSpot CRM Optimization & Automation Ecosystem

### Subtitle: End-to-End CRM Workflow, Zoom Integration, Smart Contact Association & Automation System Documentation

---

## 1. Executive Summary

### What is Athletic Knit?
**Athletic Knit (AK)** is a premium, industry-leading manufacturer and distributor of high-quality athletic apparel, custom sports team uniforms (such as hockey, baseball, basketball, and football jerseys), and activewear. Athletic Knit operates on a Business-to-Business (B2B) model. This means they do not sell single jerseys directly to individual players; instead, they sell in bulk to sports leagues, schools, athletic organizations, and promotional product distributors.

### Why Do They Use a CRM?
Because Athletic Knit handles large, highly customized orders with specific design requirements, print methods, color matches, and sizing charts, tracking customer interactions is vital. They use **HubSpot CRM** as their single source of truth. HubSpot helps them manage their sales pipeline, track deals (orders), organize tasks for sales representatives, and log communications (emails and phone calls).

### What Problems Do They Face?
Currently, the sales team at Athletic Knit faces three critical operational inefficiencies that slow down sales preparation, lead to disconnected data, and hurt productivity:
1. **Cluttered Company Pages**: Sales representatives cannot prepare for customer calls quickly. The Company Page is flooded with historical deals (dating back years) and completed tasks. Overdue tasks are buried at the bottom because of reversed sorting, and there is no quick, consolidated screen showing outstanding follow-ups.
2. **Disconnected Zoom Meetings**: Sales reps conduct multiple video meetings with clients to discuss designs and sizes. However, during these calls, they have to constantly switch between the Zoom window and their web browser to access HubSpot data. Important call recordings, transcripts, and meeting notes are not automatically linked back to the correct contacts and deals in HubSpot.
3. **Email Association Conflicts**: 
   - *Dual Emails*: A single contact (e.g., Thomas) might email from a personal address (`thomas@gmail.com`) instead of their corporate address (`sales@athleticknit.com`). HubSpot fails to match this alternate email, resulting in fragmented communication timelines and manual mapping work for the reps.
   - *Shared Group Emails*: Multiple team members at a customer office might use a shared email account like `orders@distributor.com`. HubSpot gets confused when multiple contacts are linked to the same address, causing activity logs to overlap incorrectly.

### Project Goals and Solutions
This project aims to solve these limitations by developing a custom, automated **HubSpot CRM Optimization & Automation Ecosystem**. By leveraging HubSpot’s native layouts, React-based custom UI extensions, and **Operations Hub Custom Coded Actions**, we will deliver:
- An intuitive **Call Prep Dashboard** that displays active deals and highlights overdue tasks in red at the very top.
- A custom **Zoom Sidebar App** that pulls HubSpot client details directly into the Zoom meeting window and automates post-meeting data capture.
- A **Smart Contact Association Engine** that resolves alternate and shared emails automatically, preventing duplicates and eliminating manual overhead.

---

## 2. About Athletic Knit Business

Athletic Knit runs a specialized custom apparel manufacturing B2B business. Unlike off-the-shelf clothing brands, every order placed with Athletic Knit is a project in itself. 

### The B2B Customer Interaction Flow
```
[Customer Inquires] ──> [Sales Rep Profiles Client] ──> [Design & Sizing Finalized] ──> [Quote & Deal Created] ──> [Production & Delivery]
```
The sales cycle involves multiple high-touch interactions between the AK sales representative and the client (usually a distributor, team coach, or school athletic director).

### Real-Time Business Example: The St. Jude High School Hockey Uniforms
To understand the complexity of AK’s business, let's look at a typical real-time sales scenario:

1. **The Inquiry**: The athletic coordinator at St. Jude High School wants to order 45 custom sublimated hockey jerseys and matching socks for the upcoming season. They reach out to an AK sales rep.
2. **The Discovery & Profile**: The sales rep needs to review St. Jude's account history. Have they ordered before? What were their historical school colors? Sizing charts? Any specific logo design requirements?
3. **The Quotation Process**: The rep creates a new **Deal** in HubSpot called *"St. Jude Hockey Jerseys - Fall 2026"*. The rep drafts a price quote based on fabric types and customization options.
4. **The Zoom Meeting**: Because design specifics (logo placement, double-stitching details, font styles) are difficult to explain over text, the rep hosts a Zoom video call with the coach. The coach reviews digital drafts, provides feedback, and approves the design.
5. **The Follow-Up & Close**: After the Zoom meeting, the sales rep sends the finalized quote. The coach signs off, the deal stage changes to *"Closed Won"*, and the order is forwarded to the AK manufacturing factory.

### Why Accurate Customer Tracking is Critical
Custom sports team uniform orders have a high rate of repeat business. Schools and clubs order uniforms year after year. If a sales rep cannot easily find last year's design details, specific sizing notes (e.g., *"Coach requested +2 inches of sleeve length for goaltenders"*), or outstanding tasks, it leads to communication gaps, errors in production, and lost revenue. In custom B2B manufacturing, CRM data precision directly impacts product quality and client trust.

---

## 3. Existing CRM System Analysis

It is important to establish that **Athletic Knit is already utilizing HubSpot CRM**. This project is **not** about migrating to a new CRM or creating an application from scratch. Instead, it is an optimization, customization, and backend integration project designed to supercharge their existing HubSpot setup.

HubSpot CRM consists of several standard components that we will modify and extend:

```
                  ┌─────────────────────────────────────────┐
                  │          EXISTING HUBSPOT CRM           │
                  └────────────────────┬────────────────────┘
                                       │
         ┌─────────────────────────────┼─────────────────────────────┐
         ▼                             ▼                             ▼
┌─────────────────-┐           ┌─────────────────┐          ┌─────────────────┐
│  Company Page    │           │ Deal Management │          │  Task Management│
│  (Custom views)  │           │ (Stage filters) │          │ (Sort & alerts) │
└────────┬──────── ┘           └────────┬────────┘          └────────┬────────┘ 
         │                             │                             │
         └─────────────────────────────┼─────────────────────────
                                       │
                                       ▼
                         ┌───────────────────────────┐
                         │   Zoom & Email Systems    │
                         │ (Custom apps & smart code)│
                         └───────────────────────────┘
```

1. **HubSpot Company Page**: The primary screen showing a customer's business profile (e.g., *"St. Jude High School"*). It displays associated contacts, active deals, communication history, and tasks. We are adding a new React-based dashboard layer to the Company Page.
2. **Deal Management**: The pipeline tracking active orders. We will implement rules to filter out closed/won/lost deals from the primary view so reps only focus on what is active.
3. **Task Management**: The workflow queue for reps (e.g., *"Call client about logo file"*). We will fix the incorrect task sorting and add visual highlight indicators.
4. **Zoom Integration**: Currently, a standard out-of-the-box integration that does not support custom data sharing. We will build a customized Zoom SDK application that talks directly to HubSpot's APIs.
5. **Contact Association**: The logic connecting individual email addresses to Company records. We will expand this with a custom backend script using **HubSpot Operations Hub** to handle complex email matching.

---

## 4. Main Business Problems

---

### Problem 1 – Company Page Visibility Issues

When an AK sales rep is preparing to make a call, they need to know three things in under 2 seconds:
- *"Who am I calling?"*
- *"Are there any active orders I need to give updates on?"*
- *"What urgent tasks or follow-ups are pending?"*

Currently, the Company Page is structured poorly. It lists historical deals dating back years, mixes completed tasks with active tasks, lists tasks in reverse chronological order (burying past-due items at the bottom), and requires heavy horizontal and vertical scrolling to find basic information.

#### Before vs. After Optimization Comparison

| Feature / UI Element | Before Improvement (Current State) | After Improvement (Target State) |
| :--- | :--- | :--- |
| **Completed Tasks** | Visible; cluttering the activity history with no way to filter them out. | Hidden by default; only incomplete, actionable tasks are shown. |
| **Task Sort Order** | Reverse chronological (Future dates at top, overdue tasks buried at the bottom). | Logical priority sorting (Overdue tasks first in Red, followed by Today, then Upcoming). |
| **Overdue Highlighting** | No highlight; past due tasks look identical to future tasks. | **Red Visual Flag** & a prominent "Overdue Task Count Badge" at the top of the page. |
| **Deal Filtering** | All historical deals (2022 to present) clutter the list. | Strictly filtered to active, open deals (Closed-Won and Closed-Lost are excluded). |
| **Deal Table Sorting** | Default alphabetical or randomized sort. | Sorted by Close Date (nearest first) and Deal Amount (highest value first). |
| **Screen Layout** | Excessive horizontal scrolling (too many columns) and paging. | Standardized 5-column preset view; pagination eliminated; no horizontal scrolling. |

#### Real-Time Call Prep Workflow Example
*Scenario*: Sales Rep prepares to call the head buyer at *Metro Sports Distributors*.
- **Before Optimization**: The rep opens the Company Page. They see 40 past deals from 2022-2025. They have to click "Next Page" twice to find the active $15,000 order. They scroll right to see the close date. They look at the tasks tab, which shows "Send catalog in August 2026" at the top. They don't realize there is a critical task from January 2026 saying "Collect deposit payment" because it is buried on page 3. The rep calls the client, completely misses asking for the deposit, and the order is delayed.
- **After Optimization**: The rep opens the Company Page. The new **Call Prep Dashboard** immediately shows a red alert: `⚠️ 1 Overdue Task: Collect deposit payment (Due Jan 15)`. Directly below, they see the active `$15,000 Hockey League Deal` with its close date highlighted. Within 2 seconds, the rep knows exactly what to talk about, makes the call, secures the deposit, and successfully advances the order.

---

### Problem 2 – Zoom Integration Problems

Athletic Knit representatives run numerous Zoom meetings with B2B customers to review physical material options, sublimation artwork mockups, and bulk order discounts. 

#### The Current Inefficiencies:
- **Rep Context Switching**: During a call, the sales representative must keep the Zoom screen open while running their web browser in the background. They are constantly switching windows (`Alt + Tab`) to read the client’s previous notes or check active deal sizes. This leads to awkward silences and a disjointed meeting flow.
- **Incomplete Meeting Notes**: Reps often take notes on physical paper or in a separate Notepad application during the call, intending to paste them into HubSpot later. Busy schedules result in these notes being forgotten, leading to critical loss of detail.
- **Lost Recordings & Transcripts**: Zoom call recordings and text transcripts are stored in the cloud but are not linked automatically to the specific Contact or active Deal timeline in HubSpot, making it difficult for the rest of the team to review what was agreed upon.

#### The Desired Zoom Workflow:
```
[Rep Starts Zoom from HubSpot] 
        │
        ▼
[Custom Zoom Sidebar App Opens Inside Zoom] 
        │ ───> Pulls HubSpot Client Profile & Active Deals automatically
        ▼
[Meeting Conducted (Notes taken in Sidebar)] 
        │
        ▼
[Meeting Ends] 
        │ ───> Webhook triggers custom integration backend
        ▼
[Automated Logging] ───> Uploads Cloud Recording + Transcripts + Notes directly to HubSpot Contact & Deal
```

---

### Problem 3 – Dual Email & Shared Email Problems

In the B2B sports uniform industry, customer communication structures are often messy. Athletic Knit struggles with two major email-related problems:

#### A) One Person Using Multiple Emails (Dual Emails)
Many B2B buyers operate with multiple email accounts. For instance, a buyer named Thomas might use a corporate email (`sales@distributor.com`) for official purchase orders, but use his personal email (`thomas.hockey@gmail.com`) when sending quick design changes from his phone.

```
       thomas.hockey@gmail.com (Alternate Email) ──┐
                                                  ├───> Linked to ONE HubSpot Contact (Thomas)
       sales@distributor.com (Primary Email) ─────┘
```

* **The Problem**: HubSpot historically indexes records only by their primary email address. If Thomas emails from `thomas.hockey@gmail.com`, HubSpot does not automatically associate the email with the existing contact record of Thomas (`sales@distributor.com`). This leads to:
  1. The email showing up in a disconnected, newly created contact, splitting the communication history.
  2. The sales rep being unable to link Thomas to an active deal using his alternate email, because the search picker in HubSpot deals only searches primary email addresses.
* **The Solution (Alternate Email Mapping)**: 
  We will map secondary emails under a custom "Alternate Email" array field on the primary contact record. We then deploy an automation script using **HubSpot Operations Hub**. When a new email arrives from `thomas.hockey@gmail.com`, the script matches it to the primary contact (`sales@distributor.com`) and automatically links the email thread to the main timeline and associated deals.

---

#### B) Shared Group Email Problem
Many client companies use shared group emails, such as `orders@metro-sports.com` or `purchasing@school-district.org`. Multiple employees (e.g., Sarah, Mark, and Helen) log into this shared mailbox to send purchase orders and request pricing.

```
       orders@metro-sports.com (Shared Inbox)
         │
         ├── Used by Sarah  ──> Linked to Individual Contact Records
         ├── Used by Mark   ──> Linked to Individual Contact Records
         └── Used by Helen  ──> Linked to Individual Contact Records
```

* **The Problem**: If HubSpot sees an incoming email from `orders@metro-sports.com`, it tries to automatically associate it with whichever contact was first created with that email address (e.g., Sarah). This means Mark’s emails will show up on Sarah’s timeline, creating data chaos.
* **The Solution (The "Order Desk" Pattern)**:
  1. We create a generic contact record in HubSpot named **"Order Desk - Metro Sports"** and assign it the primary email `orders@metro-sports.com`.
  2. We link this generic "Order Desk" contact to the Parent Company.
  3. We then build an association system that allows sales reps to cross-associate specific email threads from the "Order Desk" record to individual contacts (Sarah or Mark) when it is clear who wrote the message. This keeps the global email history captured, while maintaining clean timelines.

---

## 5. Full End-to-End Workflow Architecture

This architecture maps how data, systems, and people interact, starting from the first customer inquiry all the way to the closing of a deal and subsequent automations.

### High-Level System Flow Diagram
```
Customer ──> Sales Rep ──> HubSpot (Call Prep View) ──> Workflows ──> Zoom SDK ──> Custom Coded Action ──> CRM Updates
```

---

### Step-by-Step System Walkthrough

#### 1. Customer Interaction
A customer (e.g., school coach) contacts Athletic Knit via email or phone requesting custom uniforms.

#### 2. CRM Record Creation
If the client is new, HubSpot automatically creates a Company Record (e.g., *"St. Jude High School"*) and associates the Contact. If the email is an alternate address, the custom coded association engine routes it to the primary contact record instead of creating a duplicate.

#### 3. Deal Creation
The sales representative reviews the specifications and creates a **Deal** in HubSpot. The deal is assigned to a pipeline (e.g., *"Custom Apparel Pipeline"*) and set to the *"Discovery"* stage.

#### 4. Task Assignment
HubSpot workflow automation triggers and automatically creates a sequence of task objects for the rep:
- *Task 1: "Confirm size charts with Coach" (Due in 3 days)*
- *Task 2: "Request high-resolution school logo file" (Due in 5 days)*

#### 5. Call Preparation Dashboard
Before calling the coach, the sales representative opens the Company Page. Instead of scrolling through years of data, they use the new **Call Prep Dashboard**. The dashboard displays:
- The active jersey deal.
- Sizing and logo tasks sorted with overdue items at the top.
- Visual alerts (red highlights) for any past-due tasks.

#### 6. Customer Communication
Armed with complete context, the sales rep initiates the call. If it is a phone call, they click to call directly from HubSpot. If a visual review of artwork is required, they schedule a Zoom meeting.

#### 7. Zoom Meetings
The rep launches the Zoom meeting from the HubSpot interface. The Zoom desktop application opens, and the **Custom Zoom Sidebar App** automatically displays the client's HubSpot profile, active deal details, and past three interaction notes directly in the Zoom window. The rep takes notes directly inside the Zoom sidebar.

#### 8. Deal Tracking
During the meeting, the coach approves the digital artwork mockup. The sales rep updates the deal stage to *"Artwork Approved"* directly inside the Zoom sidebar, which instantly updates HubSpot.

#### 9. Deal Closing
The customer signs the final contract and pays the deposit. The sales rep moves the Deal to *"Closed Won"*.

#### 10. Post-Sales Activities
Moving the deal to "Closed Won" triggers a workflow that automatically creates a task for the billing team to verify payment, and a task for the production manager to queue the uniform order for manufacturing.

#### 11. Email Association
During production, the coach sends an email from their personal address (`thomas.hockey@gmail.com`) asking for a minor change. The backend **Operations Hub Email Engine** intercepts the email, recognizes it as an alternate email of the primary coach contact, and links the email thread directly to the St. Jude Company timeline and active Deal record.

#### 12. Automation Processing
HubSpot workflows constantly monitor timelines. They check for task completion, log email activity, calculate the "days since last contact," and update reporting dashboards.

#### 13. Reporting & Dashboard Updates
The sales manager opens their executive dashboard to view real-time metrics:
- Sales pipeline velocity.
- Individual sales rep task completion rates.
- Average deal close time.
- Volume of communications resolved by the email engine.

---

## 6. Company Page Workflow

The Company Page serves as the primary workspace for sales representatives. The goal of this workflow is to answer a single question when preparing for a call: **"What should I talk about with this customer?"**

```
+-----------------------------------------------------------------------+
|  COMPANY PROFILE: St. Jude High School                                |
+-----------------------------------------------------------------------+
|  [⚠️ RED BADGE: 2 OVERDUE TASKS]                                      |
|  1. Collect Deposit for Jerseys (Due: Jan 15) - OVERDUE               |
|  2. Approve Sublimation Mockup  (Due: Feb 10) - OVERDUE               |
+-----------------------------------------------------------------------+
|  [ACTIVE DEALS] (Sorted by Close Date & Amount)                       |
|  * Deal Name: 45 Hockey Jerseys | Stage: Design | Amount: $7,500     |
+-----------------------------------------------------------------------+
|  [UPCOMING TASKS]                                                     |
|  * Send size chart confirmation (Due: Tomorrow)                       |
+-----------------------------------------------------------------------+
```

### Key Elements of the Optimized Layout:

#### 1. Deal Filtering & Stage Exclusion
All closed deals (stages *"Closed Won"* or *"Closed Lost"*) are excluded from the main table view. The rep only sees deals that require active work. If historical data is needed, they can toggle an "All Deals" checkbox, but by default, the list remains clean.

#### 2. Task Filtering & Status Exclusion
All completed tasks are hidden. The view is strictly dedicated to outstanding to-do items.

#### 3. Overdue Task Highlighting
Overdue tasks are brought to the absolute top of the page. They are flagged with a red color, and a prominent badge displays the number of overdue items. This guarantees that a rep cannot ignore critical past-due follow-ups.

#### 4. Fixed Columns (No Horizontal Scrolling)
The deal table is configured with a strict, five-column layout. Unnecessary details are removed, ensuring the entire table fits comfortably on standard laptop screens:
1. **Deal Name**
2. **Amount ($)**
3. **Close Date**
4. **Stage**
5. **Deal Owner**

#### 5. Chronological Sorting Logic
- **Tasks**: Overdue items are listed first (in chronological order, oldest first, to address outstanding issues), followed by tasks due Today, and finally upcoming future tasks.
- **Deals**: Default sort order displays the closest Close Date first, followed by the highest Deal Amount.

#### 6. Single-Page View (No Pagination)
The row limits are expanded, allowing all active deals and tasks to load on a single scrollable page, eliminating the need to click "Next Page."

---

## 7. Zoom Integration Workflow

To eliminate context switching, we will build a custom Zoom Sidebar App using the **Zoom Apps SDK** and **HubSpot REST APIs**. This app embeds CRM data directly into the Zoom user interface during active video calls.

### Technical Workflow Diagram
```
[Zoom Meeting Starts]
        │
        ▼
[Zoom Apps SDK Initializes]
        │
        ▼
[Fetch Meeting Participant Emails]
        │
        ▼
[Query HubSpot API (GET /crm/v3/objects/contacts)]
        │
        ▼
[Display Client Context in Zoom Sidebar]
        │
        ▼
[Rep Enters Notes / Changes Deal Stage in Zoom]
        │
        ▼
[Meeting Ends] ──> [Trigger Zoom Webhook (recording.completed)]
        │
        ▼
[Fetch Recording & Transcript APIs]
        │
        ▼
[Query HubSpot Engagement API (POST /crm/v3/objects/meetings)]
        │
        ▼
[Create Associated Meeting Activity on Contact & Deal Timeline]
```

### Technical Workflow Steps:

#### 1. Integration Authorization (OAuth 2.0)
The first time a rep uses the system, they authorize the Athletic Knit HubSpot application to connect with their Zoom account using secure OAuth 2.0 protocols.

#### 2. Meeting Initialization
The sales rep clicks the *"Start Zoom Meeting"* button inside a HubSpot contact or deal record. Zoom launches, and the client joins.

#### 3. Zoom Sidebar App Load
The sales rep clicks the **Athletic Knit CRM** icon in their Zoom toolbar. The Zoom Apps SDK opens a secure sidebar panel on the right side of the screen.

#### 4. Real-Time Data Query
The sidebar app detects the email address of the meeting participants. It sends a secure API query to HubSpot:
```http
GET https://api.hubapi.com/crm/v3/objects/contacts/{participantEmail}?properties=firstname,lastname,company,associated_deals
```
HubSpot returns the contact's name, company name, active deal records, and the latest three timeline notes.

#### 5. Direct UI Rendering
The sidebar renders this information in an optimized layout, allowing the rep to review previous notes and details during the meeting.

#### 6. Meeting Recording & Auto-Logging
When the call ends, Zoom processes the cloud recording and transcript. Once completed, a secure webhook is sent to our integration script:
```json
{
  "event": "recording.completed",
  "payload": {
    "object": {
      "meeting_id": "893478923",
      "host_email": "rep@athleticknit.com",
      "recording_files": [
        {
          "file_type": "MP4",
          "download_url": "https://zoom.us/rec/play/xyz"
        }
      ]
    }
  }
}
```

#### 7. Timeline Sync
The integration script matches the Zoom meeting ID with the HubSpot contact and creates a "Meeting" engagement record on the HubSpot timeline. It automatically attaches:
- The URL link to the Zoom video recording.
- The full written text transcript.
- Any notes typed by the rep in the sidebar during the call.
- Direct association to the contact, parent company, and active deal.

---

## 8. Dual Email Resolution Workflow

Handling complex email structures requires custom business logic and automated routing rules.

---

### One Person – Multiple Emails Workflow

When a contact uses both a corporate email and a personal email, this workflow ensures all interactions sync to a single contact record.

```
       [Incoming Email Received] 
                   │
                   ▼
     [Is Email Primary Address?] 
       ├───> Yes: Log to primary timeline
       └───> No: [Is Email Alternate Address?]
                   ├───> Yes: Identify Primary Contact ID ──> Log to Primary Timeline & Company
                   └───> No: Create Temporary Contact & Flag for Rep Review
```

#### Step-by-Step Logic:

1. **Incoming Email Received**: The HubSpot email inbox receiving tool detects an incoming email from `thomas.hockey@gmail.com`.
2. **Workflow Triggered**: A HubSpot workflow is triggered upon the arrival of the email.
3. **Custom Coded Action Executes**: Because HubSpot's default system only evaluates the primary email field, the workflow passes the email address to a custom JavaScript code block running on **HubSpot Operations Hub**.
4. **Alternate Email Check**: The custom script searches all contacts to check if the incoming email `thomas.hockey@gmail.com` is listed in the custom array field `alternate_emails` on any existing contact.
5. **Primary Contact Identification**: The script finds a match on the primary contact record for **Thomas** (`sales@distributor.com`).
6. **Auto-Association**: The script calls the HubSpot Association API to associate the email engagement with the primary contact record ID (`sales@distributor.com`) and the associated company record, instead of creating a new contact.
7. **CRM Timeline Update**: The email content appears on Thomas's main timeline. The sales rep can see the email and search by either `sales@distributor.com` or `thomas.hockey@gmail.com` when linking contacts to new deals.

---

### Shared Group Email Workflow

To manage shared generic emails (e.g., `orders@distributor.com`) used by multiple people, we use the "Order Desk" contact model.

#### The Setup:
1. Create a generic contact named **"Order Desk - [Company Name]"** with the primary email set to the shared address (e.g., `orders@metro-sports.com`).
2. Associate the individual contacts (e.g., *Sarah* and *Mark*) to the parent company.

#### The Communication Routing Flow:

| Email Scenario | Backend Routing Logic | Final Timeline Association |
| :--- | :--- | :--- |
| **Email received from generic address `orders@...`** | The email is automatically logged to the generic **"Order Desk"** contact timeline. | Located on the **"Order Desk"** timeline. The shared history is preserved. |
| **Sales Rep identifies individual sender (e.g., Sarah)** | The sales rep clicks the "Associate" button on the specific email card in HubSpot. | Linked to **both** the "Order Desk" contact and **Sarah’s** individual contact timeline. |
| **Email received from individual corporate email** | Auto-matched to the individual contact. | Logged strictly to the individual contact's timeline (e.g., **Mark’s** timeline). |

---

## 9. Automation & Integration Layer

The optimization system is driven by an automated backend architecture. Below is an analysis of how these components function.

### HubSpot Workflows
Standard workflows manage native, rule-based automations within HubSpot. They listen for specific criteria (e.g., a change in a property value) and trigger sequential actions.
- **Triggers**: Triggered when a new deal is created, a task is marked overdue, or a deal stage changes.
- **Task Automation**: Automatically creates follow-up tasks when a deal enters a new stage (e.g., creating a payment collection task when a deal moves to *"Quotation Approved"*).
- **Notifications**: Sends internal notifications (via email or Slack) to sales reps when a deal has been inactive for more than seven days.

---

### Custom Coded Actions
While standard workflows handle simple tasks, they cannot run complex logic like looping through database entries or executing custom code. For this, we use Custom Coded Actions.
* **What are they?** These are JavaScript (Node.js) or Python code blocks that run inside HubSpot workflows.
* **Why do we need them?** Native HubSpot workflows cannot search custom alternate email array fields during email receipt, nor can they dynamically query external systems like Zoom. Custom coded actions allow us to:
  - Match alternate email addresses to primary records using HubSpot CRM search APIs.
  - Automatically evaluate and merge duplicate records based on secondary email matches.
  - Clean and format phone numbers and text strings dynamically before saving them to the database.

---

### Operations Hub
**Operations Hub** is a premium, advanced feature set within HubSpot designed for operations teams. It is the engine that hosts and executes our custom code.

#### Operations Hub vs. Custom Coded Actions:
- **Operations Hub** is the parent platform subscription package that unlocks advanced data synchronization tools, programmable automation, and data cleansing features.
- **Custom Coded Actions** are the specific scripts written in JavaScript or Python that are executed within the Operations Hub infrastructure.

---

### API Integrations
The ecosystem connects multiple platforms using secure Application Programming Interfaces (APIs):
- **HubSpot CRM API**: Allows the system to read and write contacts, deals, tasks, and notes.
- **Zoom REST API**: Used to fetch cloud video recording files, text-based chat files, and auto-generated transcripts after a meeting.
- **Zoom Apps SDK**: A frontend library that runs inside the Zoom client, allowing the sidebar app to read active participant emails and securely display HubSpot data.
- **Webhooks**: Real-time event notifications. For example, Zoom sends a webhook to our server the instant a cloud recording finishes processing.

---

### Data Sync & Logging
To maintain data integrity and speed:
- **Real-Time Data Sync**: API calls are optimized to ensure updates (such as updating a deal stage from the Zoom sidebar) reflect in HubSpot in under two seconds.
- **Timeline Logs**: Every automated email association, Zoom recording link, or task status update is logged with a timestamp on the timeline, creating a clear audit trail.

---

## 10. User Roles & Permissions

To maintain data security, it is important to define who has access to the system.

> [!IMPORTANT]
> This is a strictly **INTERNAL CRM** optimization project. Customers and external distributors do **not** have access to the HubSpot portal, the custom Zoom sidebar, or any internal dashboards. They interact with the team normally through standard emails and Zoom meetings, completely unaware of the automation layers running in the background.

### User Roles Matrix

| User Role | Description | HubSpot Permissions | Custom Zoom App Access | Primary System Tasks |
| :--- | :--- | :--- | :--- | :--- |
| **Sales Representative** | Daily front-line sales user. | Read/Write access to assigned Contacts, Companies, Deals, and Tasks. | **Yes** (Authorized via personal OAuth login). | Uses the Call Prep Dashboard, opens the Zoom sidebar during calls, and manages deals. |
| **Sales Manager** | Oversees sales performance and pipeline accuracy. | Full read/write access to all records, pipelines, and reporting dashboards. | **Yes** (For monitoring and team support). | Reviews pipeline progress, monitors task completion times, and tracks deal velocities. |
| **AK Administrator** | Internal IT/HubSpot Admin at Athletic Knit. | Full Super-Admin rights. Access to settings, workflows, and developer accounts. | **Yes** (App administrator). | Configures pipeline stages, modifies default layouts, manages user accounts, and assists with troubleshooting. |

---

## 11. Technology Stack Analysis

The technologies used in this CRM ecosystem are modern, industry-standard, and highly secure.

| Technology Component | Type | Purpose in This Project |
| :--- | :--- | :--- |
| **HubSpot CRM** | Core Platform | The central database housing company profiles, contact directories, sales pipelines, and task lists. |
| **HubSpot REST API** | Interface | Used by custom integrations to read, write, update, and search CRM records programmatically. |
| **HubSpot CRM Extensions SDK** | Frontend Framework | A React-based framework used to build and embed the custom "Call Prep Dashboard" card on the Company Page. |
| **HubSpot Operations Hub** | Backend Engine | The automation platform that hosts and runs custom JavaScript code blocks within standard workflows. |
| **Custom Coded Actions** | Software Scripts | Node.js JavaScript scripts that execute alternate email mapping and smart association rules. |
| **Zoom REST API** | Interface | Used to fetch cloud video recording files, text-based chat files, and auto-generated transcripts after a meeting. |
| **Zoom Apps SDK** | Frontend Framework | JavaScript library used to construct and run the interactive dashboard sidebar inside the Zoom meeting client. |
| **OAuth 2.0** | Security Protocol | The industry standard for secure authorization, allowing Zoom and HubSpot to safely exchange data without sharing user passwords. |
| **Webhooks** | Event Communication | HTTP callbacks that trigger instant backend actions (e.g., alerting our script when a Zoom recording is ready). |

---

## 12. Business Benefits

Implementing this HubSpot optimization and automation ecosystem delivers clear, measurable benefits to Athletic Knit's operations:

### 1. Drastic Reduction in Prep Time
Instead of spending 5-10 minutes digging through historical data, sales representatives can review customer history and active orders in **under 2 seconds** using the Call Prep Dashboard.

### 2. Elimination of Buried Overdue Tasks
Flagging overdue tasks in red at the top of the dashboard ensures that reps never miss critical follow-ups, directly reducing the risk of lost orders due to communication delays.

### 3. Professional and Smooth Client Meetings
The custom Zoom Sidebar App keeps reps focused on the customer. By displaying history and notes inside the Zoom window, it eliminates awkward silences and window-switching.

### 4. 100% Automatic Call Documentation
Automating the capture of Zoom recordings, transcripts, and notes reduces administrative overhead for sales reps, ensuring that valuable call details are always logged.

### 5. Accurate Customer Data Records
The smart email mapping engine automatically resolves alternate emails and implements the "Order Desk" pattern for shared addresses, preventing duplicate records and keeping data clean.

### 6. Accelerated Sales Cycles
Streamlined communication, automated task tracking, and clearer pipeline visibility help sales reps close custom uniform orders faster.

---

## 13. Final Outcome

With the completion of this deployment, Athletic Knit will transition from a manual CRM system to an automated, intelligent sales workspace. 

```
                                HUBSPOT COMPANY PAGE
   ┌───────────────────────────────────────────────────────────────────────────┐ │  [Call Prep Card] ──> Instantly surfaces active deals & overdue taskcounts │    [Filtered Tasks] ──> Overdue items listed first, completed items hidden│    [Clean Deals]    ──> Focuses on active orders,sortedby value and urgency  │
   └───────────────────────────────────┬─────────────────────────────────────────┘
                                       │ (Start Zoom Call)
                                       ▼
                              ZOOM CRM SIDEBAR APP
   ┌───────────────────────────────────────────────────────────────────────────┐
   │  [Client Info]    ──> Displays primary contact details history             │
   │  [Meeting Notes]  ──> Rep takes notes directly inside the Zoom window       │
   │  [Post-Call Log]  ──> Automatically attaches MP4 recording transcripts     │
   └───────────────────────────────────┬───────────────────────────────────────┘
                                       │ (Email Received)
                                       ▼
                             SMART EMAIL ENGINE
   ┌─────────────────────────────────────────────────────────────────────────────┐
   │  [Alternate Map]  ──> Resolves alternate addresses back to primary contact  │
   │  [Order Desk]     ──> Handles shared inboxes without creating duplicates     │
   └─────────────────────────────────────────────────────────────────────────────┘
```

Sales representatives will no longer struggle with CRM complexity. Every time they open a customer profile, the system presents them with a clear, organized summary of outstanding tasks and active opportunities, helping them build stronger customer relationships and drive business growth.

---

## 14. Beginner-Friendly Summary

### What is the client's goal?
Athletic Knit sells custom sports uniforms (like team hockey jerseys) in bulk to schools and sports distributors. Because these orders are custom-made, sales representatives talk to customers frequently via email and Zoom. The sales reps use a system called **HubSpot CRM** to track these conversations, deals, and tasks. However, the system is currently cluttered with old information, making it difficult for reps to find active details quickly.

### What systems are involved?
1. **HubSpot CRM**: The software where customer records, deals, and tasks are stored.
2. **Zoom**: The video calling software used to discuss design details with customers.
3. **Email**: The communication method used by customers (sometimes using multiple or shared email addresses).

### What will the developers build?
- **A Simplified Customer Page (Call Prep View)**: A clean screen in HubSpot that hides old, completed tasks and shows active orders and overdue tasks at the very top. Overdue tasks will be highlighted in bright red so they are impossible to miss.
- **A Zoom Sidebar App**: An interactive panel that opens inside Zoom during a call, showing the rep the customer's history and active deals so they don't have to switch windows.
- **An Automated Recording Saver**: A script that automatically saves Zoom call recordings and transcripts directly to the customer's profile in HubSpot after the call ends.
- **A Smart Email Connector**: An automated script that recognizes if a customer sends an email from a personal address (like `thomas@gmail.com`) instead of their work address, and automatically links it to their primary customer profile to keep their communication history in one place.

### How will this improve the business?
This system removes manual administration work for the sales representatives. Reps no longer have to spend minutes searching for notes, copying and pasting Zoom links, or merging duplicate customer accounts. Everything they need to know is organized automatically, helping them deliver faster, more professional customer service and secure more uniform orders.
