# n8n Sales Automation Workflow

This repository contains a sample workflow for sales automation using n8n. After receiving information from a website form, this workflow automatically saves the data to Google Sheets, sends a welcome email, and posts a notification to Telegram.

## Features
- Receive data via Webhook
- Store in Google Sheets
- Send automatic emails using SMTP
- Send notifications to Telegram

## Prerequisites
- An installed instance of n8n (local or server)
- A Google account with access to Google Sheets
- A Telegram bot and its token
- Access to an SMTP server to send emails

## Setup
1. Import the `workflow.json` file into your n8n:
- In the n8n UI, select the `Import from File` option and upload the JSON file.
 2. For each node, set up the required credentials:
- **Google Sheets**: Set up a service account or OAuth2.
- **Email (SMTP)**: Enter your SMTP server settings.
- **Telegram**: Enter the bot token and the destination Chat ID.
3. Replace the following placeholder values ​​with actual information:
- `YOUR_GOOGLE_SHEET_ID`: Google Sheet ID (part of the sheet URL)
- `YOUR_FROM_EMAIL`: Sender email address
- `YOUR_TELEGRAM_CHAT_ID`: Telegram Chat ID (you can get it from the @userinfobot bot)
4. Enable the workflow and place the Webhook URL in your website form.

## Workflow Structure
![Workflow Diagram](diagram.png) <!-- Add an image of the diagram if you want -->

1. **Webhook Trigger**: The point where data is entered from the form. 
2. **Save to Google Sheets**: Save customer information.
3. **Send Welcome Email**: Send a welcome email.
4. **Telegram Notification**: Notify your sales team.

## Customization
- You can change the fields received according to your form (in the Webhook node and Google Sheets).
- Edit the email template and Telegram message text.
- Add other nodes such as sending an SMS, creating a task in Trello, or connecting to a CRM.

## License
This project is released under the MIT license. You are free to use it commercially.

---

**Developer:** [Your Name] 
**Contact:** [Your Email]
