# Automated API Payload & Metrics Pipeline

A JIRA-connected agentic AI workflow that automatically detects 
mid-sprint scope creep and generates impact reports in Google Sheets.

## Live Workflow
View Live Workflow: https://saidileep.app.n8n.cloud/workflow/HO6hOdpOUvpvph6S 
## What It Does

- **Connects to JIRA API** — pulls live sprint data automatically
- **Detects scope creep** — identifies stories added after sprint start
- **Groups by user** — shows who added what and when
- **Calculates impact** — original committed stories affected
- **Generates AI report** — OpenAI produces executive summary
- **Writes to Google Sheets** — automatic daily reporting

## Tech Stack

- n8n (workflow orchestration)
- JIRA REST API (data source)
- OpenAI GPT-4 (report generation)
- Google Sheets API (output)
- Scheduled daily trigger

## Business Problem Solved

Scrum Masters and PMs spend hours manually tracking who added 
stories mid-sprint and what got impacted. This agent does it 
automatically every morning in seconds.

## Sample Output

- Sprint Overview table with scope creep %
- Stories grouped by user who added them
- At-risk stories with reasons
- 3 prioritized actions for PO and SM
- All written automatically to Google Sheets

## Impact

- Eliminates manual sprint tracking effort
- Real-time visibility into scope creep by user
- Runs automatically every day — zero manual effort
- Scalable to any JIRA project
