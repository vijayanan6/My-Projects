# Developer Agent — Complete Documentation

## Table of Contents

1. [Overview](#overview)
2. [Accessing Developer Agent](#accessing-developer-agent)
3. [Developer Agent Extension (IDE)](#developer-agent-extension-ide)
4. [Generating Components](#generating-components)
5. [Draft Mode Workflow](#draft-mode-workflow)
6. [Building and Deploying Custom Agents](#building-and-deploying-custom-agents)
7. [Custom Agent Tools Reference](#custom-agent-tools-reference)
8. [Reading Agent Traces](#reading-agent-traces)
9. [Previewing Agents](#previewing-agents)
10. [Sample Prompts](#sample-prompts)
11. [Supported Components](#supported-components)
12. [Best Practices](#best-practices)
13. [Limitations and Known Issues](#limitations-and-known-issues)

---

## Overview

Developer Agent lets you scaffold, validate, and ship Workday Extend apps end-to-end from the tool you already work in.

- **Choose your agentic tool.** VS Code, Cursor, Google Antigravity, Claude Code, Codex, or any MCP-compatible client.
- **Integrated with the Workday CLI.** Sign in once, pick your org, and you're ready.
- **From prompt to production.** Describe what you want to build — Developer Agent scaffolds, validates, and helps you ship it.

> Get started at [developer.workday.com/developer-agent](https://developer.workday.com/developer-agent)

---

## Accessing Developer Agent

Developer Agent is automatically available in all Hackathon organizations with no additional configuration required.

| Entry Point | Use Case |
|---|---|
| **Developer Site Home Page** | Ask a quick question using the centralized prompt bar |
| **Developer Site** | General Q&A and technical documentation search (icon in the top-left) |
| **App Builder** | Context-aware code generation and app modification within a specific project |

---

## Developer Agent Extension (IDE)

### What It Is

Developer Agent Extension provides access to Workday Developer Agent in any VS Code-compatible IDE (VS Code, Cursor, Antigravity, etc.). It includes a preconfigured MCP Server and model provider to support app development.

The extension shares the same session as the Workday Developer CLI (WDCLI), so you can log in once and work with both tools seamlessly.

### Capabilities

**Developer Agent Extension can:**
- Build an entire Workday Extend app from a single natural language prompt, including business objects and security domains.
- Modify an existing app.
- Validate its own work in real-time, allowing it to iterate and fix its own errors.
- Create and modify files within the repository automatically (if enabled).
- Independently generate mock data files to populate application views.

**Using WDCLI alongside it, you can:**
- Run a local server to proxy a live preview of the app being built (`wdcli app preview`).
- Use Developer Console Explorer to drill into page variables.
- Run scripts live within the developer console.

### Prerequisites

The *Workday Developer Agent* extension must be installed in your VS Code editor. Download it from the [Developer Tools](https://developer.workday.com/downloads) page.

### Setup Steps

1. In your VS Code Editor, start the *Workday Developer Agent* extension.
2. Enter your Developer Site credentials at the prompt.
3. In the chat prompt, enter your instructions.
4. To open a live preview, run `wdcli app preview <app_name>` in the terminal.

---

## Generating Components

Developer Agent allows you to describe the functionality you need in plain English.

### Steps

1. **Open the Agent** — In App Builder, click the Developer Agent icon in the header.
2. **Enter a Prompt** — Describe the component or feature you want to build.
   - Tip: Click the **Prompt Library** icon for pre-defined templates.
3. **Refine the Output** — If the generated code needs adjustment, provide feedback in chat.
   - Example: *"Add a required constraint to the Submit button."*
4. **Enter Draft Mode** — When satisfied, click **Review Proposed Edits**.

### Example Prompts — Building Components

| Goal | Prompt |
|---|---|
| Worker profile page | `"Create a PMD for a worker profile page that displays name, title, and start date."` |
| App shell with BO | `"Build a complete shell for a 'Project Tracker' app including a Business Object for Tasks and a dashboard page to view them."` |
| Business Object | `"Generate a Business Object for tracking 'Office Supplies' with fields for Item Name, Quantity, and Cost."` |
| GraphQL query | `"Build a GraphQL query to fetch all open job requisitions assigned to the current user."` |

### Example Prompts — Modifying Components

| Goal | Prompt |
|---|---|
| Add search bar | `"Update my 'EmployeeList' PMD to include a search bar at the top that filters by last name."` |
| Add validation | `"Add a validation rule to my existing 'SubmitExpense' script to ensure the total is greater than zero."` |
| Change field type | `"Modify the 'ProjectDetails' page to change the 'Status' field from a text input to a dropdown with 'Active', 'Pending', and 'Closed' options."` |
| Optimize query | `"Optimize the 'getAllWorkers' GraphQL query to also return the 'primaryPosition' for each worker."` |

---

## Draft Mode Workflow

All code generation follows a **Draft Mode lifecycle** to ensure safety — changes are staged as a draft and must be explicitly applied before they affect your app.

### Step 1 — Review Edits

When you enter Draft Mode, App Builder changes state:

- **Visual comparison** — A side-by-side diff shows additions in green and deletions in red.
- **Scoped Explorer** — The file tree filters to show only files impacted by the Agent's changes.
- **Read-Only** — The code editor is locked during review to prevent conflicts.

### Step 2 — Chat to Refine

You can continue chatting with Developer Agent while reviewing the draft.

> Example: *"The layout looks good, but can you change the primary button color to blue?"*

The Agent updates the draft in real-time — no need to leave the review environment.

### Step 3 — View in App Preview

Click **Open App Preview** to launch a temporary live instance of your app with the proposed changes applied. Use this to verify UI layout and logic before committing.

### Step 4 — Apply or Discard

| Action | Result |
|---|---|
| **Apply Changes** | Displays a checklist of all modified files; confirming commits the code and exits Draft Mode. |
| **Discard Draft** | Reverts all proposed changes and returns to the last saved state. |

> **Important:** Proposed changes are not saved until you click **Apply**. Refreshing your browser while in Draft Mode will discard the draft.

---

## Building and Deploying Custom Agents

### Prerequisites

- Familiarity with creating Extend Apps using App Builder.
- Orchestrate agent actions configured (if using orchestrations).
- Access to MCP Explorer to browse available tools.
- Connected to a Development Tenant.

### Steps

1. Open your Extend app in App Builder.
2. In the Developer Agent prompt, describe the agent to build.
   > Example: *"Build me an agent that gets my worker info."*
3. Review the suggested agent — it will include:
   - An agent definition (`.agent` file)
   - Skill files defining capabilities (`.agentskill` files)
4. (Optional) Prompt Developer Agent to edit skills.
   > Example: *"Add a skill to view my available time off."*
5. (Optional) In the **Skills** component, toggle to **Code** view to manually edit `.agentskill` files.
6. Click **Apply Changes**, then **Confirm**.
7. Click **Save and Deploy** in App Builder to deploy the agent to your tenant.
8. Click **View Agent Registry** to activate the agent in Agent System of Record (ASOR).
9. Select your custom agent from the Agent Registry.
10. Click **Configure Agent**.
11. Enable the **Status** toggle to make the agent available.
12. Populate **Available To** with the security groups that should have access.
13. Click **Activate**.

### Result

The custom agent can read, write, and take actions inside Workday on behalf of the user — and is automatically Agent-to-Agent (A2A) ready.

### Next Steps

- Click the **Play** icon in the App Builder sidebar to preview and test the agent.
- Click **Agent Traces** at the bottom of App Builder to view execution traces.

---

## Custom Agent Tools Reference

| Tool | Description |
|---|---|
| **Agent-Ready Tools MCP** | Calls Workday APIs that are agent-ready; includes LLM components. |
| **Orchestrate Actions MCP** | Calls Orchestrations registered as Agent Actions. Can include Pipedream Connectors, custom processing logic, and Workday REST/SOAP API calls. Use when your business has proprietary logic to leverage in the custom agent. |
| **Workday Live Data Query (LDQ)** | Connects to the Data Cloud as a query tool for SQL generation. |
| **Agent-to-User Interface (A2UI)** | Identifies the pattern for the agent to use when rendering UI elements in the Workday Chat Panel. The `.agentskill` file describes the UI. |

---

## Reading Agent Traces

### Overview

Every time a user sends a message to your deployed agent, the platform captures a full trace of the execution — which services were invoked, what was passed in, and what came back. Traces are viewable directly in App Builder.

### Key Nodes to Inspect

| Node | What It Shows |
|---|---|
| `AviatoTurboChatCIS` | The chat inference service where the model call happens. **Outputs** show tool calls made by the model. **Inputs** show the system prompt, conversation history, and tool definitions passed at inference time. |
| `A2UIMiddleware` | Handles rendering in the Chat Panel. **Inputs** show the raw payload from the agent. **Outputs** show what the Chat Panel received to render. |

### Debugging Tips

- **Did the model call a tool?** Check the Outputs of `AviatoTurboChatCIS` — tool calls appear as structured JSON.
- **What tools was the agent given?** Check the Inputs of `AviatoTurboChatCIS`.
- **Did the response render correctly?** Check the Outputs of `A2UIMiddleware`.
- **Comparing traces:** Compare a working trace against a failed one to quickly identify what changed.
- **Missing tool in Inputs?** Check your ASOR configuration and redeploy.

### Steps

1. Open your Extend app in App Builder.
2. Click the **Agent Traces** tab at the top.
3. Find the run you want to inspect and click **View trace details**.
   - Click **Refresh Table** if no rows appear — traces can take a few seconds after a run completes.
4. In the trace tree, click any node to expand it and view **Inputs** and **Outputs**.
5. Explore `A2UIMiddleware` to inspect Chat Panel rendering.
6. Explore `AviatoTurboChatCIS` to inspect the model call, tool list, and response.

---

## Previewing Agents

### Overview

Use Agent Preview to test your agent's responses and iterate quickly without redeploying to the tenant.

### Prerequisites

You must have completed at least one **Save and Deploy** and configured and activated the agent in ASOR.

### Steps

1. Open your Extend app in App Builder.
2. Select the agent you want to test.
3. Click the **Play** icon in the far-right sidebar to open Agent Preview.
4. Type into the Agent Preview to test the agent.

### Result

You can test your agent and its skills without redeploying to the tenant.

---

## Sample Prompts

### Component Generation

| Category | Prompt |
|---|---|
| List PMD | `"Build a PMD for a 'My Time Off Requests' page that shows a list of the current user's time-off requests with filters for status and date range."` |
| Detail PMD | `"Create a detail PMD for a Project business object that shows project name, owner, start/end dates, budget, and a related list of tasks."` |
| Wizard PMD | `"Build a wizard-style PMD with three steps for onboarding a new vendor: basic info, tax details, and banking details, with validation at each step."` |
| Dashboard PMD | `"Generate a dashboard PMD with three KPI tiles (open requests, pending approvals, overdue tasks) and a chart showing requests by status."` |
| Business Object | `"Create a business object called PurchaseOrder with fields for PO number, vendor, line items (as a related list), total amount, status, and created date."` |
| PMD Script – Validation | `"Write an onSubmit script for expenseReport.pmd that validates the total is under $5,000, checks that all line items have receipts attached, and then calls my submitExpense endpoint."` |
| PMD Script – Dynamic Filter | `"Write a script that, when a user selects a country, dynamically filters the 'State/Province' dropdown to only show options for that country."` |
| WQL Endpoint | `"Build a WQL endpoint that pulls all fields for the Worker business object where hireDate is within the last 90 days and status is 'Active'."` |
| GraphQL Query | `"Generate a GraphQL query against Workday that returns worker ID, legal name, job title, and supervisory organization for a given worker reference."` |
| Security Domain | `"Create a security domain for this app that allows HR Partners to read/write and Managers to read-only, and scaffold the permission checks in the relevant PMDs."` |

### Whole App Generation

| App | Prompt |
|---|---|
| IT Equipment Requests | `"Build me an Extend app for tracking internal IT equipment requests. Users submit a request, managers approve/reject, and IT admins see a queue of approved requests to fulfill."` |
| Training Management | `"Create a full Extend app for managing internal training courses. Include course catalog, enrollment, completion tracking, and a manager view showing team completion rates."` |
| Peer Recognition | `"Build an Extend app that lets employees submit peer recognition ('kudos') to coworkers. Include a feed page, a submission form, and a leaderboard view."` |
| Vendor Onboarding | `"Create a complete vendor onboarding app with a multi-step form for vendors, an internal review queue for procurement, and automatic notifications at each status change."` |
| Hackathon Portal | `"Generate an Extend app that serves as a hackathon project submission portal. Teams register, submit their project with description and links, judges score entries, and there's a public leaderboard."` |
| Contract Lifecycle | `"Build a contract lifecycle management app with stages (draft, review, signed, active, expired), document attachments, renewal reminders, and a search/filter view of all contracts."` |

### Debugging

| Issue | Prompt |
|---|---|
| Blank screen | `"One of my PMDs is showing a blank screen in preview. Help me figure out what's broken and fix it."` |
| Runtime error | `"I'm getting a runtime error when a user clicks a button on one of my pages. Walk me through debugging this and propose a fix."` |
| WQL error | `"One of my WQL endpoints is returning a 500 error. Can you diagnose what's wrong and suggest a correction?"` |
| Proactive bug scan | `"Are there any PMD script bugs or runtime errors currently in my app that a user might hit? Order them by severity."` |
| Security misconfiguration | `"My security domain is blocking valid users from accessing the app. Review my security configuration and tell me what's misconfigured."` |
| Pagination bug | `"My pagination on one of my list pages is skipping records between pages. Debug the WQL and pagination logic."` |

---

## Supported Components

Developer Agent can generate and modify:

| Category | Components |
|---|---|
| **App Config & UI** | Pages, AMD (App Metadata Document), SMD (Site Metadata Document) |
| **Logic** | PMD Scripts (full modules and within a PMD) |
| **Data & Integration** | Business Objects, Security Domains, Mock Data, Graph Queries, WQL (Workday Query Language) components |

> The agent is also connected to the full Workday documentation set, so it can provide guidance on other components outside this list when prompted.

---

## Best Practices

| Practice | Detail |
|---|---|
| **Be specific** | Instead of *"Make a list,"* try *"Create an Instance List on the 'Home' page that pulls data from the 'Supplies' BO."* |
| **Reference component names** | The Agent understands the app you are in. Reference specific existing component names in prompts for better results. |
| **Clear Chat for new contexts** | Use **Clear Chat** when moving to a completely different feature to reset the Agent's memory and improve accuracy. |
| **Review documentation sources** | When the Agent gives a conceptual answer, toggle **Show Documentation Sources** to see the underlying Workday documentation. |
| **Iterate in Draft Mode** | Continue refining in chat while in Draft Mode before applying changes — no need to restart the session. |

---

## Limitations and Known Issues

### Functional Limitations

| Limitation | Detail |
|---|---|
| **Character limit** | A single prompt can have a maximum of 10,000 characters. |
| **Draft Mode refresh** | Refreshing your browser while in Draft Mode discards the draft. Accept or reject changes before refreshing. |
| **Manual edits during generation** | You cannot manually edit code while the Agent is in a "Generating" or "Draft" state. |

### Known Issue: Local Disk Sync with Orchestrations

Local Disk Sync does not currently work for Orchestration Builder due to a bug. Workaround:

1. Build your app's Extend components locally in Developer Agent Desktop (without Orchestrations).
2. When you need to make Orchestration edits, upload your current changes via `wdcli upload`.
3. Open the newly uploaded application in Orchestration Builder on Developer Site (without Local Disk Sync). Make necessary edits and save.
4. Download the updated source via `wdcli download` and confirm your Orchestration edits were included.
5. Resume local development for Extend components in Developer Agent Desktop. Repeat steps 2–4 for future Orchestration changes.
