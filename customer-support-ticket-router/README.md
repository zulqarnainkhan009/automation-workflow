# Customer Support Ticket Router

A support form that reads the customer's message, decides which team it belongs to, saves the ticket in Google Sheets, and emails the customer a confirmation.

## How it works

1. The customer fills a form with their name, email, and message.
2. A Switch node checks the message for keywords.
3. Billing words like refund, payment, bill, charged, or invoice go to the Billing tab.
4. Technical words like error, login, password, crash, or not working go to the Technical tab.
5. Anything else goes to the General tab.
6. The ticket is saved in Google Sheets with the status New.
7. The customer gets a confirmation email from the right team.

## Tools used

- n8n
- n8n Form Trigger
- Switch node with keyword matching
- Google Sheets
- Gmail

## Google Sheet setup

Create a sheet with three tabs named Billing, Technical, and General.
Each tab needs these columns in the first row:

| Name | Email | Message | Status |
| --- | --- | --- | --- |

## Setup

1. Import `customer-support-ticket-router.json` into n8n.
2. Connect your Google Sheets account and select your sheet in all three Sheets nodes.
3. Connect your Gmail account in all three Gmail nodes.
4. Run the workflow and submit the form to test it.

## Example

Message: "I not received my payment"

Result: The word payment is found, so the ticket is saved in the Billing tab and the customer receives a billing confirmation email.
