# AI lead qualification agent

A client with a high volume of inbound leads needed them qualified on debt information and other criteria before they reached sales.

## Goal

Evaluate each lead, classify it against the client's debt thresholds, and decide the next step without a person screening it first.

## What I built

- An agent on the OpenAI API that asks each lead the screening questions
- Fixed classification rules applied to the answers, such as debts over $300k or the presence of liens
- Automatic routing and CRM tagging based on the result
- A Zapier connection to the client's CRM to move the data across

The agent handles the conversation, and the business rules decide how a lead is classified.

## Result

Leads are screened and routed without someone reading each one first. They get a response faster, every lead is judged against the same rules, and sales spends its time on the leads worth pursuing.

## Tools

OpenAI API, Zapier, Google Sheets and CRM integration, Python
