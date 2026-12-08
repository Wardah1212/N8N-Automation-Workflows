# N8N Automation Workflows

Collection of production-ready n8n automation workflows, AI agent pipelines, and webhook integrations.

---

## Featured Workflow: Daily Morning Intelligence Digest (`Global_Morning_Intelligence_News_v1`)

An automated daily intelligence briefing pipeline built in **n8n** that fetches fresh tech, AI, startup, and security news, categorizes and summarizes stories using **Google Gemini**, and delivers a formatted HTML digest email via **Gmail**.

### How It Works
1. **Scheduled / Manual Trigger:** Runs automatically on a daily morning schedule or manually on demand.
2. **News Ingestion & Deduplication:** Fetches latest articles across multiple tech and AI feeds, removes duplicate stories, and filters out incomplete entries.
3. **AI Categorization & Summarization:** Uses **Google Gemini** with structured prompting to organize news into four sections with concise 2-line summaries:
   - **Artificial Intelligence**
   - **Global Tech & Markets**
   - **Startups & Business**
   - **Security & Policy**
4. **HTML Digest Delivery:** Formats the structured briefing with dynamic date headers and sends the final digest email via **Gmail**.

### Error Handling & Reliability
- Input validation and filtering to skip malformed or empty feed items before LLM processing.
- Deduplication checks to prevent repeated stories across overlapping feeds.
- Retry-on-fail configuration and error monitoring to catch API or delivery failures early.

### Quick Setup
1. Download `Global_Morning_Intelligence_News_v1.json` from this repository.
2. Open your **n8n** instance and click **Import from File**.
3. Connect your **Google Gemini API** and **Gmail** credentials.
4. Run a test execution or activate the schedule trigger.
