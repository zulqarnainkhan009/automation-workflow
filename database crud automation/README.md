# Database CRUD Automation

An n8n workflow that saves a user to a PostgreSQL database without creating duplicates.

## How it works

1. **Edit Fields** holds the incoming `name` and `email`.
2. **Select rows** searches the `users` table for that email.
3. **IF** checks whether an `id` was found.
4. If found (true), **Update rows** updates the existing user's name.
5. If not found (false), **Insert rows** creates a new user.

## Tools used

- n8n
- PostgreSQL (Neon)

## Database table

| Column | Type | Notes |
| --- | --- | --- |
| id | integer | Primary key, generated automatically |
| name | text | User's name |
| email | text | Used to check if the user already exists |

## Setup

1. Import `workflow.json` into n8n.
2. Add your PostgreSQL credentials to the three Postgres nodes.
3. Make sure a `users` table exists with `id`, `name`, and `email` columns.
4. Run the workflow.

## Key concepts learned

- Checking if a record exists before inserting
- Using an IF node to branch between insert and update
- Always Output Data, so an empty search result still continues the workflow
- Reading values from an earlier node with `$('Edit Fields').item.json`
