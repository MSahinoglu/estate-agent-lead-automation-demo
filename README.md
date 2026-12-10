# estate-agent-lead-automation-demo
An end-to-end lead-handling automation built with Zapier and Claude (via Zapier's MCP server). A dummy estate-agent enquiry triggers three downstream actions: logging the lead to Google Sheets, sending an acknowledgement email to the enquirer, and alerting the agent.

## The Problem

Estate agents receive enquiries from multiple sources and need to manually log each lead, reply to the enquirer, and notify the relevant agent. This is repetitive and error-prone. This demo shows how a single trigger can automate the whole follow-up process.

## How It Works

1. **Trigger:** A new enquiry arrives (simulated with a dummy lead for "Jane").
2. **Action 1 — Log the lead:** A new row is added to the "Estate Agent Lead Log" Google Sheet, with columns: Received At, Name, Email, Phone, Property, Message, Source, Acknowledged At, Status.
3. **Action 2 — Acknowledge the enquirer:** An acknowledgement email is automatically sent to the enquirer.
4. **Action 3 — Alert the agent:** A notification email is sent to the estate agent.

All three actions run from one trigger.

## Tech Stack

- **Zapier** — workflow automation
- **Claude** — connected to Zapier via Zapier's MCP server; the setup is saved as a reusable skill in Claude
- **Google Sheets** — lead logging
- **Gmail** — acknowledgement and agent-alert emails

## Screenshots

### The Zapier Workflow
![Zapier workflow](screenshots/zapier-workflow.png)

### The Google Sheet Lead Log
![Google Sheet Lead Log](screenshots/google-sheet-lead-log.png)

### Claude + Zapier MCP Setup
![Claude MCP setup](screenshots/claude-mcp.png)

## Testing

A dummy enquiry ("Jane") was created to demonstrate that the workflow has something to process and that all three actions function end-to-end: the lead was logged, the enquirer was acknowledged, and the agent was alerted.

## What I'd Do Next

- Add error handling for failed actions (e.g., if the acknowledgement email fails to send).
- Test with multiple enquiry sources (e.g., web form, email, WhatsApp).
- Explore Make as an alternative to Zapier for comparison.

---

Built on 10 December 2026 as my first AI automation portfolio project.
