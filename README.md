# AI Lead Management Agent

An automated, no-code lead intake, company enrichment, and outreach tracking workflow built on **Make.com**. When a prospective client submits an inquiry form, an AI agent researches their company via live Google Search, summarizes their business profile, logs the enriched lead into Google Sheets, sends an acknowledgement email, and updates the outreach status in real time.

![AI Lead Management Agent Workflow](Workflow-diagram.png)

## Tech Stack & Integrations

* **Orchestration:** Make.com
* **Lead Capture:** Tally Forms (`Watch New Responses`)
* **AI & Research:** Make AI Agent + SerpApi (`Search Google`)
* **CRM / Lead Tracking:** Google Sheets (`Add a Row`, `Update a Cell`)
* **Email Automation:** Gmail (`Send an Email`)

## How the Workflow Works

1. **Lead Intake (Tally):** Triggers automatically whenever a new inquiry is submitted with the lead's **Name**, **Company Name**, and **Email ID**.
2. **Company Research & Enrichment (Make AI Agent + SerpApi):** The AI Agent takes the submitted company name, runs a live Google Search through SerpApi, and generates a concise summary of the inquiring company.
3. **Initial Lead Logging (Google Sheets — Add a Row):** Appends a new record to the tracking sheet with the following columns:
   * `Name`
   * `Company Name`
   * `Summary` (AI-generated company overview)
   * `Status` (initialized as `Pending`)
4. **Lead Acknowledgement (Gmail):** Sends an automated acknowledgement email to the lead using a standardized template.
5. **Status Reconciliation (Google Sheets — Update a Cell):** Once the email is dispatched, the final module updates the `Status` cell for that specific row from `Pending` to `Email Sent`.

## Repository Contents

* `ai-lead-management-blueprint.json` — Exported and sanitized Make.com scenario blueprint.
* `workflow-diagram.png` — Visual architecture of the Make.com scenario.

## How to Import & Run

1. Download `ai-lead-management-blueprint.json` from this repository.
2. In your **Make.com** dashboard, create a new scenario, click the **three dots (`...`)** menu at the bottom toolbar, and select **Import Blueprint**.
3. Upload the `.json` file and connect your own **Tally**, **SerpApi**, **Google Sheets**, and **Gmail** accounts.
4. Create a Google Sheet with the headers `Name`, `Company Name`, `Summary`, and `Status`, then map the Sheet ID in both Google Sheets modules.
5. Turn on the scenario and submit a test entry through your Tally form.

## Planned Enhancements

* **Dynamic Email Personalization:** Replace the fixed acknowledgement template with AI-generated, context-aware email copy tailored to the company summary returned by SerpApi.
* **Lead Qualification & Scoring:** Prompt the AI Agent to classify leads by industry or company size and route high-priority inquiries to a dedicated notification channel.
* **Error Handling:** Add fallback routing in case a company name returns no search results or an email fails to send.
