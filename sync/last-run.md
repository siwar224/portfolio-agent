## Knowledge sync — 2026-12-15

Proposed by the GitHub sync (model `gemini-2.5-flash`). **Review every line before merging**: the agent will repeat these facts to recruiters.

### ✏️ Updated: GIRA - Pasta & Mare
Repo: https://github.com/siwar224/GIRA · Added Docker packaging support and the 'La sala' team service view along with updated stack technologies.
- ➕ Implemented 'La sala', a service view for team management to track the room, table statuses, and pre-ordered dishes during service.
- ➕ Integrated Docker support with a packaging workflow publishing container images to GitHub Packages.
- Stack ➕ PostgreSQL, Neon, Docker, Resend, Vitest, Playwright
- ✅ Resolved TODO: _Added automatically from GitHub: review the wording and add results if any._

### ✏️ Updated: PeopleKnowledge AI - RAG over HR Policies
Repo: https://github.com/siwar224/peopleknowledge-ai · Completed the RAG pipeline with Qdrant, answer generation, and evaluation dashboards.
- ➕ Integrated Qdrant and local embeddings (bge-m3) with profile-aware retrieval and version filtering for HR documents.
- ➕ Built an answer generation pipeline supporting Gemini and local Qwen with strict JSON output and citation validation.
- ➕ Added an evaluation framework with 32 gold questions, automated metrics, and an evaluation dashboard at /dashboard.
- Stack ➕ Qdrant, Gemini, Qwen, HTML
- Status: In progress → **Work in progress**
- ✅ Resolved TODO: _Early-stage repo: complete the description once the RAG pipeline (embeddings, vector store, LLM) is implemented._

### ➕ New project: GIRA WhatsApp Agent - Automated reservation and customer support assistant for restaurants
Repo: https://github.com/siwar224/gira-whatsapp-agent · 100% of recent commits by Siwar

> A Python service powered by Claude Sonnet that handles customer interactions and booking management for the GIRA - Pasta & Mare restaurant via WhatsApp.

- Integrated Claude Sonnet through the CodeWords proxy to handle multilingual customer queries and booking flows.
- Implemented a team-first response delay mechanism to let restaurant staff answer before the agent steps in.
- Connected the agent to the GIRA website API to securely manage table bookings, lookups, and cancellations.
- Added a handover feature that silences the agent and notifies staff when a customer asks for a person or makes a complaint.

**Stack:** Python, Claude Sonnet, CodeWords

<details><summary>Skipped (2)</summary>

- `portfolio-agent`: changed, but nothing worth adding
- `portfolio`: changed, but nothing worth adding
</details>
