# CRM and billing automation in Zoho

A client was moving from a legacy CRM to Zoho CRM. Billing and client management had been handled by hand across several tools, which led to missed billings, double charges and engagements nobody was tracking.

## Goal

Engagement letters should go out automatically, their signing should be tracked, and billing should start only for engagements that are active and signed.

## What I built

- CRM fields that mirror the client's SOP checkpoints, such as engagement letter sent, signed, and billable. Billing triggers are tied to these checkpoints, so an invoice only goes out once an engagement has actually reached that step.
- Automated handoffs between CRM modules, linked to the billing systems (Zoho Books and Bill.com)
- Validation rules that block duplicate or missed billings
- Offboarding workflow templates so clients leave through the same process every time

## Result

Billing starts from the engagement status in the CRM instead of someone remembering to invoice, and the validation rules catch duplicate or missed billings before they go out. The engagement, billing and finance teams can all see where each client stands. The CRM structure was built so the same approach could be reused when automating other departments.

## Tools

Zoho CRM, Zoho Books, workflow rules, webhooks, custom functions, API integrations
