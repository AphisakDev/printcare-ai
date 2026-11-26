# PrintCare AI: Smart Repair-Request Triage with n8n + Gemini

A small automation project that turns a plain repair-request form into a triaged, logged and acknowledged ticket, with no manual work in between.

> **Note:** "PrintCare" is a fictional company I made up for this demo. All names, phone numbers and emails in the screenshots are sample data.

![Workflow canvas](images/workflow_canvas.png)

## The problem

A printer and office-equipment repair shop receives requests from many customers. Someone has to read each message, decide how urgent it is, tell a technician, reply to the customer and keep a record. When a customer's printer is down and they need it today, a slow reply costs them money.

## What it does

1. **Customer submits a repair form** (company, contact, phone, email, printer model, symptoms).
2. **Gemini classifies the request** into a category (paper jam, ink/toner, connectivity, hardware failure, other), rates urgency (high / medium / low) and writes a short summary for the technician plus safe first-aid steps for the customer.
3. **Urgent requests (`สูง` / high) trigger an instant LINE alert** to the technician.
4. **The customer gets an automatic confirmation email** with the details and the suggested first-aid steps.
5. **Every request is logged to Google Sheets** as a simple repair log.

| Form | LINE alert to technician |
|---|---|
| ![Form](images/form.png) | ![LINE alert](images/line_alert.png) |

| Auto-reply email | Repair log in Google Sheets |
|---|---|
| ![Email reply](images/email_reply.png) | ![Google Sheet](images/google_sheet.png) |

## How it works

```
Repair Request Form
        │
AI Classify Request (Gemini)
        │
Parse AI Result (JavaScript)
        ├──► Is Urgent? ──(yes)──► LINE Alert to Technician
        ├──► Auto-reply to Customer (Email)
        └──► Log to Google Sheets
```

| Node | Purpose |
|---|---|
| Repair Request Form | n8n Form Trigger, collects the request |
| AI Classify Request | Google Gemini "Message a model", returns structured JSON |
| Parse AI Result | Code node. Merges form data with the AI output and falls back to a safe default if the model returns malformed JSON |
| Is Urgent? | If node, routes only high-urgency requests to LINE |
| LINE Alert to Technician | HTTP Request to the LINE Messaging API (push message) |
| Auto-reply to Customer | Send Email (SMTP) |
| Log to Google Sheets | Appends one row per request |

### Prompt design

The prompt asks Gemini to reply with **JSON only**, lists the allowed categories, and defines clear urgency rules (e.g. "printer unusable and customer needs it today" is high). The Code node strips any Markdown fences before parsing, and if parsing still fails the request is logged as medium urgency with a note to review it manually, so one bad AI response never breaks the flow.

## Tech stack

- [n8n](https://n8n.io) (self-hosted, run locally)
- Google Gemini API (free tier from Google AI Studio)
- LINE Official Account + Messaging API
- Gmail SMTP (App Password)
- Google Sheets (OAuth2)
- JavaScript (Code node)

## Setup

1. **Run n8n** locally: `npx n8n` and open `http://localhost:5678`.
2. **Import** `workflow.json` (Workflow menu → Import from file).
3. **Create credentials** and attach them to the nodes:
   - **Google Gemini (PaLM) API**: API key from Google AI Studio.
   - **LINE** (Header Auth on the HTTP Request node): name `Authorization`, value `Bearer <your channel access token>`.
   - **SMTP**: `smtp.gmail.com`, port 465, SSL/TLS on, your Gmail and an [App Password](https://support.google.com/accounts/answer/185833) (requires 2-step verification).
   - **Google Sheets OAuth2**: create a Google Cloud project, enable the **Google Sheets API** and **Google Drive API**, create an OAuth client (Web application) with redirect URI `http://localhost:5678/rest/oauth2-credential/callback`, then add yourself as a test user.
4. **Replace the placeholders** in the workflow:
   - `YOUR_LINE_USER_ID` in the LINE node (the recipient's LINE user ID)
   - `your-email@example.com` in the email node
   - Pick your own spreadsheet in the Google Sheets node
5. **Prepare the sheet.** Create a Google Sheet with this header row in A1:

   ```
   submittedAt  company  contactName  phone  email  printerModel  problem  category  urgency  summary  status  firstAid
   ```
6. **Publish** the workflow and open the form's Production URL.

## Design notes

- **The notification channel is swappable.** LINE is used because it is common in Thailand, but the HTTP Request node can be replaced with Telegram, Slack or Microsoft Teams without changing the rest of the flow.
- **Secrets never live in the workflow file.** All keys and tokens are stored as n8n credentials, and personal identifiers were removed from the exported JSON.
- **Fault tolerance.** The AI step is the only unpredictable part, so its output is parsed defensively.

## Ideas for further development

- Retry and error-notification workflow (n8n Error Trigger) if Gemini, LINE or SMTP fails
- Let customers attach a photo of the error and have the model read it
- A status column the technician can update, with an automatic "technician assigned" email
- Detect duplicate requests from the same company and printer
- Daily summary report of open urgent tickets
- Deploy on a small server or Docker so the form is available 24/7

## About

Built by **Aphisak Ngaotham** as a hands-on practice project in workflow automation and AI integration. It is a learning project, so feedback and suggestions are very welcome.
