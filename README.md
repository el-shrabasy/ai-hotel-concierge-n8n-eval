# AI Hotel Concierge in n8n (Capstone Project)

A production-ready, 6-workflow **AI Hotel Concierge** automation built in **n8n**, featuring RAG knowledge retrieval, real-time weather lookup, validated & idempotent service request sub-workflows, human escalation, automated daily manager reporting, and centralized error handling.

## Repository Contents

- **`workflows/`** — Exported n8n workflow JSONs:
  - `1_concierge_agent.json` — Main AI Concierge Agent (Chat Trigger + Gemini 3.5 Flash Lite + 10-message Memory + 5 Tools + ChatLogs)
  - `2_knowledge_ingestion.json` — Nightly `02:00` Google Drive & Webhook RAG Ingestion (`800` char chunks, `100` overlap, Gemini Embeddings)
  - `3a_create_service_request.json` — Sub-workflow for room/type validation, open-ticket idempotency, Google Sheets logging & staff notification
  - `3b_escalate_to_human.json` — Sub-workflow for refund/complaint escalation to Google Sheets & staff notification
  - `4_daily_manager_report.json` — Daily `08:00` KPI aggregation, AI summary & Gmail delivery
  - `5_error_workflow.json` — Centralized `Error Trigger` handler linked to all workflows
- **`knowledge_docs/`** — Hotel knowledge base documents used for RAG:
  - `01_Hotel_FAQ_and_Policies.md`
  - `02_Restaurant_Menus_and_Hours.md`
  - `03_Spa_Price_List.md`
  - `04_Excursions_and_Partners.md`
- **`CAPSTONE_REPORT.md`** — Full architecture summary, live evaluation test table (7/7 PASS), and guardrails matrix.
