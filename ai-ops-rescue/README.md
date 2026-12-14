# OpsPatch — LeadLeak Check

A static, browser-only CSV triage tool and service landing page.

## Run locally
Open `index.html` in a modern browser. No build, dependencies, server, account, cookies, analytics, or API calls are required.

## CSV fields
Required: a header row and at least one data row.
Recommended headers: `created_at`, `first_response_at`, `status`, `quote_sent_at`, `last_follow_up_at`, `value`.
Optional name fields: `lead_name`, `company`, `name`.

## Rules
- First response over 60 minutes: created_at to first_response_at.
- Quiet open lead: status is not won/lost/closed/cancelled/completed and latest available activity date is over 3 days old.
- Quote without later follow-up: quote_sent_at exists and last_follow_up_at is missing or earlier than quote_sent_at.
- Open pipeline value: sum of supplied numeric value fields for records not marked closed/won/lost.

These are review flags, not proof of lost revenue. Data stays in the browser; there is no upload endpoint.
