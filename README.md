# Daily News Summary AI Agent (n8n)

An [n8n](https://n8n.io) automation workflow in which an AI agent reads world and technology news from two RSS feeds, summarizes the last 24 hours with OpenAI GPT-4.1-mini, and can optionally e-mail the summary through Gmail.

Built as a course project on generating personal insights from data. The workflow is based on n8n's *ready-to-run AI workflow* template and extended with a settings node and a working e-mail step.

## Workflow

```
Manual Trigger
      │
      ▼
   Settings  (recipientEmail)
      │
      ▼
AI Summary Agent  ◄── OpenAI GPT-4.1-mini (language model)
      │           ◄── Tool: Tech News  (The Verge RSS)
      │           ◄── Tool: World News (BBC World RSS)
      ▼
Output (News summary)
      │
      ▼
Send summary with Gmail  (optional, disabled by default)
```

A visual version is in [workflow_diagram.html](workflow_diagram.html).

## What the agent does

The agent decides when to call the two RSS tools, then writes a summary that:
- uses the headings **World News** and **Tech News**
- covers the last 24 hours
- has at most 10 short bullet points, focusing on major events from credible sources
- leaves out commentary and news that is sad or distressing

## Setup

Requirements:
- n8n (self-hosted or n8n Cloud)
- an OpenAI API key
- a Gmail account (only for the optional e-mail step)

Steps:
1. In n8n, go to **Workflows → Import from File** and select [`AI_Agent_workflow.json`](AI_Agent_workflow.json).
2. Open the **OpenAI Model** node and connect your OpenAI credentials.
3. Click **Test workflow**. The summary appears in the **Output (News summary)** node.

### Optional: send the summary by e-mail

1. Open **Send summary with Gmail** and connect your Gmail account.
2. In the **Settings** node, set `recipientEmail` to the address that should receive the summary.
3. Enable the Gmail node (right-click → *Activate*). It is disabled by default so the workflow runs without Gmail credentials.

To get the summary every morning, replace the manual trigger with a **Schedule Trigger** (for example, daily at 08:00).

## Repository contents

| File | Description |
|---|---|
| `AI_Agent_workflow.json` | The n8n workflow (no credentials included) |
| `workflow_diagram.html` | Visual workflow diagram |
| `docs/Insight_researchpaper_EN.docx` | Project paper (English) |
| `docs/Insight_researchpaper_TR.docx` | Project paper (Turkish) |

## License

MIT
