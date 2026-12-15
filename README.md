# Serafyma Chevska · n8n automation portfolio

I build workflows that connect sales and support tools. These learning projects show where AI can help a team make a decision and where a person should review the result.

## Selected projects

### [Proposal approval](07-proposal-approval.json)
A sales rep needs a tailored proposal without copying deal details between tools. The workflow retrieves a Zoho CRM lead, searches Qdrant for relevant examples and prepares a Google Docs draft. Telegram gives the reviewer a chance to reject it before the email step.

```mermaid
flowchart TD
A[Zoho CRM lead] --> B[Find similar cases in Qdrant] --> C[Draft proposal] --> D{Telegram approval?}
D -->|Yes| E[Email proposal] --> F[Update CRM]
D -->|No| G[Stop delivery]
```

**Suggested test** — Reject a sample proposal. Verify that Gmail sends nothing and the deal is never marked as sent.

### [Support email triage](21-support-email-triage.json)
A tutor needs to spot urgent requests in a busy inbox. The workflow filters Gmail messages, classifies them with structured AI output and routes them to draft, label or escalation steps. Telegram alerts flag messages for human review.

```mermaid
flowchart TD
A[Gmail] --> B[Filter messages] --> C[Classify request]
C --> D[Draft reply]
C --> E[Label low priority]
C --> F[Alert tutor]
```

**Suggested test** — Use a fictional refund request. Check that the tutor receives an alert before a reply goes out.

### [Lead scoring](01-lead-scoring.json)
A new Google Sheets row triggers an assessment of the prospect's business problem, purchasing authority, budget and urgency. A structured parser separates scores from reasons so a sales rep can review the recommendation.

```mermaid
flowchart TD
A[New lead in Sheets] --> B[Assess fit] --> C[Parse scores and reasons] --> D[Update row]
```

**Suggested test** — Compare two synthetic leads with identical needs and different budgets. Check the budget explanation and verify the correct row is updated.

## How to inspect these three examples

These JSON files are inactive architecture examples. They preserve node types, positions and connections. Private settings, prompts, code, credentials, notes and sample records are omitted. Open a copy in an isolated n8n workspace to inspect the diagram. Rebuild node parameters, reconnect subworkflows and use test accounts before running. The test cases above are suggested checks. No live execution or business results are claimed.

