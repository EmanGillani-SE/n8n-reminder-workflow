# n8n-reminder-workflow
n8n automation that sends a scheduled reminder email through Gmail
# Reminder Notification Workflow (n8n)

An n8n automation that sends a reminder notification email through Gmail at a scheduled time, with no manual effort.

## How it works

Schedule Trigger → Edit Fields → Gmail (Send a message)

1. **Schedule Trigger:** starts the workflow at a fixed time or interval.
2. **Edit Fields:** sets the reminder content (subject, message, recipient).
3. **Gmail:** sends the reminder email.

## Tools and technologies

- n8n (self-hosted, runs at `localhost:5678`)
- Gmail (Google OAuth2)

## How to use

1. Download `workflow.json` from this repository.
2. Open n8n and choose **Import from file**.
3. In the Gmail node, connect your own Gmail account.
4. Edit the reminder subject, message and recipient in the Edit Fields node.
5. Click **Execute workflow** to test, then **Publish** to activate the schedule.

## Screenshot

![Workflow](workflow.png)

## Author

Iman
