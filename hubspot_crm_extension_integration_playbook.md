# HubSpot CRM Extension SDK Integration Playbook
## A Step-by-Step Transition Guide from Local React to HubSpot CRM Sidebar Extension

Welcome, future SaaS Architect! This playbook is a step-by-step guide to transforming your local **Athletic Knit CRM Prep Cockpit** into a real-world, embedded **HubSpot CRM Extension**. 

No steps are skipped, and we explain the core **"Why"** and **"How"** behind every single B2B engineering choice.

---

## 🗺️ Architectural Roadmap
```text
┌────────────────────────────────────────────────────────┐
│                      HUBSPOT CRM                       │
│    (Loads an iFrame on the CRM Contact/Company Page)    │
└───────────┬────────────────────────────────────────────┘
            │ 
            ▼  [HubSpot Extension SDK loads dist/ index]
┌────────────────────────────────────────────────────────┐
│               REACT EMBEDDED DASHBOARD                 │
│      (Highly compact, responsive sidebar layout)       │
└───────────┬────────────────────────────────────────────┘
            │
            ▼  [Component State hook fetches lifecycle]
┌────────────────────────────────────────────────────────┐
│                   CRM SERVICE LAYER                    │
│      (App-wide API fetch calls & mapping adapters)     │
└───────────┬────────────────────────────────────────────┘
            │
            ▼  [Requests data securely over secure network]
┌────────────────────────────────────────────────────────┐
│               REAL HUBSPOT CRM REST API                │
│       (/crm/v3/objects/deals  |  /objects/tasks)       │
└────────────────────────────────────────────────────────┘
```

---

## Step 1 — Explain Current Professional Workflow

### ❓ Why Enterprise Developers Build a Local Dashboard First
You might wonder: *“Why didn't we just start by coding inside HubSpot? Isn't building a local React app double work?”* 

**The answer is No!** Local-first development is the gold standard in enterprise B2B engineering:

1.  **Speed (HMR Reloading)**: When you edit local code, Vite instantly reloads your page in less than 50 milliseconds. Writing and uploading code to a cloud environment (like HubSpot) after every tiny CSS edit would force you to wait 10 to 30 seconds per change.
2.  **Decoupled UI Architecture**: Building your dashboard locally forces you to write code that isn't dependent on HubSpot's server state. This makes your UI modular, robust, and highly testable.
3.  **Mock-Data-First Development**: Designing tables, metric cards, and filters with local mock data allows you to finalize layout visual aesthetics without worrying about broken API connections, database timeouts, or OAuth permission blocks.
4.  **No Work is Wasted**: The exact React components, CSS classes, and dashboard states we created locally will be compiled directly into HubSpot's extension environment. The UI remains 100% identical; we will only swap out the **data source** at the end.

---

## Step 2 — Create Professional React Project Structure

To transition from a simple, single-file setup into a scalable codebase, organize your `src/` directory using this professional standard:

```text
src/
├── components/   # Reusable UI controls (badges, custom buttons, checklist rows)
├── pages/        # High-level layouts (e.g. SalesPrepCockpit.jsx)
├── data/         # Mock data arrays (deals, tasks, customer Snapshots)
├── services/     # API request logic (HubSpot endpoints, authorization calls)
├── hooks/        # Custom React hooks (useHubSpotAuth, useCRMFilters)
├── layouts/      # App structures (Navigation wraps, layout splits)
├── utils/        # Helper scripts (currency converters, date format adapters)
└── styles/       # Tailwind CSS sheets and system color overrides
```

### ❓ Purpose of This Structure
*   **Separation of Concerns**: UI code stays in `components/`, database structures stay in `data/`, and fetch logic stays in `services/`. If a HubSpot API changes, you only update your files in `services/` without touching your UI components!

---

## Step 3 — Create Reusable Component Architecture

Rather than keeping 1,500 lines of markup inside a single `App.jsx` file, split your code into reusable sub-files inside `src/components/`:

### 🧩 Component Directory Mapping
1.  **`CRMHeader.jsx`**: Handles logo, active profile swapper, and the four top glassmorphic KPI status cards.
2.  **`SmartSummary.jsx`**: Manages the split strategy brief, objective hooks, and conversation prepared guidelines.
3.  **`TaskTable.jsx`**: Dynamic spreadsheet mapping priority items, checkboxes, and follow-up dials.
4.  **`DealTable.jsx`**: Active pipeline tracker detailing estimated value and stage advances.
5.  **`MeetingPanel.jsx`**: Calendar agenda showing the next scheduled customer engagement.
6.  **`ActivityFeed.jsx`**: Timeline displaying chronological compact rows.
7.  **`Toolbar.jsx`**: Groups action pads and inline note creation modals.
8.  **`RiskIndicators.jsx`**: The AI Health indicator circle and micro-bar trend charts.

This decoupling means that when you update the `TaskTable` rendering logic, your `DealTable` won't reload, keeping your app fast and responsive.

---

## Step 4 — Move Mock Data into Separate Data Layer

### ❓ Why Hardcoded Mock Data Inside Components is Bad Practice
If you write `const deals = [...]` inside your React component, you link the UI to that specific static dataset. This makes it incredibly difficult to connect real APIs later. 

By moving the datasets into `src/data/mockData.js`, you create a distinct **Data Layer**.

### 📝 Example `src/data/mockData.js` Configuration
```javascript
export const mockProfile = {
  name: 'Apex Hockey Distributors',
  totalPipelineValue: 22700,
  riskStatus: 'Artwork Pending'
};

export const mockDeals = [
  { id: 1, name: 'Apex Hockey - 500x Uniforms', value: 18500, stage: 'Proof Approved' }
];

export const mockTasks = [
  { id: 1, title: 'Confirm Apex Hockey sublimated neck specs', priority: 'High', completed: false }
];
```

*   **How this helps**: Your React components will now `import` these mock files. Later on, we will only redirect those imports to load from an API service instead, without touching any element markup.

---

## Step 5 — Create Service / API Layer

The **Service Layer** is the collection of functions responsible for communicating with external servers (like HubSpot's cloud database). 

Create a file named `src/services/hubspotService.js` to manage all external interactions:

### 📝 Example `src/services/hubspotService.js` Setup
```javascript
import { mockDeals, mockTasks } from '../data/mockData';

// Simulated database request delay helper (represents networking latency)
const delay = (ms) => new Promise(resolve => setTimeout(resolve, ms));

export const getDealsFromHubSpot = async () => {
  await delay(600); // Wait 600ms to simulate network request
  return mockDeals;
};

export const getTasksFromHubSpot = async () => {
  await delay(400); // Wait 400ms to simulate network request
  return mockTasks;
};
```

### ❓ Why We Use Async Fake Functions
Real network requests take time to resolve. By using `async/await` and `delay()` in our mock services today, we prepare our React state handlers to handle loading states (`isLoading = true`) and handle the latency of real B2B APIs.

---

## Step 6 — Create Dynamic Tables

Instead of copy-pasting HTML table rows like this:
```html
<!-- ❌ BAD PRACTICE: Static & Hardcoded -->
<tr><td>Apex Hockey - 500x Jerseys</td></tr>
```

We configure React to map over array properties dynamically:
```javascript
// ✅ GOOD PRACTICE: Dynamic Data Mapping
{deals.map((deal) => (
  <tr key={deal.id} className="hover:bg-slate-50">
    <td className="font-bold">{deal.name}</td>
    <td className="text-emerald-600">${deal.value.toLocaleString()}</td>
  </tr>
))}
```

*   **Internal Behavior**: If our HubSpot API returns 2 deals, React creates 2 table rows. If the API later returns 500 deals, React automatically expands the table, handles index key tracking, and updates the viewport on-the-fly.

---

## Step 7 — Add Filter State Management

Use React's `useState` hooks to manage active views inside your parent component:

```javascript
const [activeTaskTab, setActiveTaskTab] = useState('overdue'); 
const [taskSearchTerm, setTaskSearchTerm] = useState('');
```

Inside your UI tables, chain standard JS array filters to generate your visible rows:
```javascript
const filteredTasks = tasks.filter(task => {
  const matchesSearch = task.title.toLowerCase().includes(taskSearchTerm.toLowerCase());
  
  let matchesTab = true;
  if (activeTaskTab === 'overdue') {
    matchesTab = !task.completed && task.dateBucket === 'Overdue';
  } else if (activeTaskTab === 'completed') {
    matchesTab = task.completed;
  }
  
  return matchesSearch && matchesTab;
});
```

*   **Result**: When the rep toggles a tab, the state changes, triggering a clean re-evaluation of `filteredTasks`, updating the visible table rows.

---

## Step 8 — Prepare Responsive HubSpot Layout

### ⚠️ The HubSpot sidebar Panel Sizing Constraint
A classic mistake is designing a dashboard as if it always loads full-screen. 

**HubSpot extensions load inside a collapsible side-panel (approx. 380px to 450px wide) on a Contact or Company page.**

### 📐 Sizing Best Practices
*   **Collapsible Columns**: Use grid utilities (`grid-cols-1 lg:grid-cols-12`) that stack vertical cards on narrow layouts and display side-by-side columns on wide desktop viewports.
*   **Horizontal Table Scrolls**: Wrap tables in an `overflow-x-auto` container so they scroll horizontally instead of breaking the sidebar layout when compressed.
*   **Soft Separators**: Replace heavy hard outlines with soft dropshadows (`shadow-xs`) to prevent visual crowding when embedded in narrow spaces.

---

## Step 9 — Create HubSpot Developer Account

To create real extensions, you need a playground environment:

1.  Navigate to the [HubSpot Developer Portal](https://developers.hubspot.com/).
2.  Click **Create Developer Account**.
3.  Set up your free **Developer Sandbox Portal**.

### ❓ Sandbox vs. Production Accounts
*   **Developer Sandbox Portals**: A sandbox allows you to test APIs, mock customer accounts, configure mock CRM deals, and upload test extension panels without risking real customer database assets.

---

## Step 10 — Install HubSpot CLI

The **HubSpot Command Line Interface (CLI)** is a terminal tool that lets you sync local code changes directly to HubSpot's cloud servers.

Open your local terminal and run:
```bash
npm install -g @hubspot/cli
```

### ❓ Parameter Breakdown
*   `npm install`: Node Package Manager command to fetch dependencies.
*   `-g`: Globally installs the CLI on your machine so you can run the `hs` command inside any directory on your computer.

### ⚠️ Common Troubleshooting
*   *Permissions Blocker*: On Windows/macOS, you might need to run the console as an Administrator to write files to your global path.

---

## Step 11 — Verify HubSpot CLI Installation

Check if the command line tool was configured successfully:
```bash
hs --version
```

*   **Expected Output**: The terminal will print a version string like `@hubspot/cli@5.1.x`. If you get a *"command not found"* error, restart your terminal or verify your system PATH environment configurations.

---

## Step 12 — Login HubSpot CLI

Connect your CLI securely to your developer sandbox account:
```bash
hs auth
```

### ❓ Browser Login Flow
1.  Running `hs auth` prints a unique authorization key link in your terminal.
2.  A secure browser window opens prompting you to log into HubSpot.
3.  Select your sandbox developer portal, authorize the CLI, and copy the generated credentials key back to your terminal window.

---

## Step 13 — Create HubSpot Project

Generate the folder structure required for hosting extensions:
```bash
hs project create
```

1.  Enter project name: `athletic-knit-extension`.
2.  Select template context.

### ❓ HubSpot Projects vs. Local React Projects
*   Your local React project is a bundle of Vite configurations. 
*   A HubSpot Project is a manifest setup containing security configurations and iFrame definitions that explain to HubSpot **how** to load your React app inside the CRM sidebar.

---

## Step 14 — Build React Project

Once your local dashboard is fully prepared, compile your React application for deployment:
```bash
npm run build
```

### 📁 Dist Folder Breakdown
The build process compiles your React files into a highly optimized, minified `dist/` distribution directory:
*   **Javascript Compression**: Bundles all files into one compressed, ultra-fast script file.
*   **CSS Purging**: Removes unused design rules to optimize package load times.
*   **Optimized Index**: An optimized `index.html` pointing to assets that HubSpot's servers can serve securely.

---

## Step 15 — Connect React Build to HubSpot Extension

Now, connect your React app's compiled output to your HubSpot iFrame:

1.  Inside your HubSpot project folder, locate the `app.json` configuration file.
2.  Set the **Target Location URL** of the CRM iFrame card card to point directly to the compiled entry files inside your local build directory:

```json
{
  "name": "Athletic Knit Sales Prep Cockpit",
  "location": "crm.record.sidebar",
  "uid": "ak_sales_prep_cockpit",
  "src": "./dist/index.html"
}
```

---

## Step 16 — Create HubSpot CRM Extension

Upload your project configurations to HubSpot's servers:
```bash
hs project upload
```

### 🌐 The Sidebar Panel Concept
1.  Log into your HubSpot CRM portal.
2.  Navigate to any **Company page** (e.g., *Apex Hockey Distributors*).
3.  On the right-hand panel, click **Customize Sidebar Layout**.
4.  Add your newly uploaded **Athletic Knit Sales Prep Cockpit** card.
5.  **Result**: The sidebar instantly embeds your React application inside a secure iFrame right on the company page!

---

## Step 17 — Replace Mock Data with Real HubSpot Data

Once your iFrame is successfully loaded, update `src/services/hubspotService.js` to fetch live data using the HubSpot REST API:

### 📝 Example `src/services/hubspotService.js` Update
```javascript
export const getDealsFromHubSpot = async (companyId) => {
  try {
    const response = await fetch(`/crm/v3/objects/companies/${companyId}?associations=deals`);
    const data = await response.json();
    
    // Map live API parameters directly to our local Deal state
    return data.associations.deals.results.map(deal => ({
      id: deal.id,
      name: deal.properties.dealname,
      value: parseFloat(deal.properties.amount),
      stage: deal.properties.dealstage,
      closeDate: deal.properties.closedate
    }));
  } catch (error) {
    console.error("API Fetch Error:", error);
    return [];
  }
};
```

---

## Step 18 — Fetch Real HubSpot Data

### 🗺️ Data Source Mapping Strategy
By mapping live CRM entities directly to your existing component states, your UI remains exactly the same:

| HubSpot API Entity | React Component Target | Dynamic Dashboard Effect |
| :--- | :--- | :--- |
| `/crm/v3/objects/tasks` | `TaskTable.jsx` | Renders active and overdue call blockers. |
| `/crm/v3/objects/deals` | `DealTable.jsx` | Renders value pipelines and deal win gauges. |
| `/crm/v3/objects/companies` | `CustomerSnapshot.jsx` | Updates custom company details and snaps. |
| `/crm/v3/objects/communications` | `ActivityFeed.jsx` | Logs recent dials, notes, and emails. |

---

## Step 19 — Auto-Update Workflow

To guarantee your workspace is always in sync with what other sales representatives are doing, implement standard refresh listeners:

```javascript
// Re-fetch customer context whenever the active HubSpot account context swaps
useEffect(() => {
  const fetchLiveCRMData = async () => {
    setIsLoading(true);
    const updatedTasks = await getTasksFromHubSpot(activeProfile.id);
    setTasks(updatedTasks);
    setIsLoading(false);
  };
  
  fetchLiveCRMData();
}, [activeProfile]);
```

### ⚡ CRM Sync Value
Whenever a sales representative adds a task or updates an opportunity value in the main HubSpot CRM interface, the sidebar extension automatically re-triggers this effect, refreshing your pipeline gauges, metrics, and strategy recommendations in real-time.

---

## Step 20 — Final Enterprise Architecture

Here is how data flows securely in a real-world B2B environment:

```text
┌────────────────────────────────────────────────────────┐
│                      HUBSPOT CRM                       │
│    (Parent frame provides Company ID context hook)     │
└───────────┬────────────────────────────────────────────┘
            │
            ▼  [Passes companyId via postMessage secure token]
┌────────────────────────────────────────────────────────┐
│                   REACT COMPONENT LAYER                │
│       (App.jsx mounts and triggers useEffect hook)     │
└───────────┬────────────────────────────────────────────┘
            │
            ▼  [Triggers async api request call]
┌────────────────────────────────────────────────────────┐
│                   CRM SERVICE LAYER                    │
│     (hubspotService.js fetches external endpoints)     │
└───────────┬────────────────────────────────────────────┘
            │
            ▼  [Requests secure, verified network data]
┌────────────────────────────────────────────────────────┐
│                 HUBSPOT CRM PLATFORM REST API          │
│            (/crm/v3/objects/companies/{id})            │
└────────────────────────────────────────────────────────┘
```

---

## Step 21 — Common Beginner Mistakes & Fixes

### 1. Hardcoding Rows
*   **The Mistake**: Typing static HTML row templates for each dealer item.
*   **The Fix**: Keep UI components dynamic by mapping data arrays using `{items.map()}` loop blocks.

### 2. Squeezing Large Charts in CRM Sidebars
*   **The Mistake**: Importing massive full-page pie charts that get clipped or broken when loaded in a narrow sidebar.
*   **The Fix**: Keep panels compact and responsive, using clean progress rings and minimalist SVG charts.

### 3. Mixing Network Requests Directly Inside UI Components
*   **The Mistake**: Writing complex database fetches inside UI table elements.
*   **The Fix**: Isolate API calls inside a dedicated service layer file. The UI should only concern itself with rendering states and data attributes.
