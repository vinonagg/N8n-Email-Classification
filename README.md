# N8n Email Classification

An n8n workflow that checks unread Gmail messages, classifies them with
an OpenAI model, and sends a formatted Slack notification based on the
classification.

## Workflow

``` text
Gmail Trigger
     |
     v
Classify Email
     |
     +--> Urgent ---------> Slack
     +--> Support Request -> Slack
     +--> Sales Inquiry ---> Slack
     +--> Other ----------> Slack

OpenAI Model ---> Classify Email
```

## What it does

1.  Checks Gmail for unread emails every 5 minutes.
2.  Sends the email subject, sender, and snippet to the AI classifier.
3.  Classifies messages as:
    -   **Urgent** --- time-critical issues such as outages, security
        incidents, or urgent client requests.
    -   **Support Request** --- customer questions, help requests, bug
        reports, or technical support.
    -   **Sales Inquiry** --- pricing, quotes, demos, partnerships, or
        new business.
    -   **Other** --- fallback category.
4.  Sends a formatted Slack notification for the resulting category.

## Requirements

-   A running n8n instance.
-   Gmail credentials configured in n8n.
-   OpenAI credentials configured in n8n.
-   Slack credentials configured in n8n.
-   The Slack app/bot must have access to the target channel.

## Import the workflow

1.  Open n8n.
2.  Import `Email Classification (OpenAI + Slack) - GitHub Safe.json`.
3.  Reconnect the required n8n credentials:
    -   Gmail on `New Email Received`
    -   OpenAI on `OpenAI Model`
    -   Slack on the Slack notification nodes
4.  Verify the Slack channels.
5.  Test the workflow.
6.  Activate it after successful testing.

## Credentials and secrets

This repository intentionally contains a GitHub-safe workflow.

Do **not** commit API keys, OAuth tokens, passwords, n8n API keys, MCP
access tokens, or Claude Desktop MCP configuration.

Use n8n's credential system for service credentials.

Common secret files that should remain outside Git include:

``` text
.env
.env.*
credentials.json
secrets.json
claude_desktop_config.json
```

The repository includes a `.gitignore` to help prevent accidental
commits.

## Slack setup

The Slack credential used by n8n must have permission to post to the
selected channel.

If Slack returns `not_in_channel`, add the Slack app/bot to the target
channel and test again.

## OpenAI model

The workflow uses an OpenAI chat model for classification.

Keep model parameters compatible with the selected model. Some models do
not support sampling parameters such as `temperature`.

## Gmail trigger

The Gmail trigger checks for unread messages every 5 minutes.

For production use, consider adding processing/deduplication logic if
repeated notifications must be prevented.

## Slack notifications

  Classification    Notification
  ----------------- --------------------------
  Urgent            🚨 Urgent Email
  Support Request   🛠️ Support Request Email
  Sales Inquiry     💰 Sales Inquiry Email
  Other             📩 Other Email

Each notification contains the sender, subject, and email preview.

## Repository structure

``` text
N8n-Email-Classification/
├── .gitignore
├── Email Classification (OpenAI + Slack) - GitHub Safe.json
└── README.md
```

## Security

Never commit:

-   OpenAI API keys
-   Slack OAuth/access tokens
-   Gmail OAuth secrets
-   n8n API keys
-   n8n MCP access tokens
-   Claude Desktop MCP configuration containing tokens
-   Passwords or other credentials

If a secret is accidentally committed, rotate or revoke it immediately.
Removing it from the latest commit does not necessarily remove it from
Git history.

## Possible improvements

-   Use separate Slack channels for each classification.
-   Include the Gmail message URL in Slack.
-   Add a priority score.
-   Add human approval for urgent messages.
-   Store classifications in a database or spreadsheet.
-   Add an n8n error workflow.
-   Add duplicate-message protection.
-   Add execution monitoring.

## License

Add the license appropriate for your project before publishing this
repository publicly.
