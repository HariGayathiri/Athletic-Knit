# HubSpot CRM Optimization & Workflow Steps

This guide provides an interactive, step-by-step breakdown of the optimized sales and automation workflows designed for **Athletic Knit**. It combines real-time mockup screens, system diagrams, and structured procedural steps for sales representatives and developers.

---

## Call Prep Dashboard Mockup
Below is the modern, dark-themed glassmorphism interface mockup designed to keep the sales representatives focused during call preparations:

![Athletic Knit HubSpot Call Prep Mockup](file:///d:/Hari%20Gayathiri/US%20Projects/Athletic%20Knit/hubspot_call_prep_mockup.png)

---

## Ecosystem Architecture Diagram
Below is a high-level visual blueprint of the three integrated pillars forming the HubSpot CRM Optimization & Zoom Integration ecosystem:

![HubSpot Optimization Ecosystem Architecture Diagram](file:///d:/Hari%20Gayathiri/US%20Projects/Athletic%20Knit/hubspot_architecture_diagram.png)

---

## 1. The Core Sales Workflow (Call Prep)

### Business Goal:
Allow sales representatives to instantly answer, *"What should I talk to this customer about?"* in under 2 seconds. This workflow hides completed clutter, highlights overdue items, and prioritizes active, high-value opportunities.

### Workflow System Diagram:
```mermaid
graph TD
    Rep[Sales Rep Opens Company Page] --> Filter{Ecosystem Applied}
    Filter -->|1. Exclude| ClosedDeals[Hide Closed Deals]
    Filter -->|2. Exclude| CompletedTasks[Hide Completed Tasks]
    Filter -->|3. Sort & Flags| OverdueTasks[Overdue Tasks Highlighted in Red]
    
    ClosedDeals --> CombinedView[Unified Call Prep Screen]
    CompletedTasks --> CombinedView
    OverdueTasks --> CombinedView
    
    CombinedView --> Action[Rep Calls Client with Total Context]
    
    style Rep fill:#e0f2fe,stroke:#1e40af,color:#000
    style OverdueTasks fill:#fee2e2,stroke:#ef4444,color:#000
    style CombinedView fill:#dcfce7,stroke:#22c55e,color:#000
```

### Step-by-Step Procedural Guide:

1. **Access the Record**: The sales representative navigates to the parent Company page in HubSpot (e.g., *St. Jude High School*).
2. **Review the Overdue Banner**: The rep immediately checks the **Red Call Prep Alert** at the top of the center panel:
   - If a red count badge is present (e.g., `⚠️ 2 Overdue Tasks`), these tasks must be addressed first on the call.
   - Example tasks: *"Collect 50% jersey deposit"* or *"Approve artwork files"*.
3. **Inspect the Active Pipeline**: The rep moves down to the *Active Deals* card:
   - No historical orders (dating back to 2022) are shown.
   - The active jersey deal is listed at the top, sorted automatically by the closest closing date and highest deal value.
4. **Pre-Set Column Check**: The rep reviews the clean, 5-column preset view (`Deal Name`, `Amount`, `Close Date`, `Stage`, `Owner`), avoiding any horizontal or vertical page scrolling.
5. **Execute Call**: The rep dials the client, leading the conversation directly with active deal updates and urgent follow-ups.

---

## 2. Zoom Integration Workflow

### Business Goal:
Eliminate rep window-switching during visual design discussions and automatically secure call recordings, chat notes, and full transcripts onto the customer's CRM timeline.

### Workflow System Diagram:
```mermaid
sequenceDiagram
    autonumber
    actor Rep as Sales Representative
    participant HubSpot as HubSpot CRM
    participant Zoom as Zoom Sidebar App
    participant Webhook as Webhook & Middleware
    
    Rep->>HubSpot: Click "Start Zoom Meeting"
    HubSpot->>Zoom: Launch Call & Load SDK Sidebar
    Zoom->>HubSpot: Fetch Contact Context (APIs)
    HubSpot-->>Zoom: Display Active Deals, Notes, Sizing Mockups
    Rep->>Zoom: Hold Call & Log Notes in Sidebar
    Rep->>HubSpot: Meeting Ends (Webhook Triggered)
    Webhook->>HubSpot: Log MP4 Recording, Text Transcript, & Notes to Deal Timeline
```

### Step-by-Step Procedural Guide:

1. **Initiate the Meeting**: The sales rep clicks the *"Start Zoom Meeting"* button directly from the HubSpot contact timeline.
2. **Launch the CRM Sidebar**: Inside the Zoom client, the rep clicks the *Athletic Knit CRM* panel. The **Zoom Apps SDK** initializes.
3. **Automatic Context Query**: The sidebar detects the participant's email, queries HubSpot's REST APIs, and displays:
   - Associated company details.
   - Active uniform deals.
   - Sizing chart logs and the three most recent call history notes.
4. **Conduct and Log**: The rep reviews artwork mockups with the client, logging changes and saving notes directly inside the Zoom sidebar interface.
5. **Automatic Post-Call Archiving**:
   - The meeting concludes.
   - Zoom's cloud recording processes, triggering a secure webhook to our server.
   - The script downloads the call audio/video link and written transcripts, logging them directly to the associated HubSpot Deal timeline.

---

## 3. Smart Email Association Workflow

### Business Goal:
Automatically route emails sent from alternate personal addresses (e.g., `thomas.jersey@gmail.com`) or communal office mailboxes (e.g., `orders@...`) to the primary, clean contact records.

### Workflow System Diagram:
```mermaid
graph TD
    Email[Incoming Email Arrives] --> MatchPrimary{Is Address Primary Email?}
    MatchPrimary -->|Yes| SyncDirect[Log to Primary Timeline]
    MatchPrimary -->|No| QueryAlt[Query Alternate Emails Array]
    
    QueryAlt -->|Match Found| SyncAlt[Map to Primary Contact ID] --> LogTimeline[Log to Unified Timeline]
    QueryAlt -->|No Match| GenDesk{Is Email Shared Group Inbox?}
    
    GenDesk -->|Yes| LogDesk[Route to Generic 'Order Desk' Record]
    GenDesk -->|No| CreateTmp[Create Temporary Contact & Flag for Rep]
    
    style Email fill:#f1f5f9,stroke:#64748b,color:#000
    style MatchPrimary fill:#e0f2fe,stroke:#1e40af,color:#000
    style SyncAlt fill:#dcfce7,stroke:#22c55e,color:#000
    style LogDesk fill:#fee2e2,stroke:#ef4444,color:#000
```

### Step-by-Step Procedural Guide:

#### A) Managing Alternate Emails (One Person, Multiple Accounts)
1. **Email Arrival**: Thomas emails the rep regarding his school uniform details from his personal account (`thomas@gmail.com`).
2. **Operations Hub Interception**: Rather than creating a duplicate contact, an automated **HubSpot Operations Hub script** triggers.
3. **Database Array Query**: The script searches for `thomas@gmail.com` within the custom `Alternate Email` lists of all contacts.
4. **Primary Record Matching**: The script matches the email to Thomas’s primary corporate account (`sales@distributor.com`).
5. **Timeline Sync**: The system links the email message directly to Thomas's primary record timeline and associated active deals.

#### B) Managing Shared mailboxes (e.g., orders@company.com)
1. **Order Desk Creation**: The admin creates a generic HubSpot contact called *"Order Desk - [Company Name]"* for communal inboxes.
2. **Log Generic Activity**: All automated purchase orders sent to `orders@...` route to this centralized timeline.
3. **Cross-Association**: The sales rep reviews the incoming thread on the Order Desk page. Upon identifying the sender (e.g., *Sarah*), the rep clicks **Associate** on the email card to link it to Sarah's individual profile in one click.

---

## 4. Four-Week Implementation Checklist

| Phase / Week | Focus Area | Deliverables | Key Technical Stack |
| :--- | :--- | :--- | :--- |
| **Week 1** | CRM View Optimization | Cleaned Company Pages, overdue chronological sorting, stage filters. | HubSpot CRM Settings |
| **Week 2** | UI Dashboard Build | React-based visual Call Prep cards with red overdue badges. | React, HubSpot CRM Extensions SDK |
| **Week 3** | Integration & Code | Custom Zoom App, Operations Hub smart email routing scripts. | Zoom Apps SDK, Node.js, Webhooks |
| **Week 4** | Testing & Rollout | Sandboxed UAT with reps, team training, final deployment, SOP cards. | Sandbox testing, User training |
