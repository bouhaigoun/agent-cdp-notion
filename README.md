# AI Project Management Agent — Notion CDP

## Demo

[▶ Watch the demo (3 min)](https://www.loom.com/share/d9dce59e133b4208bdb6ced47609f2fe)

Autonomous AI agent for IT project management, connected to Notion and controlled in natural language.

## Stack

n8n 2.19.5 • Mistral API • Notion API • Microsoft Graph • Azure AD • Gmail

## Features

- Create, list and update tasks in Notion
- Generate meeting reports from raw dictation
- Manage project risks (create, update, track)
- Create and browse sprints
- Send automatic email follow-ups via Gmail
- Schedule Teams/Outlook meetings via Microsoft Graph

## Architecture

```text
[Chat Trigger]
      │
      ▼
 [AI Agent] ◄──── [Memory (buffer)]
      │
      ├──── [Mistral Cloud Chat Model]
      │
      │  Notion Tools
      ├──── Create Task Notion
      ├──── Search Tasks
      ├──── Update Task
      ├──── Set Assignee
      ├──── Get Projects
      ├──── Create Reunion
      ├──── Search Reunions
      ├──── Create Risk
      ├──── Update Risk
      ├──── Search Risks
      ├──── Create Sprint
      ├──── Search Sprints
      │
      │  Email & Calendar
      ├──── Send Follow-up Gmail
      ├──── Create Outlook Event
      │
      │  Azure (OAuth token)
      ├──── Get Azure Token
      ├──── Store Azure Token
      └──── JSON Validator
```

## Requirements

- [n8n](https://n8n.io) (tested on 2.19.5)
- [Mistral AI](https://console.mistral.ai) account with API key
- Notion workspace with a configured integration
- Gmail account connected to n8n
- Azure AD application (for Microsoft Graph / Teams)

## Setup

1. Import `workflow_public.json` in n8n via **Settings → Import workflow**
2. Create credentials in n8n:
   - Notion API
   - Mistral Cloud
   - Gmail OAuth2
   - Microsoft Outlook OAuth2 (Azure AD, delegated permissions)
3. In each Notion node, replace database IDs with your own
4. In the `AI Agent` node, update Notion member UUIDs and team emails
5. Activate the workflow

## Environment Variables

Copy `.env.example` to `.env` and fill in the values:

```env
N8N_API_KEY=
NOTION_TOKEN=
MISTRAL_API_KEY=
AZURE_CLIENT_ID=
AZURE_TENANT_ID=
AZURE_CLIENT_SECRET=
AZURE_OPENAI_ENDPOINT=
AZURE_OPENAI_KEY=
```

## Context

Built as part of an IT Project Management specialization in agentic AI.
Use case: Azure migration for an SMB, project piloting in natural language
via an AI agent connected to Notion.