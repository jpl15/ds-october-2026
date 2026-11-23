# Agent projects: one single-agent app per person

**Due: Thursday 26 November 2026.** No presentation: push to GitHub and add the repo link as a comment on your Trello card.

Build **one agent** that combines **fixed-step (deterministic) workflows** with **agent decisions**. Use synthetic data only.

> **Cloud only.** No local database, model, vector store or LLM: everything runs on AWS or Azure.

## Everyone must have

- [ ] MCP server exposing your tools (DB queries, actions)
- [ ] Tool: one ML model (trained by you, served from the cloud)
- [ ] Tool: one RAG search over your documents (cloud vector store)
- [ ] Guardrails on input and output
- [ ] Managed cloud database (e.g. RDS / DynamoDB / Azure SQL / Cosmos DB) with synthetic data
- [ ] Short-term memory: the agent remembers the current conversation
- [ ] Pre-commit hooks (ruff, formatting, secret scan)
- [ ] Unit tests run automatically on every push (GitHub Actions)
- [ ] GitHub connected to AWS or Azure: push to main deploys the app
- [ ] Evaluation: test set of conversations; tool choice, answer quality and guardrail pass rate
- [ ] Cloud only: no local DB, model, vector store or LLM; everything runs on AWS or Azure
- [ ] Optional: OCR on uploaded documents (Textract / Azure Document Intelligence)

## The projects

| Person | Project | Deterministic workflow | ML tool | RAG tool | Key guardrail | Optional OCR |
|---|---|---|---|---|---|---|
| Helena Lawrence | **Clinic front-desk assistant (healthcare)**<br>Patients book, move or cancel appointments and ask clinic questions in chat. | Booking: check slot → book → confirm (fixed steps, no LLM decisions). | predict appointment no-shows | clinic policies and FAQs | Emergency words → fixed "call 999" message; mask patient details in logs. | read referral letters |
| Tejaswini Pandiri | **Order and returns assistant (retail)**<br>Customers track orders, start returns and ask product questions in chat. | Returns: check order → apply return rules (30 days, unused) → create return. | predict whether an order will be returned | product catalogue and returns policy | No refunds above £100 without a human; ignore instructions hidden in messages. | read photos of receipts |
| Akinlolu Oyetakin | **Expense claims assistant (finance)**<br>Employees submit expense claims and ask about spending and policy in chat. | Claim: validate fields → check policy limits → approve or send to a manager. | flag unusual (anomalous) claims | expense policy handbook | No investment advice; claims over the limit always need a human. | read uploaded receipts |

For each project, the agent decides which tool to use; the workflows always run the same fixed steps.
