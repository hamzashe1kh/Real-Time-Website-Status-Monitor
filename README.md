# Real-Time-Website-Status-Monitor

![Workflow Screenshot](workflow.png)
*Caption: The n8n orchestration workflow handling an incoming server failure event, logging it to Airtable, and routing emergency alerts.*

## Overview
The Real-Time-Website-Status-Monitor is a decoupled, highly resilient orchestration pipeline built to handle website and server downtime events. Rather than relying on inefficient continuous polling loops that waste server compute, this system utilizes an event-driven Webhook architecture.

External monitoring services (like Checkly, Cronitor, or UptimeRobot) handle the heavy lifting of network pinging. When an anomaly is detected, a secure JSON payload is pushed to n8n. The system instantly acknowledges the receipt, logs the incident state to a database for historical auditing, and intelligently routes the payload to specific escalation channels (Discord and Email) based on whether the event is a **Crash** or a **Recovery**.

## Key Features
* **Decoupled Event-Driven Logic**: The workflow only executes when a state change occurs, drastically reducing API calls and server overhead compared to traditional CRON-based polling.
* **Zero-Timeout Handshakes**: Features an immediate HTTP `200 OK` response node right after the trigger to prevent external monitoring services from timing out and spamming duplicate webhooks.
* **Stateful Incident Logging**: Automatically parses the incoming JSON payload and appends structured records (Latency, Status, Error Details, Timestamps) to an Airtable database for SLA tracking.
* **Intelligent Routing**: Utilizes a Switch node with regex/string-matching logic to independently route `ALERT_FAILURE` (Red Alerts) and `ALERT_RECOVERY` (Green All-Clear) events.
* **High Availability (Resilience)**: Node-level error handling (`Continue On Error`) is explicitly enabled. If a third-party API (e.g., Airtable) experiences an outage, the workflow bypasses the error and guarantees the critical Discord/Email alerts are still dispatched.
* **Custom Header Authentication**: The webhook endpoint is secured via an `x-webhook-secret` HTTP header, preventing unauthorized public POST requests from triggering false alarms.

## Tech Stack
* **Orchestration**: [n8n](https://n8n.io/) (Self-hosted or Cloud)
* **Reverse Proxy / Tunneling**: [Ngrok](https://ngrok.com/) (For exposing local environments)
* **External Pinging**: [Checkly](https://www.checklyhq.com/) / UptimeRobot
* **Database**: [Airtable](https://airtable.com/)
* **Alerting Channels**: Discord (Webhooks) & Custom SMTP (Gmail/Outlook)

---

## Setup & Installation

### ⚠️ Important: Configuration & Sanitization
This repository contains a sanitized export of the n8n workflow (`workflow.json`). To protect privacy, all personal emails, database IDs, and credentials have been removed. **You must manually edit the nodes after importing the file to restore functionality.**

### 1. Backend Setup (n8n)
1. Open your n8n workspace.
2. Select **Import from File** and upload the `workflow.json` provided in this repository.
3. Open the imported workflow and replace the following placeholder variables inside the nodes:
   * **Send an Email Nodes**: Replace `SENDER_EMAIL@example.com` and `RECEIVER_EMAIL@example.com` with your actual email addresses.
   * **Airtable Node**: Replace `YOUR_AIRTABLE_BASE_ID` and `YOUR_AIRTABLE_TABLE_ID` with the IDs found in your Airtable URL.
4. Re-authenticate the nodes by creating new credentials for:
   * **Header Auth** (Create a password for your Webhook, e.g., `webhook911`).
   * **Airtable** (Provide your Personal Access Token).
   * **Discord** (Provide your Discord Channel Webhook URL).
   * **SMTP** (Provide your App Password and SMTP server details).

### 2. Database Setup (Airtable)
Create a new Airtable base with the following exact column headers to match the JSON mapping:
* `Monitor Name` (Single line text)
* `URL` (URL)
* `Event Type` (Single line text)
* `Details` (Single line text)
* `Latency` (Number)

### 3. External Monitor Setup (Checkly / Cronitor)
If you are running n8n locally, expose your port (e.g., 5678) using a reverse proxy like Ngrok:
```bash
ngrok http --url=your-static-domain.ngrok-free.app 5678
```

In your external monitoring service, configure the Webhook Alert Channel with the following settings:
* **Method**: `POST`
* **URL**: `https://your-domain/webhook/website-monitor`
* **Header**: Key: `x-webhook-secret` | Value: *[Your Secret Password]*
* **JSON Payload**:
```json
{
  "monitor_name": "{{ALERT_TITLE}}",
  "monitor_url": "{{CHECK_NAME}}",
  "event_type": "{{ALERT_TYPE}}",
  "details": "Status Code: {{RESPONSE_STATUS}}",
  "latency": "{{RESPONSE_TIME}}"
}
```

---

## Usage & Testing

1. **Activate the Workflow**: Toggle the workflow to **Active** in the top right corner of the n8n canvas.
2. **Simulate an Outage**: In your external monitor, change the target URL to a guaranteed failure endpoint (e.g., `https://httpstat.us/404`).
3. **Verify Escalation**: Wait 60 seconds. You should observe:
   * A new record appended in **Airtable**
   * A red alert ping in **Discord**
   * An emergency report in your **email inbox**
4. **Simulate Recovery**: Revert the target URL to a healthy domain (e.g., `https://google.com`). Within 60 seconds, a green recovery notification will be dispatched across all channels.