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
![Zapier workflow](<img width="1676" height="796" alt="Zapier Workflow Estate Agent Demo" src="https://github.com/user-attachments/assets/3e09daa2-3a81-4714-b45e-a19c2d5c8758" />
)

### The Google Sheet Lead Log
![Google Sheet Lead Log](<img width="1917" height="912" alt="Estate Agent Lead Log (Demo)" src="https://github.com/user-attachments/assets/c55b10ea-9784-4091-83c6-68e90a08cf8c" />
)

### Claude + Zapier MCP Setup
![Claude MCP setup](<img width="1629" height="807" alt="Claude + Zapier MCP setup" src="https://github.com/user-attachments/assets/e1b1a69d-02e4-4cb9-8b57-60262602983d" />
, <img width="1208" height="546" alt="Claude + Zapier MCP setup2" src="https://github.com/user-attachments/assets/e577cdec-74ab-49be-a427-4c83d025b12b" />, <img width="704" height="488" alt="Claude + Zapier MCP setup3" src="https://github.com/user-attachments/assets/ba62408e-f6b0-4c35-84c0-49ed1630cf0d" />, <img width="659" height="750" alt="Claude + Zapier MCP setup4" src="https://github.com/user-attachments/assets/2fb89a17-8acf-4df5-ab65-3efc9dc70a39" />, <img width="642" height="518" alt="Claude + Zapier MCP setup5" src="https://github.com/user-attachments/assets/290555b7-9ca7-4ac4-a145-1290ad0c6f60" />)

## Testing

A dummy enquiry ("Jane") was created to demonstrate that the workflow has something to process and that all three actions function end-to-end: the lead was logged, the enquirer was acknowledged, and the agent was alerted.

## What I'd Do Next

- Add error handling for failed actions (e.g., if the acknowledgement email fails to send).
- Test with multiple enquiry sources (e.g., web form, email, WhatsApp).
- Explore Make as an alternative to Zapier for comparison.

---

Built on 10 December 2026 as my first AI automation portfolio project.
