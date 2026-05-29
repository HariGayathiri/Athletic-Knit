# Athletic Knit – HubSpot CRM Optimization & Automation Ecosystem
## MODULE 01 · Executive Summary
### Enterprise CRM Transformation Initiative

---

> **Document Classification:** Executive Deliverable — Confidential  
> **Module Version:** 1.0  
> **Prepared By:** CRM Solutions Architecture & PMO Practice  
> **Project Sponsor:** Athletic Knit Leadership  
> **Last Updated:** 2025  
> **Document Status:** APPROVED FOR DISTRIBUTION

---

## TABLE OF CONTENTS

1. [Executive Overview](#1-executive-overview)
2. [Business Objective](#2-business-objective)
3. [Current State Analysis](#3-current-state-analysis)
4. [Future State Vision](#4-future-state-vision)
5. [Transformation Architecture Overview](#5-transformation-architecture-overview)
6. [System Components Summary](#6-system-components-summary)
7. [API & Integration Layer Summary](#7-api--integration-layer-summary)
8. [Automation Logic Overview](#8-automation-logic-overview)
9. [Data Flow Summary](#9-data-flow-summary)
10. [User Interaction Flow Summary](#10-user-interaction-flow-summary)
11. [Implementation Plan Summary](#11-implementation-plan-summary)
12. [Technical Dependencies](#12-technical-dependencies)
13. [Risks & Mitigations](#13-risks--mitigations)
14. [Governance Framework](#14-governance-framework)
15. [Operational Notes](#15-operational-notes)
16. [Developer Notes](#16-developer-notes)
17. [PMO Tracking Notes](#17-pmo-tracking-notes)
18. [Real-Time Example Scenarios](#18-real-time-example-scenarios)
19. [Final Business Outcome](#19-final-business-outcome)

---

## 1. Executive Overview

### 1.1 Initiative Summary

Athletic Knit is undertaking a comprehensive, enterprise-grade transformation of its internal HubSpot CRM ecosystem. This initiative is not a minor configuration update — it is a full-scale CRM modernization program that encompasses customer relationship data architecture, sales productivity tooling, real-time communication integration, intelligent workflow automation, and React-based custom UI development.

The transformation addresses a core, mission-critical challenge facing Athletic Knit's sales organization today: **sales representatives do not have a reliable, fast, or centralized way to understand what to talk about with any given customer before, during, or after a call.**

This problem cascades across every layer of the sales operation:

- Sales reps waste pre-call preparation time navigating cluttered, poorly structured HubSpot company and contact records
- Completed and overdue tasks pollute the CRM task views, making it difficult to identify what requires immediate action
- Deal pipelines lack dynamic, priority-based visibility
- The Zoom communication layer is disconnected from CRM context — reps join customer calls without live CRM intelligence surfaced in their Zoom sidebar
- Dual email addresses (personal and group/shared) for the same contact cause contact association failures, split conversation histories, and broken automation triggers
- Shared group email inboxes (e.g., `orders@client.com`) create duplicate contacts and corrupt data quality
- Manual CRM workflows that should be automated consume AK Admin and Sales Rep time daily

The Athletic Knit HubSpot CRM Optimization & Automation Ecosystem is designed to eliminate every one of these friction points through a structured, phased, enterprise-grade implementation program.

---

### 1.2 The North Star Objective

> **"Sales reps should instantly understand what to talk about with any customer."**

This single sentence defines the ultimate outcome of the entire program. Every module, every workflow, every API integration, every React component, and every automation rule within this ecosystem exists to serve this objective. It is the lens through which every design decision must be evaluated.

---

### 1.3 Program Scope at a Glance

| Domain | Scope Summary |
|---|---|
| **CRM Architecture** | Company Page optimization, Contact enrichment, Deal pipeline restructuring |
| **Call Prep Intelligence** | React-based Call Prep Dashboard surfacing real-time deal, task, and contact data |
| **Zoom Integration** | Zoom CRM Extension Sidebar delivering live HubSpot context inside active Zoom meetings |
| **Email Resolution** | Dual Email Resolution System — smart routing of personal vs. shared group emails |
| **Workflow Automation** | Operations Hub-powered automation for task management, contact association, and data sync |
| **Custom Coded Actions** | HubSpot Operations Hub custom coded actions written in Node.js for advanced logic |
| **API Integration Layer** | HubSpot API + Zoom API + OAuth architecture for secure, bidirectional data exchange |
| **Governance & PMO** | Sprint planning, delivery tracking, UAT governance, and deployment orchestration |

---

### 1.4 Program Stakeholders

| Role | Name / Group | Responsibility |
|---|---|---|
| **Project Sponsor** | Athletic Knit Leadership | Strategic direction, final approvals |
| **CRM Administrator** | AK Admins | HubSpot configuration, workflow deployment, data management |
| **End Users** | Sales Reps / Sales Team | Daily CRM usage, feedback, UAT participation |
| **Solutions Architect** | Implementation Team | Technical design, API architecture, React development |
| **PMO Lead** | Project Management Office | Delivery tracking, sprint governance, risk management |
| **QA Lead** | QA / Testing Team | UAT planning, test case execution, deployment sign-off |

---

## 2. Business Objective

### 2.1 Strategic Business Problem

Athletic Knit's sales team operates in a relationship-intensive, high-volume B2B custom apparel sales environment. Customer relationships span years, involve recurring orders, and require a nuanced understanding of account history, open deals, pending tasks, and communication context.

The current HubSpot CRM ecosystem fails to surface this intelligence at the moment sales reps need it most: **immediately before and during customer conversations.**

The business consequences of this gap are measurable and significant:

| Business Problem | Impact |
|---|---|
| Sales reps spend 10–20 minutes pre-call preparing manually | Lost selling time, reduced call volume |
| Cluttered task views with completed/overdue items mixed together | Missed follow-ups, damaged customer relationships |
| No unified contact intelligence view | Reps ask customers questions they already answered — trust erosion |
| Zoom calls disconnected from CRM | No live CRM context during calls, post-call logging is manual |
| Dual email failures | Broken email thread associations, duplicate contacts, corrupted automation |
| Shared group email conflicts | Wrong contacts auto-created, CRM data quality degraded |
| Manual workflow steps | AK Admin overhead, delay in CRM data accuracy |

---

### 2.2 Business Objectives by Stakeholder

**Sales Reps**

- Reduce pre-call preparation time from 10–20 minutes to under 60 seconds
- Eliminate completed task clutter from active task views
- Surface the 3–5 most critical customer intelligence points before every call
- Access live CRM context during Zoom calls without switching applications

**Sales Team Leadership**

- Improve deal pipeline visibility and stage-based prioritization
- Increase deal conversion rates through better-prepared sales interactions
- Reduce CRM data quality issues that generate mis-routed leads
- Gain reliable reporting on sales activity through clean, automated data entry

**AK Admins**

- Automate repetitive CRM data management tasks currently performed manually
- Eliminate dual email contact association failures through intelligent routing logic
- Implement shared group email handling that prevents duplicate contact creation
- Establish a governed, maintainable CRM automation architecture

---

### 2.3 Business Value Framework

```
┌─────────────────────────────────────────────────────────────────┐
│              ATHLETIC KNIT CRM BUSINESS VALUE FRAMEWORK          │
├─────────────────────┬───────────────────────────────────────────┤
│  PRODUCTIVITY GAINS │  Pre-call prep: 20min → <60sec            │
│                     │  Task clarity: Instant visibility          │
│                     │  Deal intelligence: Always current         │
├─────────────────────┼───────────────────────────────────────────┤
│  DATA QUALITY GAINS │  Email association accuracy: +95%          │
│                     │  Duplicate contacts: Eliminated            │
│                     │  CRM data freshness: Real-time             │
├─────────────────────┼───────────────────────────────────────────┤
│  AUTOMATION GAINS   │  Manual admin tasks: -70%                 │
│                     │  Workflow error rate: Near zero            │
│                     │  Contact association: Fully automated      │
├─────────────────────┼───────────────────────────────────────────┤
│  REVENUE IMPACT     │  More calls/day per rep                    │
│                     │  Higher deal close rates                   │
│                     │  Faster customer response times            │
└─────────────────────┴───────────────────────────────────────────┘
```

---

## 3. Current State Analysis

### 3.1 Current State Architecture

The existing HubSpot CRM at Athletic Knit is a standard out-of-the-box configuration augmented by ad-hoc customization over time. It has not undergone a structured optimization or architecture review. The result is a system that technically functions but operationally underserves its users.

```
┌─────────────────────────────────────────────────────────────────┐
│                  CURRENT STATE — ATHLETIC KNIT CRM               │
│                                                                   │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────┐   │
│  │  HubSpot     │    │  Zoom        │    │  Email           │   │
│  │  CRM         │    │  (Standalone)│    │  (Gmail/Outlook) │   │
│  │              │    │              │    │                  │   │
│  │  ● Contacts  │    │  ● Calls     │    │  ● Personal addr │   │
│  │  ● Companies │    │  ● No CRM    │    │  ● Group addr    │   │
│  │  ● Deals     │    │    context   │    │  ● No smart      │   │
│  │  ● Tasks     │    │              │    │    routing       │   │
│  │  ● Activities│    │  [ISOLATED]  │    │  [UNRESOLVED]    │   │
│  │              │    │              │    │                  │   │
│  └──────┬───────┘    └──────────────┘    └──────────────────┘   │
│         │                                                         │
│         ▼                                                         │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  PAIN POINTS LAYER                                        │   │
│  │                                                           │   │
│  │  ✗ Cluttered task views (completed + overdue mixed)       │   │
│  │  ✗ No pre-call intelligence dashboard                     │   │
│  │  ✗ No Zoom ↔ CRM context bridge                          │   │
│  │  ✗ Dual email contact association failures                │   │
│  │  ✗ Shared group email duplicate contacts                  │   │
│  │  ✗ Manual workflow steps consuming admin time             │   │
│  │  ✗ No smart deal prioritization                           │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

### 3.2 Current State Pain Point Inventory

#### Pain Point 1: Completed Task Clutter

**What is happening:** HubSpot task views display all tasks — active, overdue, and completed — in a combined, undifferentiated list. Sales reps must manually scroll through hundreds of completed tasks to identify what actually needs action today.

**Business impact:** Reps spend 5–10 minutes per day triaging task views. Critical follow-up tasks are missed because they are buried. This directly reduces outbound activity volume and increases customer churn risk.

**Root cause:** No active task filtering rule, no automated completed-task archiving, no priority-based task surfacing logic exists in the current configuration.

---

#### Pain Point 2: Overdue Task Invisibility

**What is happening:** Overdue tasks — tasks that passed their due date without completion — are not visually distinguished from upcoming tasks in current views. There is no alert, escalation, or priority elevation triggered when a task becomes overdue.

**Business impact:** Sales reps and managers cannot determine at a glance which customer follow-ups are critically overdue. Deals stall and customers fall through the cracks.

**Root cause:** No overdue task detection workflow, no visual priority indicator configuration, and no automated notification system for overdue task escalation exists.

---

#### Pain Point 3: Poor Deal Prioritization

**What is happening:** The HubSpot deal pipeline is a flat list of deals without dynamic prioritization, stage-based sorting, or deal health scoring. All deals appear with equal visual weight regardless of their close probability, deal stage age, or strategic value.

**Business impact:** Sales reps work deals in the order they appear rather than the order of strategic priority. High-value deals that need attention go unnoticed. Pipeline forecasting is unreliable.

**Root cause:** No deal scoring configuration, no pipeline views with intelligent sorting, and no automation rules to surface or escalate stale deals.

---

#### Pain Point 4: Zoom ↔ CRM Visibility Gap

**What is happening:** When a sales rep joins a Zoom call with a customer, HubSpot CRM data is completely invisible inside the Zoom interface. The rep must switch back and forth between Zoom and HubSpot to reference customer information — or, more commonly, relies on memory.

**Business impact:** Call quality degrades when reps cannot reference account history, open deals, or pending tasks in real time. Post-call CRM logging is performed from memory, reducing accuracy. Pre-call prep time increases to compensate for the in-call gap.

**Root cause:** No Zoom CRM Extension (sidebar application) has been built or deployed. The Zoom Developer SDK, which enables custom sidebar applications inside Zoom meetings, has not been utilized.

---

#### Pain Point 5: Dual Email Contact Association Failures

**What is happening:** Many Athletic Knit customers have both a personal work email address (e.g., `john.smith@company.com`) and a shared role-based email address that they also use (e.g., `orders@company.com`). When emails arrive from either address, HubSpot's native email association logic cannot reliably match them to the correct contact record.

**What breaks:** Emails are either associated with the wrong contact, create a duplicate contact, or fail to associate at all — landing as orphaned activities in HubSpot.

**Business impact:** Email conversation history is fragmented across multiple records. Automation workflows triggered by email activity fire incorrectly or fail to fire. Sales reps see incomplete communication histories, making customer context unreliable.

**Root cause:** HubSpot's native email association logic matches emails primarily on the `From:` email address. When a customer sends from two different addresses, HubSpot does not automatically understand they are the same person unless an explicit secondary email is registered on the contact record — which is not being done systematically.

---

#### Pain Point 6: Shared Group Email Conflicts

**What is happening:** Shared group email addresses (e.g., `orders@company.com`, `info@company.com`, `team@company.com`) are used by multiple people at a customer's company. When these addresses send emails to Athletic Knit and HubSpot processes them, the system creates new contacts using the group email address as the identifier.

**What breaks:** A contact record is created for `orders@company.com` that is not a real person. This contact contaminates the company record, creates false contact counts, and may trigger automation rules designed for real contacts.

**Business impact:** CRM data quality degrades over time. Reports are unreliable. Automation misfires. Admin time is consumed cleaning up false contacts.

**Root cause:** No shared/group email detection and suppression logic exists. HubSpot processes all inbound emails uniformly regardless of whether the sender is an individual or a role-based group address.

---

#### Pain Point 7: Manual Workflow Inefficiencies

**What is happening:** AK Admins perform several recurring CRM data management tasks manually that could be automated:

- Manually associating contacts with companies after email mismatches
- Manually archiving completed tasks
- Manually updating deal stages based on activity
- Manually reviewing and merging duplicate contacts
- Manually logging Zoom call outcomes into HubSpot

**Business impact:** Admin overhead is high and error-prone. Data latency — the time between a real-world event and its reflection in the CRM — is measured in hours or days rather than seconds. Automation that could protect data quality runs too late or not at all.

**Root cause:** HubSpot Workflows and Operations Hub capabilities have not been architected to handle these use cases. Custom coded actions, which enable advanced automation logic beyond HubSpot's native capabilities, have not been implemented.

---

### 3.3 Current State Technology Inventory

| Component | Current State | Status |
|---|---|---|
| HubSpot CRM | Active, standard config | In Use — Under-Optimized |
| HubSpot Workflows | Minimal — basic sequences only | In Use — Under-Utilized |
| HubSpot Operations Hub | Not configured | Not Active |
| HubSpot CRM Extensions (React) | Not implemented | Not Built |
| Zoom Integration | No CRM integration | Not Connected |
| Zoom Sidebar App | Does not exist | Not Built |
| Dual Email Resolution | Not configured | Not Implemented |
| Shared Email Handling | Not configured | Not Implemented |
| Custom Coded Actions | Not implemented | Not Built |
| Call Prep Dashboard | Does not exist | Not Built |
| Company Page Optimization | Minimal custom fields | Partially Done |

---

## 4. Future State Vision

### 4.1 Future State Architecture Overview

The future state transforms Athletic Knit's CRM from a passive data repository into an **active, intelligent sales productivity engine**. Every component is designed around a single principle: **put the right customer intelligence in front of the right person at the right moment, automatically.**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│               FUTURE STATE — ATHLETIC KNIT CRM ECOSYSTEM                     │
│                                                                               │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                     INTELLIGENCE LAYER                                │   │
│  │  Call Prep Dashboard  │  Zoom Sidebar App  │  Company Page Dashboard  │   │
│  │  (React Extension)    │  (Zoom SDK)        │  (Optimized Properties)  │   │
│  └───────────────────────┴───────────────────┴──────────────────────────┘   │
│                                    │                                          │
│                                    ▼                                          │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                    AUTOMATION ENGINE LAYER                            │   │
│  │   Operations Hub  │  Custom Coded Actions  │  Workflow Automation     │   │
│  │   (Node.js Logic) │  (Advanced Rules)      │  (Trigger-Based)        │   │
│  └───────────────────┴────────────────────────┴─────────────────────────┘   │
│                                    │                                          │
│                                    ▼                                          │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                    INTEGRATION & API LAYER                            │   │
│  │   HubSpot API      │  Zoom API / SDK        │  Email Routing Layer    │   │
│  │   (REST + Webhooks)│  (OAuth 2.0)           │  (Dual Email Logic)     │   │
│  └───────────────────┴────────────────────────┴─────────────────────────┘   │
│                                    │                                          │
│                                    ▼                                          │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                    DATA FOUNDATION LAYER                              │   │
│  │   Contact Records   │  Company Records   │  Deal Records              │   │
│  │   (Enriched)        │  (Optimized)       │  (Scored + Prioritized)    │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

### 4.2 Future State Capability Map

| Current Capability | Future Capability | Delta |
|---|---|---|
| Manual pre-call prep (20 min) | Call Prep Dashboard loads in 3 sec | **-95% time** |
| Mixed task view (active + completed) | Smart filtered task panel (active only, prioritized) | **Clarity restored** |
| No Zoom CRM context | Zoom Sidebar with live deal + task + contact data | **New capability** |
| Dual email association failures | Automated dual email resolver with secondary address matching | **Data integrity restored** |
| Shared group email creates fake contacts | Group email detection + suppression workflow | **Data quality protected** |
| Manual contact association | Automated smart contact association via Operations Hub | **Admin time saved** |
| No deal scoring | Automated deal health scoring + priority flags | **Pipeline intelligence** |
| Manual Zoom call logging | Auto-log Zoom calls to HubSpot via webhook | **Activity accuracy improved** |
| Basic HubSpot company page | Optimized page with deal summary, tasks, key contacts | **Sales context improved** |

---

### 4.3 Future State Design Principles

| Principle | Description |
|---|---|
| **Intelligence First** | Every UI surface should proactively surface relevant intelligence rather than waiting for a rep to go find it |
| **Zero Manual Burden** | Any data operation a human currently performs manually that can be automated, must be automated |
| **Data Integrity by Design** | Contact association, email routing, and record creation logic must enforce data quality at the point of entry |
| **Real-Time Context Everywhere** | CRM intelligence must be available in every channel where sales reps work — including Zoom |
| **Composable Architecture** | Every component should be independently deployable, testable, and maintainable |
| **Governed Automation** | All automation must be documented, monitored, and governed — no orphaned workflows |

---

## 5. Transformation Architecture Overview

### 5.1 High-Level Architecture Diagram

```mermaid
graph TB
    subgraph "USER LAYER"
        SR[Sales Reps]
        SA[Sales Admins]
        AK[AK Admins]
    end

    subgraph "INTELLIGENCE SURFACES"
        CPD[Call Prep Dashboard\nReact CRM Extension]
        ZSA[Zoom Sidebar App\nZoom SDK]
        COP[Company Page\nOptimized Layout]
    end

    subgraph "AUTOMATION ENGINE"
        OPH[Operations Hub\nWorkflow Automation]
        CCA[Custom Coded Actions\nNode.js]
        WFA[Workflow Automation\nTrigger Rules]
    end

    subgraph "INTEGRATION LAYER"
        HSAPI[HubSpot REST API\nv3]
        ZAPI[Zoom API\nOAuth 2.0]
        WAPI[Webhook Layer\nInbound/Outbound]
    end

    subgraph "DATA FOUNDATION"
        CT[Contact Records]
        CO[Company Records]
        DE[Deal Records]
        TA[Task Records]
        EM[Email Activities]
    end

    subgraph "EMAIL RESOLUTION ENGINE"
        DER[Dual Email Resolver]
        GED[Group Email Detector]
        SCA[Smart Contact Associator]
    end

    SR --> CPD
    SR --> ZSA
    SA --> COP
    AK --> OPH

    CPD --> HSAPI
    ZSA --> ZAPI
    ZSA --> HSAPI
    COP --> HSAPI

    OPH --> CCA
    OPH --> WFA
    WFA --> WAPI
    CCA --> HSAPI

    HSAPI --> CT
    HSAPI --> CO
    HSAPI --> DE
    HSAPI --> TA
    HSAPI --> EM

    EM --> DER
    DER --> GED
    GED --> SCA
    SCA --> CT

    style CPD fill:#2E86AB,color:#fff
    style ZSA fill:#2E86AB,color:#fff
    style COP fill:#2E86AB,color:#fff
    style OPH fill:#A23B72,color:#fff
    style CCA fill:#A23B72,color:#fff
    style DER fill:#F18F01,color:#fff
    style GED fill:#F18F01,color:#fff
    style SCA fill:#F18F01,color:#fff
```

---

### 5.2 Integration Architecture Sequence

```mermaid
sequenceDiagram
    participant SR as Sales Rep
    participant CPD as Call Prep Dashboard
    participant HSAPI as HubSpot API
    participant ZOOM as Zoom SDK
    participant OPS as Operations Hub
    participant EMAIL as Email Router

    Note over SR,EMAIL: PRE-CALL PREPARATION FLOW

    SR->>CPD: Opens Company/Contact record
    CPD->>HSAPI: GET /contacts/{id}/associations
    CPD->>HSAPI: GET /deals?contactId={id}&stage=open
    CPD->>HSAPI: GET /engagements/tasks?contactId={id}&status=active
    HSAPI-->>CPD: Returns enriched contact + deal + task data
    CPD-->>SR: Renders Call Prep Intelligence Panel

    Note over SR,EMAIL: DURING-CALL ZOOM INTEGRATION FLOW

    SR->>ZOOM: Joins Zoom meeting
    ZOOM->>HSAPI: Lookup contact by email
    HSAPI-->>ZOOM: Returns contact record
    ZOOM-->>SR: Renders CRM Sidebar with live data

    Note over SR,EMAIL: EMAIL ASSOCIATION FLOW

    EMAIL->>OPS: Inbound email received
    OPS->>OPS: Detect personal vs. group address
    OPS->>HSAPI: Match email to contact (primary + secondary)
    HSAPI-->>OPS: Contact match result
    OPS->>HSAPI: Associate email to correct contact record
```

---

## 6. System Components Summary

### 6.1 Component Inventory

> **Note for Readers:** Each component listed below has its own dedicated documentation module. This section provides a high-level summary for executive orientation purposes.

---

#### Component 1: Company Page Optimization

**What it is:** A restructured HubSpot Company record layout that surfaces the most critical account intelligence fields at the top of the page, replacing the default field-heavy, unorganized layout.

**Business value:** Sales reps and admins can assess an account in under 10 seconds without scrolling.

**Key capabilities:**
- Priority contact display (primary buyer, billing contact)
- Active deal summary panel
- Recent activity timeline (last 30 days)
- Open task count with priority indicators
- Account tier and segment classification

---

#### Component 2: Call Prep Dashboard (React CRM Extension)

**What it is:** A React-based custom CRM Extension card embedded directly into the HubSpot contact or company record. It aggregates and renders the most relevant pre-call intelligence — open deals, active tasks, recent communications, and relationship summary — in a single, scannable panel.

**Business value:** Pre-call prep time reduced from 20 minutes to under 60 seconds.

**Key capabilities:**
- Real-time deal stage summary (open deals, pipeline value, days in stage)
- Active task list (filtered to non-completed only, sorted by priority)
- Last communication summary (last email date, last call date, last meeting date)
- Recent order history reference
- Key talking points — auto-generated from deal + task context

---

#### Component 3: Zoom Integration Architecture

**What it is:** A bidirectional integration between Zoom and HubSpot that (a) automatically logs Zoom call metadata (date, duration, participants) into HubSpot as Call activity records, and (b) provides a live CRM data feed to the Zoom Sidebar Application.

**Business value:** Zoom calls are automatically recorded in HubSpot, eliminating manual call logging. Reps have CRM context during calls without leaving Zoom.

**Key capabilities:**
- Zoom webhook → HubSpot call activity creation (auto-log)
- OAuth 2.0 secure authentication between Zoom and HubSpot
- Bidirectional data flow: Zoom reads HubSpot contact + deal data in real time
- Post-call: Zoom meeting metadata stored against HubSpot contact record

---

#### Component 4: Zoom Sidebar Application

**What it is:** A custom Zoom App built using the Zoom Developer SDK that renders a CRM intelligence panel inside the Zoom meeting interface. When a rep joins a call, the sidebar automatically identifies the customer (by matching Zoom participant email to HubSpot contact) and displays their CRM profile.

**Business value:** Sales reps never need to leave Zoom to reference customer CRM data during a call.

**Key capabilities:**
- Auto-identify customer from Zoom participant list
- Display: Company name, contact name, deal stage, open tasks, last communication
- Quick-action buttons: Log note, mark task complete, update deal stage — directly from Zoom
- Post-call summary prompt: Surface action items to log before the call ends

---

#### Component 5: Dual Email Resolution System

**What it is:** An Operations Hub-powered automation system that intelligently resolves the problem of a single contact having two email addresses — a personal address and a shared role-based address — and ensures all emails from both addresses are correctly associated with the single, correct contact record.

**Business value:** Eliminates fragmented email history, prevents duplicate contacts, and ensures automation triggers fire correctly regardless of which email address a customer uses.

**Key capabilities:**
- Secondary email registration: When a contact's shared email is detected, it is registered as a secondary email on their contact record
- Email-to-contact matching: Inbound emails matched against both primary and secondary email fields
- Duplicate detection: If a contact is created for a shared email that already has an owner, auto-merge or suppress
- Notification: AK Admin notified when a new dual-email match is detected for review

---

#### Component 6: Shared Group Email Management System

**What it is:** An Operations Hub workflow that detects when an inbound email originates from a known shared group email address pattern (e.g., `orders@`, `info@`, `team@`, `hello@`, `admin@`) and applies a suppression or routing rule to prevent the creation of a fake contact record.

**Business value:** Eliminates the contamination of CRM contact data with role-based, non-personal email addresses.

**Key capabilities:**
- Pattern-based group email detection (configurable suppression list)
- Route group emails to parent company record (not contact record)
- Alert AK Admin when a group email address triggers the detection rule
- Allow manual override: Admin can promote a group email to a real contact if warranted

---

#### Component 7: Operations Hub Automation Engine

**What it is:** A suite of HubSpot Operations Hub workflows and custom coded actions that automate recurring CRM data management tasks previously performed manually by AK Admins or Sales Reps.

**Business value:** Reduces manual admin overhead by an estimated 70%, improves data freshness, and removes human error from routine CRM operations.

**Key capabilities:**
- Automated task archiving (completed tasks moved to archived state automatically)
- Overdue task detection and escalation (overdue tasks flagged and assigned priority)
- Contact-to-company smart association (contacts auto-matched to their parent company via domain)
- Deal stage health scoring (deals calculate a staleness score based on time-in-stage)
- Post-call activity logging (Zoom webhook → HubSpot call record creation)

---

#### Component 8: Custom Coded Actions

**What it is:** Node.js custom code blocks deployed within HubSpot Operations Hub workflows. These are used when HubSpot's native workflow actions do not have the logic sophistication required — for example, parsing email domains, calculating business day deltas, or calling external APIs.

**Business value:** Unlocks HubSpot automation capabilities far beyond the native drag-and-drop workflow interface, making Athletic Knit's automation engine enterprise-grade.

**Key capabilities:**
- Domain parsing for company-contact matching
- Business day delta calculation for deal staleness scoring
- External API calls from within HubSpot workflow context
- Complex conditional branching logic
- Data normalization and field transformation

---

## 7. API & Integration Layer Summary

### 7.1 Integration Architecture Overview

```mermaid
graph LR
    subgraph "HUBSPOT"
        HS_API[HubSpot REST API v3]
        HS_WH[HubSpot Webhooks]
        HS_OPS[Operations Hub]
    end

    subgraph "ZOOM"
        ZM_API[Zoom REST API]
        ZM_WH[Zoom Webhooks]
        ZM_SDK[Zoom App SDK]
    end

    subgraph "AUTH"
        OAUTH[OAuth 2.0\nToken Exchange]
        TOKEN[Access Token\nRefresh Logic]
    end

    subgraph "EMAIL"
        EMAIL_IN[Inbound Email\nProcessor]
        EMAIL_ROUTE[Email Router\nLogic]
    end

    HS_API <-->|REST Calls| HS_OPS
    HS_WH -->|Contact/Deal Events| HS_OPS
    ZM_WH -->|Call Start/End Events| HS_API
    ZM_SDK <-->|CRM Data Requests| HS_API
    OAUTH --> HS_API
    OAUTH --> ZM_API
    TOKEN --> OAUTH
    EMAIL_IN --> EMAIL_ROUTE
    EMAIL_ROUTE --> HS_API
```

---

### 7.2 API Endpoint Reference Summary

| Integration | Method | Endpoint | Purpose |
|---|---|---|---|
| HubSpot | GET | `/crm/v3/contacts/{id}` | Fetch contact record |
| HubSpot | GET | `/crm/v3/contacts/{id}/associations/deals` | Fetch associated deals |
| HubSpot | GET | `/crm/v3/deals/{id}` | Fetch deal detail |
| HubSpot | GET | `/crm/v3/engagements/tasks` | Fetch tasks for contact |
| HubSpot | PATCH | `/crm/v3/contacts/{id}` | Update contact properties |
| HubSpot | POST | `/crm/v3/objects/calls` | Create call activity record |
| HubSpot | POST | `/crm/v3/associations` | Create object associations |
| Zoom | GET | `/v2/users/{userId}/meetings` | Fetch meeting list |
| Zoom | GET | `/v2/meetings/{meetingId}/participants` | Fetch meeting participants |
| Zoom | POST | Webhook | Receive call start/end events |

---

### 7.3 Authentication Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                   OAUTH 2.0 FLOW — ZOOM ↔ HUBSPOT              │
│                                                                  │
│  1. AK Admin initiates Zoom App installation                    │
│  2. Zoom OAuth authorization screen presented                   │
│  3. Admin grants permissions (meeting:read, recording:read)     │
│  4. Zoom issues Authorization Code                              │
│  5. Backend exchanges code for Access Token + Refresh Token     │
│  6. Tokens stored securely in HubSpot Private App credentials   │
│  7. All API calls to Zoom use Bearer: {access_token}            │
│  8. Token refresh logic: auto-refresh 5 min before expiry       │
│                                                                  │
│  TOKEN EXPIRY: Zoom access tokens expire in 1 hour              │
│  REFRESH STRATEGY: Scheduled Operations Hub action refreshes    │
│  every 55 minutes to maintain uninterrupted connectivity        │
└────────────────────────────────────────────────────────────────┘
```

---

## 8. Automation Logic Overview

### 8.1 Automation Trigger Map

```mermaid
graph TD
    subgraph "TRIGGER SOURCES"
        T1[Email Received]
        T2[Task Created]
        T3[Task Completed]
        T4[Task Overdue]
        T5[Deal Stage Changed]
        T6[Zoom Call Ended]
        T7[Contact Created]
        T8[Deal Created]
    end

    subgraph "AUTOMATION ACTIONS"
        A1[Email Routing Logic\nPersonal vs Group]
        A2[Task Priority Scoring]
        A3[Task Archive Action]
        A4[Overdue Task Escalation]
        A5[Deal Health Scoring]
        A6[Zoom Call Log Creation]
        A7[Company Domain Matching]
        A8[Deal Association Validation]
    end

    subgraph "OUTCOMES"
        O1[Correct Contact Association]
        O2[Prioritized Task View]
        O3[Clean Task View]
        O4[Admin Notification]
        O5[Stale Deal Flag]
        O6[Call Activity in HubSpot]
        O7[Contact → Company Link]
        O8[Deal → Contact Link]
    end

    T1 --> A1 --> O1
    T2 --> A2 --> O2
    T3 --> A3 --> O3
    T4 --> A4 --> O4
    T5 --> A5 --> O5
    T6 --> A6 --> O6
    T7 --> A7 --> O7
    T8 --> A8 --> O8
```

---

### 8.2 Automation Priority Matrix

| Automation | Trigger | Priority | Complexity | Sprint |
|---|---|---|---|---|
| Dual Email Resolver | Email received | P0 — Critical | High | Sprint 2 |
| Group Email Suppressor | Contact created from email | P0 — Critical | Medium | Sprint 2 |
| Task Archive Automation | Task marked complete | P1 — High | Low | Sprint 1 |
| Overdue Task Escalation | Task due date passed | P1 — High | Medium | Sprint 1 |
| Zoom Call Auto-Logger | Zoom webhook: meeting.ended | P1 — High | High | Sprint 3 |
| Deal Health Scorer | Nightly scheduled trigger | P2 — Medium | High | Sprint 3 |
| Smart Contact Associator | Contact created | P2 — Medium | Medium | Sprint 2 |
| Deal Stage Validator | Deal stage changed | P3 — Low | Low | Sprint 4 |

---

## 9. Data Flow Summary

### 9.1 End-to-End Data Flow

```mermaid
flowchart LR
    subgraph "DATA INPUTS"
        I1[Inbound Emails]
        I2[Zoom Call Events]
        I3[Manual CRM Updates]
        I4[API Data Pushes]
    end

    subgraph "PROCESSING"
        P1[Email Resolution Engine]
        P2[Zoom Webhook Processor]
        P3[Operations Hub Workflows]
        P4[Custom Coded Actions]
    end

    subgraph "HUBSPOT DATA STORE"
        D1[Contact Records]
        D2[Company Records]
        D3[Deal Records]
        D4[Task Records]
        D5[Activity / Engagement Records]
    end

    subgraph "INTELLIGENCE OUTPUTS"
        O1[Call Prep Dashboard]
        O2[Zoom Sidebar]
        O3[Company Page]
        O4[Reports & Analytics]
    end

    I1 --> P1 --> D1
    I2 --> P2 --> D5
    I3 --> P3 --> D3
    I4 --> P4 --> D2
    D1 --> O1
    D3 --> O1
    D4 --> O1
    D1 --> O2
    D3 --> O2
    D2 --> O3
    D1 --> O4
    D3 --> O4
```

---

## 10. User Interaction Flow Summary

### 10.1 Sales Rep Daily Workflow — Future State

```mermaid
journey
    title Sales Rep Daily CRM Workflow — Future State
    section Morning Setup
      Open HubSpot: 5: Sales Rep
      View prioritized task list: 5: Sales Rep
      Review overdue escalations: 4: Sales Rep
    section Pre-Call Preparation
      Open Contact record: 5: Sales Rep
      Call Prep Dashboard loads automatically: 5: System
      Review open deals, tasks, history: 5: Sales Rep
      Pre-call ready in under 60 seconds: 5: Sales Rep
    section During Call — Zoom
      Join Zoom meeting: 5: Sales Rep
      Sidebar auto-loads CRM data: 5: System
      Reference deal + task data in-call: 5: Sales Rep
      Log quick note from Zoom sidebar: 4: Sales Rep
    section Post-Call
      Zoom call auto-logged to HubSpot: 5: System
      Tasks updated from sidebar actions: 5: System
      Deal stage updated if changed: 4: Sales Rep
    section End of Day
      Review updated task list: 5: Sales Rep
      Completed tasks auto-archived: 5: System
      Pipeline health report available: 4: Sales Rep
```

---

### 10.2 AK Admin Daily Workflow — Future State

| Time | Activity | Manual/Automated | Tool Used |
|---|---|---|---|
| Morning | Review overnight automation run logs | Automated | Operations Hub |
| Morning | Review dual email resolution alerts | Automated alert, Manual review | HubSpot Notifications |
| Morning | Review group email suppression alerts | Automated alert, Manual review | HubSpot Notifications |
| Throughout day | Monitor deal health scoring updates | Automated | Operations Hub |
| Throughout day | Review escalated overdue tasks | Automated escalation, Manual action | HubSpot Tasks |
| End of day | Review workflow error logs | Automated | Operations Hub Error Log |
| Weekly | Review CRM data quality metrics | Automated report | HubSpot Reports |

---

## 11. Implementation Plan Summary

### 11.1 Program Delivery Structure

The implementation is organized into five delivery sprints, each two weeks in duration. Each sprint delivers a testable, deployable increment of functionality. No sprint is dependent on the completion of a future sprint — each sprint delivers standalone business value while building toward the complete future state.

---

### 11.2 Sprint Plan Overview

```mermaid
gantt
    title Athletic Knit CRM Transformation — Sprint Delivery Plan
    dateFormat  YYYY-MM-DD
    section Sprint 1
    Company Page Optimization           :s1a, 2025-01-06, 14d
    Task View Filtering & Prioritization :s1b, 2025-01-06, 14d
    Overdue Task Escalation Workflow    :s1c, 2025-01-06, 14d
    section Sprint 2
    Dual Email Resolution System        :s2a, 2025-01-20, 14d
    Group Email Suppression System      :s2b, 2025-01-20, 14d
    Smart Contact Association           :s2c, 2025-01-20, 14d
    section Sprint 3
    Zoom Integration Architecture       :s3a, 2025-02-03, 14d
    Zoom Call Auto-Logger               :s3b, 2025-02-03, 14d
    Call Prep Dashboard (Phase 1)       :s3c, 2025-02-03, 14d
    section Sprint 4
    Zoom Sidebar App                    :s4a, 2025-02-17, 14d
    Call Prep Dashboard (Phase 2)       :s4b, 2025-02-17, 14d
    Deal Health Scoring                 :s4c, 2025-02-17, 14d
    section Sprint 5
    UAT & QA                            :s5a, 2025-03-03, 7d
    Production Deployment               :s5b, 2025-03-10, 7d
    Hypercare & Monitoring              :s5c, 2025-03-10, 7d
```

---

### 11.3 Sprint Delivery Summary Table

| Sprint | Duration | Focus | Key Deliverables | Business Value Delivered |
|---|---|---|---|---|
| **Sprint 1** | 2 weeks | Foundation & Task Clarity | Company Page optimized, Task views filtered, Overdue escalation live | Immediate task clarity for all reps |
| **Sprint 2** | 2 weeks | Email Intelligence | Dual email resolver, Group email suppressor, Smart contact association | CRM data quality restored |
| **Sprint 3** | 2 weeks | Zoom Integration + Call Prep Phase 1 | Zoom webhook logger, Call Prep Dashboard v1 | Zoom calls logged; basic call prep live |
| **Sprint 4** | 2 weeks | Zoom Sidebar + Full Intelligence | Zoom Sidebar App, Call Prep Dashboard v2, Deal scoring | Full call prep ecosystem live |
| **Sprint 5** | 2 weeks | UAT, Deployment & Hypercare | Full system UAT, Production deployment, Monitoring live | Complete system in production |

---

## 12. Technical Dependencies

### 12.1 Dependency Registry

| Dependency | Type | Required For | Owner | Status |
|---|---|---|---|---|
| HubSpot Operations Hub (Professional or Enterprise) | HubSpot License | Custom coded actions, advanced automation | AK Admin | Must confirm license tier |
| HubSpot CRM Extension SDK | HubSpot Dev Tool | React Call Prep Dashboard | Dev Team | Requires HubSpot Developer Account |
| Zoom Developer Account | Zoom Dev Tool | Zoom App build, Zoom SDK access | Dev Team | Must register Zoom Developer App |
| Zoom App Marketplace Approval | Zoom Governance | Zoom Sidebar App deployment | Dev Team | Submit for review in Sprint 3 |
| Node.js runtime (Operations Hub) | Platform | Custom coded actions | HubSpot | Available in Operations Hub — no install needed |
| React 18+ | Frontend | Call Prep Dashboard, Zoom Sidebar | Dev Team | Standard dependency |
| HubSpot Private App (API Key) | Authentication | All HubSpot API calls | AK Admin | Must create in HubSpot portal settings |
| OAuth 2.0 credentials | Authentication | Zoom ↔ HubSpot token exchange | Dev Team | Created during Zoom App registration |
| HubSpot Sandbox Portal | Testing | Development & QA testing | AK Admin | Must request from HubSpot |

---

### 12.2 License Requirements

> **⚠️ PMO Note:** Before Sprint 1 begins, AK Admins must confirm that the HubSpot portal has **Operations Hub Professional** or **Operations Hub Enterprise** enabled. Custom coded actions — which are central to this program — are only available in Operations Hub Professional and above. If the current HubSpot subscription does not include Operations Hub Professional, this upgrade must be initiated immediately to avoid program delays.

| Feature | Required HubSpot Tier | Current Status |
|---|---|---|
| Custom Coded Actions | Operations Hub Professional+ | Confirm before Sprint 1 |
| CRM Extension SDK (React) | CRM Suite (any) | Included in most tiers |
| Advanced Workflow Automation | Marketing/Sales/Service Hub Professional+ | Confirm before Sprint 1 |
| Sandbox Portal | Developer Account | Request from HubSpot |

---

## 13. Risks & Mitigations

### 13.1 Risk Register

| Risk ID | Risk Description | Probability | Impact | Risk Level | Mitigation Strategy | Owner |
|---|---|---|---|---|---|---|
| R-01 | Operations Hub Professional not licensed → Custom coded actions unavailable | Medium | Critical | **HIGH** | Confirm license in Week 1; initiate upgrade if needed | AK Admin |
| R-02 | Zoom App Marketplace review takes longer than anticipated | Medium | High | **HIGH** | Submit Zoom App for review at Sprint 3 start; have internal-only version as fallback | Dev Team |
| R-03 | Dual email resolver causes false-positive contact merges | Low | High | **MEDIUM** | Build with match confidence scoring; require >85% confidence before auto-action; else alert admin | Dev Team |
| R-04 | Group email suppressor incorrectly blocks real contacts | Low | Medium | **MEDIUM** | Maintain admin override capability; build detailed suppression log for audit | Dev Team |
| R-05 | HubSpot API rate limits cause dashboard load failures | Low | Medium | **MEDIUM** | Implement response caching in React component; batch API requests | Dev Team |
| R-06 | Sales rep adoption resistance to new UI | Medium | Medium | **MEDIUM** | Conduct rep training in Sprint 5; gather UAT feedback in Sprint 4 | PMO |
| R-07 | Zoom webhook reliability issues cause missed call logs | Low | Medium | **LOW** | Implement Zoom webhook retry logic; add manual fallback log button in Zoom Sidebar | Dev Team |
| R-08 | HubSpot sandbox data diverges from production | Medium | Low | **LOW** | Sync sandbox from production before Sprint 3 testing; document data refresh procedure | AK Admin |

---

### 13.2 Risk Escalation Matrix

```
┌──────────────────────────────────────────────────────┐
│              RISK ESCALATION MATRIX                   │
│                                                        │
│  CRITICAL (R-01)  →  Escalate to Project Sponsor     │
│                        within 24 hours of detection   │
│                                                        │
│  HIGH (R-02)      →  Escalate to PMO Lead            │
│                        within 48 hours; revise plan   │
│                                                        │
│  MEDIUM (R-03 to R-06)  →  Resolve within sprint     │
│                              Log in risk register     │
│                                                        │
│  LOW (R-07, R-08) →  Monitor; resolve if triggered   │
└──────────────────────────────────────────────────────┘
```

---

## 14. Governance Framework

### 14.1 Program Governance Structure

| Governance Level | Cadence | Participants | Agenda |
|---|---|---|---|
| **Executive Steering** | Monthly | Project Sponsor, PMO Lead, Solutions Architect | Program health, budget, strategic alignment |
| **Sprint Review** | Bi-weekly (end of sprint) | Full team + AK Admins | Demo delivered features, UAT sign-off, next sprint kickoff |
| **Sprint Planning** | Bi-weekly (start of sprint) | Dev Team, PMO Lead, AK Admins | Story point estimation, task assignment, dependency review |
| **Daily Standup** | Daily (15 min) | Dev Team, PMO Lead | Progress update, blocker identification, risk surfacing |
| **Architecture Review** | Weekly | Dev Team, Solutions Architect | Technical decision review, integration validation |

---

### 14.2 Change Control Process

> Any change to the program scope, timeline, or architecture must follow the Change Control Process below. No scope changes are implemented without PMO approval.

```
┌────────────────────────────────────────────────────────────────┐
│                    CHANGE CONTROL PROCESS                       │
│                                                                  │
│  1. IDENTIFY CHANGE                                             │
│     Dev Team or AK Admin identifies need for scope change       │
│                        │                                        │
│                        ▼                                        │
│  2. LOG CHANGE REQUEST                                          │
│     PMO logs in Change Request Register with impact analysis    │
│                        │                                        │
│                        ▼                                        │
│  3. ASSESS IMPACT                                               │
│     Solutions Architect assesses: timeline, dependency, cost    │
│                        │                                        │
│                        ▼                                        │
│  4. PMO APPROVAL                                                │
│     PMO Lead approves or escalates to Project Sponsor          │
│                        │                                        │
│                        ▼                                        │
│  5. IMPLEMENT CHANGE                                            │
│     Dev Team implements; PMO updates sprint plan                │
└────────────────────────────────────────────────────────────────┘
```

---

## 15. Operational Notes

> **For AK Admins and Sales Team Leadership**

### 15.1 Day-One Operations Checklist

When the system goes live in Sprint 5, the following operational readiness checks must be confirmed before declaring production launch complete:

| # | Operational Check | Owner | Status |
|---|---|---|---|
| 1 | All Operations Hub workflows are active (not in draft) | AK Admin | ☐ |
| 2 | Dual email resolver has been tested with 20+ real contact records | AK Admin | ☐ |
| 3 | Group email suppression list loaded with known group addresses | AK Admin | ☐ |
| 4 | Zoom webhook endpoint is live and receiving test events | Dev Team | ☐ |
| 5 | Call Prep Dashboard deployed to HubSpot production portal | Dev Team | ☐ |
| 6 | Zoom Sidebar App installed on all sales rep Zoom accounts | AK Admin | ☐ |
| 7 | Company page layout deployed to all company records | AK Admin | ☐ |
| 8 | Sales rep training completed (minimum 1 hour walkthrough) | PMO | ☐ |
| 9 | Monitoring alerts configured for workflow errors | AK Admin | ☐ |
| 10 | Rollback plan documented and tested | Dev Team | ☐ |

---

### 15.2 Ongoing Operations Cadence

| Frequency | Operation | Owner |
|---|---|---|
| Daily | Review Operations Hub automation run log for errors | AK Admin |
| Daily | Review dual email resolution alerts queue | AK Admin |
| Weekly | Review group email suppression log | AK Admin |
| Weekly | Review deal health scoring report | Sales Team Lead |
| Monthly | Review CRM data quality metrics dashboard | AK Admin |
| Monthly | Review Zoom call log accuracy (sample 20 calls) | Sales Team Lead |
| Quarterly | Audit automation workflow performance | AK Admin + Dev Team |

---

## 16. Developer Notes

> **For the Development Team — Implementation Guidance**

### 16.1 Development Environment Setup

```
Required Tools:
├── Node.js v18+ (for Operations Hub custom coded actions)
├── React 18+ (for CRM Extension and Zoom Sidebar)
├── HubSpot CLI (for CRM Extension local development)
├── Zoom App SDK (installed via npm: @zoom/appssdk)
├── HubSpot Private App token (from HubSpot portal settings)
├── Zoom OAuth App credentials (from Zoom Developer Portal)
└── HubSpot Sandbox portal access (separate from production)

Install commands:
npm install -g @hubspot/cli
npm install @zoom/appssdk
npm install @hubspot/ui-extensions-react
```

---

### 16.2 Critical Implementation Rules

| Rule | Explanation |
|---|---|
| **Always use HubSpot Sandbox for development** | Never test workflow automation against the production HubSpot portal — use sandbox |
| **OAuth tokens must never be hardcoded** | Store all OAuth credentials in HubSpot Private App secrets or environment variables |
| **API rate limits: HubSpot allows 100 req/10 sec** | Batch API requests in React components; use pagination; never poll on a tight loop |
| **Custom coded actions have a 20-second timeout** | Keep coded actions lightweight; offload heavy logic to external serverless functions if needed |
| **Zoom App marketplace submission requires privacy policy** | Prepare Athletic Knit privacy policy URL before Sprint 4 |
| **CRM Extensions must use HubSpot UI Extension SDK** | Do not try to embed arbitrary React apps in HubSpot — must use the official SDK |
| **Webhook validation: always verify HubSpot signatures** | HubSpot signs webhook payloads with HMAC-SHA256; validate before processing |

---

### 16.3 Code Architecture Principles

```
Project Structure — CRM Extensions:
src/
├── components/
│   ├── CallPrepDashboard/
│   │   ├── CallPrepDashboard.jsx        ← Main dashboard component
│   │   ├── DealSummaryPanel.jsx         ← Open deals panel
│   │   ├── TaskPriorityPanel.jsx        ← Active tasks panel
│   │   ├── RecentActivityPanel.jsx      ← Communication history
│   │   └── KeyTalkingPoints.jsx         ← Auto-generated talking points
│   └── ZoomSidebar/
│       ├── ZoomSidebarApp.jsx           ← Main Zoom sidebar container
│       ├── CRMContactCard.jsx           ← Contact data display
│       ├── DealStatusCard.jsx           ← Deal data display
│       └── QuickActionBar.jsx           ← In-call quick actions
├── hooks/
│   ├── useHubSpotContact.js             ← HubSpot contact data hook
│   ├── useHubSpotDeals.js               ← HubSpot deals data hook
│   └── useZoomParticipants.js           ← Zoom participant hook
├── services/
│   ├── hubspotAPI.js                    ← HubSpot API client
│   ├── zoomAPI.js                       ← Zoom API client
│   └── emailResolver.js                ← Email resolution logic
└── workflows/
    ├── dualEmailResolver.js             ← Operations Hub coded action
    ├── groupEmailSuppressor.js          ← Operations Hub coded action
    ├── taskArchiver.js                  ← Operations Hub coded action
    └── dealHealthScorer.js             ← Operations Hub coded action
```

---

## 17. PMO Tracking Notes

> **For the Project Management Office**

### 17.1 KPI Tracking Framework

The following KPIs will be tracked from Sprint 1 onwards and reported to Project Sponsor monthly:

| KPI | Baseline (Current) | Target (Post-Go-Live) | Measurement Method |
|---|---|---|---|
| Pre-call prep time per rep | ~20 minutes | <60 seconds | Time & motion study (10 rep sample) |
| Task view clarity rating | Low (subjective) | High | Rep satisfaction survey (1–5 scale) |
| Email association accuracy | ~70% | >95% | HubSpot activity report — emails vs. contacts |
| Duplicate contact rate | High (unmeasured) | <1% per month | HubSpot contacts report — duplicate scan |
| Zoom call logging rate | ~20% (manual) | >95% (automated) | Zoom call count vs. HubSpot call log count |
| Overdue task response time | Unknown | <24 hours | HubSpot task report — overdue duration |
| Admin manual task hours/week | ~8 hours/week | <2 hours/week | Admin time log |

---

### 17.2 Sprint Delivery Tracking Template

```
SPRINT [N] — DELIVERY TRACKING

Sprint Goal: [Sprint goal statement]
Sprint Duration: [Start date] → [End date]
Sprint Owner: [PMO Lead name]

┌────────────────────────────────────────────────────────────────┐
│  STORY  │  DESCRIPTION         │  OWNER  │  STATUS  │  NOTES  │
├─────────┼──────────────────────┼─────────┼──────────┼─────────┤
│  S1-001 │                      │         │          │         │
│  S1-002 │                      │         │          │         │
│  S1-003 │                      │         │          │         │
└─────────┴──────────────────────┴─────────┴──────────┴─────────┘

STATUS KEY:
  ○ Not Started   ◑ In Progress   ● Complete   ✗ Blocked

BLOCKERS THIS SPRINT:
1.
2.

DECISIONS REQUIRED:
1.
2.

SPRINT HEALTH: [ ] On Track  [ ] At Risk  [ ] Off Track
```

---

## 18. Real-Time Example Scenarios

### 18.1 Scenario: Sales Rep Preparing for a Customer Call

**Situation:** A sales rep at Athletic Knit has a call scheduled with a long-standing customer, ABC Sports Equipment, in 10 minutes.

**Current State (Pain):**
1. Rep opens HubSpot and navigates to ABC Sports Equipment company record
2. Rep scrolls through dozens of completed tasks mixed with active ones — cannot quickly identify what's pending
3. Rep switches to the Deals view — three open deals, no indication of which is most important
4. Rep opens each deal individually to check stage and last activity
5. Rep checks email thread — realizes last email was from a `team@abcsports.com` address that isn't properly associated
6. 18 minutes have passed. The call starts and the rep feels under-prepared.

**Future State (Solution):**
1. Rep opens HubSpot and navigates to ABC Sports Equipment company record
2. Call Prep Dashboard renders in 3 seconds — shows: 2 active tasks (1 overdue, 1 due today), 3 open deals (1 highlighted as highest value, stale for 12 days), last communication was 4 days ago via email
3. Key talking points auto-generated: "Follow up on custom jersey quote (Deal: ABC Jersey Order 2025, $18,400 — stale 12 days)", "Confirm delivery timeline for existing order (Task: overdue 1 day)"
4. Rep joins Zoom call — sidebar automatically shows ABC Sports Equipment CRM card with same intelligence
5. Rep joins the call in full confidence after 45 seconds of review.

---

### 18.2 Scenario: Group Email Address Creates Fake Contact

**Situation:** An inbound email arrives at Athletic Knit from `orders@mountaingearco.com`. This is a shared ordering email used by multiple people at Mountain Gear Co., an existing customer.

**Current State (Pain):**
1. HubSpot processes the email and creates a new contact: `orders@mountaingearco.com`
2. This fake contact is associated with the Mountain Gear Co. company record
3. Future emails from this address are logged against the fake contact, not the real buyer
4. AK Admin spends 15 minutes identifying and merging the fake contact weekly

**Future State (Solution):**
1. Email arrives from `orders@mountaingearco.com`
2. Group Email Suppressor workflow fires — detects `orders@` pattern
3. Workflow checks if `mountaingearco.com` domain matches an existing company record — it does: Mountain Gear Co.
4. Email is associated to the Mountain Gear Co. **company record** directly (not a false contact)
5. AK Admin receives notification: "Group email detected from orders@mountaingearco.com — associated to Mountain Gear Co. company record. Override available."
6. No fake contact created. CRM data quality maintained automatically.

---

### 18.3 Scenario: Dual Email Contact Association Failure

**Situation:** A customer, John Smith at Blue Ridge Apparel, has both `john.smith@blueridgeapparel.com` (personal work email, on his HubSpot contact record) and `orders@blueridgeapparel.com` (shared ordering email he sometimes uses). He sends a reply from his orders@ address.

**Current State (Pain):**
1. Email arrives from `orders@blueridgeapparel.com`
2. HubSpot cannot match it to John Smith's contact record (only `john.smith@` is registered)
3. HubSpot either creates a new contact for `orders@blueridgeapparel.com` or leaves the email unassociated
4. John's real contact record has an incomplete email history
5. Automation sequences triggered by email responses fail because the email is not associated to John

**Future State (Solution):**
1. Email arrives from `orders@blueridgeapparel.com`
2. Dual Email Resolver workflow fires
3. Resolver checks if `orders@blueridgeapparel.com` matches any contact's secondary email field — finds John Smith's record (previously updated when John mentioned he also uses orders@)
4. Email is associated to John Smith's contact record
5. Automation sequence continues correctly
6. If no secondary email match exists, resolver escalates to AK Admin with suggested match (based on domain matching) for manual confirmation — then registers the secondary email going forward

---

## 19. Final Business Outcome

### 19.1 Transformation Summary

The Athletic Knit HubSpot CRM Optimization & Automation Ecosystem, when fully delivered across all five sprints, will transform Athletic Knit's CRM from a passive data store into an active, intelligent, and automated sales productivity platform.

The outcomes are measurable, specific, and directly tied to Athletic Knit's core business objective:

> **"Sales reps should instantly understand what to talk about with any customer."**

---

### 19.2 Expected Outcomes by User Group

**Sales Reps will experience:**
- Pre-call preparation that takes seconds, not minutes
- A single, clean, prioritized view of everything that matters for a customer
- CRM intelligence surfaced inside Zoom — no more switching between applications
- A task view that shows only what needs action, with overdue items clearly flagged

**Sales Team Leadership will experience:**
- A deal pipeline with real-time health scoring and stale deal visibility
- Zoom call activity automatically logged — no more manual post-call entry gaps
- Accurate CRM data driving reliable sales reports and forecasts

**AK Admins will experience:**
- A fully automated contact association system that requires minimal daily intervention
- Group email conflicts handled before they contaminate the database
- Workflow automation that runs reliably 24/7 — not dependent on human memory

---

### 19.3 Strategic CRM Capability Elevation

```
┌─────────────────────────────────────────────────────────────────────────┐
│              STRATEGIC CAPABILITY MATURITY ELEVATION                     │
│                                                                           │
│  BEFORE        ─────────────────────────────────────►  AFTER            │
│                                                                           │
│  Reactive CRM                                          Proactive CRM     │
│  (Reps find data when needed)                         (Data finds reps)  │
│                                                                           │
│  Fragmented Toolset                                    Unified Ecosystem  │
│  (HubSpot + Zoom + Email = 3 silos)                   (Fully integrated) │
│                                                                           │
│  Manual Data Management                                Automated Engine   │
│  (Admin does it by hand)                               (System does it)  │
│                                                                           │
│  Contact Data Quality Issues                          Clean, Governed    │
│  (Duplicates, wrong associations)                      Data Architecture  │
│                                                                           │
│  Low CRM Adoption Incentive                            High CRM Value     │
│  (CRM adds friction)                                   (CRM saves time)  │
│                                                                           │
│  CRM MATURITY LEVEL:  2 / 5                      →    CRM MATURITY: 4/5  │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### 19.4 Program Success Declaration Criteria

This program will be declared **successfully delivered** when all of the following criteria are met:

| Criterion | Measurement | Target |
|---|---|---|
| Call Prep Dashboard live in production | Deployment confirmation | 100% of contact records |
| Zoom sidebar active on all sales rep accounts | Installation confirmation | 100% of reps |
| Dual email resolver running without manual intervention | Ops Hub automation status | Active, no daily errors |
| Group email suppressor running without manual intervention | Ops Hub automation status | Active, no daily errors |
| Pre-call prep time reduction validated | Time study post go-live (2 weeks) | <60 seconds average |
| Zoom call auto-logging rate | Zoom call count vs. HubSpot log count | >95% |
| Duplicate contact rate | Monthly HubSpot data quality report | <1% |
| Rep satisfaction score | Post-launch survey | ≥4.0 / 5.0 |

---

> **Document End — MODULE 01: Executive Summary**  
> Next Module: `MODULE 02 — Current CRM Analysis`  
> Document Owner: CRM Solutions Architecture Practice  
> Review Cycle: Per sprint delivery milestone

---

*Athletic Knit HubSpot CRM Optimization & Automation Ecosystem — Enterprise Documentation Series*  
*Classification: Internal Program Documentation — Confidential*
