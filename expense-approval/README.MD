# Expense Approval Workflow

## What it does
When someone fills the expense form, this workflow sends the request
to the Manager or the Director for approval, then saves the result
in Google Sheets.

## How it works
1. User fills the form: Requester, Amount, Purpose
2. If Amount is more than 5000, email goes to the Director
3. If Amount is 5000 or less, email goes to the Manager
4. Manager or Director clicks Approve or Reject in the email
5. Result is saved in Google Sheets with Status and Approved by

## Tools used
- n8n
- Gmail
- Google Sheets

## Setup
1. Import `expense-approval-workflow.json` into n8n
2. Paste your Manager and Director email
3. Connect your Gmail and Google Sheets account
4. Select your Google Sheet
