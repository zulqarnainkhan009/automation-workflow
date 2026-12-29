# Gmail Order Notification

An n8n workflow that checks Gmail every minute.
If an email subject contains the word "order",
it sends a notification email with the sender,
subject, and order details.

## Nodes Used
- Gmail Trigger
- IF
- Gmail (Send Message)

## How to Use
1. Import workflow.json into n8n
2. Connect your Gmail account
3. Change the receiver email address
4. Activate the workflow
