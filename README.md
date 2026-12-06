# n8n-ai-agent-gmail
AI-powered Gmail unread email summarization using n8n and OpenAI.
# n8n AI Agent for Gmail – Unread Email Summariser

## Project Overview

This project is an AI-powered Gmail automation workflow built using **n8n**. It automatically retrieves the latest five unread emails, generates a one-line AI summary for each email, and sends all five summaries to the user's Gmail account in a single email.

## Problem Statement

Unread emails can accumulate quickly, making it difficult to identify important information. This workflow automates email summarisation using n8n, Gmail, and an AI language model.

## Workflow Architecture

```text
Manual Trigger
      |
      v
Gmail – Get Many Messages
      |
      v
AI Agent – Summarise Emails
      |
      v
OpenAI Chat Model
      |
      v
Aggregate – Combine Summaries
      |
      v
Gmail – Send Summary Email
```

## Technologies Used

- **n8n** – Workflow automation
- **Gmail API** – Retrieve unread emails and send summaries
- **AI Agent** – Generate email summaries
- **OpenAI Chat Model** – Understand and summarise email content

## Workflow Configuration

### 1. Manual Trigger

Starts the workflow manually.

### 2. Gmail – Get Many Messages

- Resource: Message
- Operation: Get Many
- Return All: Disabled
- Limit: 5
- Read Status: Unread
- Simplify: Enabled

Retrieves the latest five unread emails.

### 3. AI Agent – Email Summarisation

The AI Agent processes each email and generates a concise summary.

**AI Prompt:**

```text
Summarize this email in exactly ONE line.

Maximum 20 words.
Describe the main purpose or important information.
Do not include a greeting.
Do not include a heading.
Do not include explanations or extra text.
Do not invent information.

Sender: {{ $json.from }}
Subject: {{ $json.subject }}
Preview: {{ $json.snippet }}

Return only the summary.
```

### 4. OpenAI Chat Model

Connect the OpenAI Chat Model to the AI Agent.

- Model: gpt-4o-mini
- Credential: Configured securely in n8n

### 5. Aggregate Node

Combines the individual AI summaries into one output field.

- Aggregate: Individual Fields
- Input Field: `output`
- Destination Field: `summaries`

### 6. Gmail – Send Summary Email

Sends all five summaries in one email.

- Resource: Message
- Operation: Send
- To: Your Gmail address
- Subject: Your 5 Unread Emails – AI Summary
- Email Type: Text

**Message expression:**

```javascript
{{ $json.summaries.join('\n\n') }}
```

## Expected Output

The workflow sends one email containing five separate AI-generated summaries.

Example:

```text
1. Your meeting has been scheduled for tomorrow at 10 AM.

2. Your account statement is available for download.

3. The project deadline has been updated to Friday.

4. Your subscription payment was successfully processed.

5. A new course enrollment confirmation has been received.
```

*The above summaries are illustrative examples.*

## Project Structure

```text
n8n-ai-agent-gmail/
│
├── README.md
├── Unread_Email_Summariser.json
│
└── screenshots/
    ├── workflow-canvas.png
    └── summary-email.png
```

## How to Run

1. Open your n8n instance.
2. Open the `Unread Email Summariser` workflow.
3. Ensure Gmail and AI credentials are configured.
4. Click **Execute Workflow**.
5. Check the Gmail Send node execution output.
6. Open your Gmail inbox and verify the summary email.

## Security

- Gmail OAuth credentials are stored in n8n credentials.
- OpenAI API credentials are stored securely in n8n.
- Do not upload API keys, OAuth client secrets, access tokens, or refresh tokens to GitHub.
- Review the exported workflow JSON before publishing it.

## Deliverables

- [ ] Completed n8n workflow
- [ ] Exported workflow JSON
- [ ] Screenshot of the complete workflow canvas
- [ ] Screenshot of the received summary email
- [ ] GitHub repository

## Conclusion

This project demonstrates how n8n, Gmail, and AI Agents can automate email management. It reduces manual email reading by converting unread emails into concise summaries and delivering them in one organised message.
