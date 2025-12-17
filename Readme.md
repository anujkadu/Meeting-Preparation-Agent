# 🚀 FYNC: The Autonomous Meeting Prep Agent

> **10x Your Program Manager. Zero Minutes Spent on Prep.**
>
> *Built for the [Hacktimus] Hackathon by Fynd & Boltic.*

![FYNC Banner](https://img.shields.io/badge/Status-Hackathon_Project-orange?style=for-the-badge) ![Tech Stack](https://img.shields.io/badge/Stack-Boltic_MCP_Slack-blue?style=for-the-badge)

## 📖 Overview

**FYNC** (formerly Project Kailey) is an Agentic AI solution designed to act as a **Chief of Staff** for Technical Program Managers (TPMs). 

Instead of manually searching through calendars, Jira boards, and past meeting notes, FYNC lives directly in **Slack**. It autonomously orchestrates 10+ backend workflows to prepare you for meetings, flag risks, and manage task execution in real-time.

It is built on a **Microservice Control Plane (MCP)** architecture, allowing the AI to safely read/write data to the production database without hallucinations.

---

## ✨ Key Capabilities

FYNC is powered by **5 specialized tools** that the AI chooses intelligently based on user intent:

| Feature | Description | Tool Name (MCP) |
| :--- | :--- | :--- |
| **📅 Smart Calendar** | Fetches today's schedule with timezone awareness. "Prep" commands automatically check the calendar first. | `get_upcoming_meetings` |
| **🧠 Context Engine** | Summaries, sentiment analysis, and key decisions from the last 3 meetings with a partner. | `get_meeting_history` |
| **📉 Risk Radar** | Instantly finds open blockers, high-priority risks, or specific tasks for any team member. | `get_open_risks` |
| **✍️ Task Executor** | Closes or updates tasks. **Safety First:** Auto-resolves Task IDs before execution to prevent errors. | `update_action_status` |
| **🗞️ Catch-Up** | Generates executive summaries for any natural language timeframe (e.g., "Reliance updates from last week"). | `get_batch_summaries` |

---

## 🛠️ Architecture & Tech Stack

FYNC follows a **Headless Agent** pattern where the "Brain" (LLM) is decoupled from the "Body" (Tools).

* **Frontend Interface:** [Slack](https://slack.com/) (Bot User)
* **Orchestration Engine:** [Boltic.io](https://boltic.io/)
* **Agent Framework:** MCP (Microservice Control Plane) Server
* **Data Layer:** Boltic Tables (PostgreSQL)
* **Integration Sources:** * Gmail (Scraped via workflow)
    * FireFlies.ai (Meeting transcripts)

### The Workflow Flow
1.  **User** asks a question in Slack (`@FYNC Prep me for Jio`).
2.  **Slack API** sends the payload to the Boltic Agent Endpoint.
3.  **The Agent** analyzes intent and selects the `get_meeting_history` tool.
4.  **The Tool** triggers a Boltic Workflow:
    * *Step 1:* SQL Query to fetch raw logs.
    * *Step 2:* LLM Node to summarize & extract sentiment.
5.  **Response** is formatted and sent back to Slack.

---

## 🚀 Installation & Setup

### Prerequisites
* A **Boltic** Account.
* A **Slack** Workspace (with App creation permissions).
* Data sources (or sample CSVs for meetings/tasks).

### Step 1: Database Setup
Create 3 Tables in Boltic with the following schemas:
* `meetings` (id, title, start_time, partner_name)
* `meeting_summary` (meeting_id, transcript, summary, sentiment)
* `meeting_actions` (action_id, description, assignee, status, priority)

### Step 2: Deploy Workflows
Import the 5 JSON workflow files located in the `/workflows` folder of this repo. 
* *Note:* Ensure you update the SQL nodes to match your table names.

### Step 3: Configure MCP Server
1.  Go to **Boltic > Agent > Tools**.
2.  Register each workflow as a tool using the `snake_case` naming convention (e.g., `get_open_risks`).
3.  **System Prompt:** Copy the `system_prompt.txt` file content into your Agent's instructions.

### Step 4: Connect Slack
1.  Create a new App in [Slack API](https://api.slack.com/apps).
2.  Enable **Socket Mode** or **Event Subscriptions**.
3.  Add Scopes: `app_mention`, `chat:write`, `im:history`.
4.  Paste the **Bot Token** and **Signing Secret** into Boltic.

---

## 🗣️ Usage Examples

**1. The Morning Briefing**
> "What does my day look like?"
> *(Returns a list of meetings sorted by time for Today)*

**2. The Deep Dive Prep**
> "Prep me for the Jio meeting."
> *(Checks calendar -> Finds 'Jio Sync' -> Pulls last 3 summaries -> Warns about negative sentiment)*

**3. Action Management**
> "Mark the API Schema task as closed."
> *(Agent searches for 'API Schema' ID -> Calls Update Tool -> Confirms 'Task ac_509 closed')*

**4. Executive Catch-Up**
> "Catch me up on everything related to Fynd from the last 3 days."
> *(Generates a bulleted summary of all interactions)*

---

## 🏆 Acknowledgments

* **Hacktimus Hackathon:** For the platform and opportunity.
* **Boltic Team:** For the robust low-code workflow builder.
* **Fynd:** For the ecosystem support.

---

*Built with ❤️ and ☕ by Anuj Sachin Kadu*