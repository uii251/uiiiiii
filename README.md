# Open-source starter collection

A curated collection of practical open-source projects and references for experimentation.

## Imported project

### AI Travel Agent
A Streamlit application that researches a destination and drafts a multi-day travel itinerary. It includes a cloud-model version and a local Ollama version, plus export to iCalendar (.ics).

- Upstream source: https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/starter_ai_agents/ai_travel_agent
- Upstream license: Apache-2.0
- Imported files: `projects/ai-travel-agent/`
- The upstream license text is included as `LICENSE-APACHE-2.0.txt`.

The imported source files are preserved from the upstream project. This collection adds this index and project-specific setup notes.

## Run the AI Travel Agent

```bash
cd projects/ai-travel-agent
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
streamlit run travel_agent.py
```

The cloud version asks for OpenAI and SerpAPI keys in the app UI. The local version uses Ollama and still requires a SerpAPI key for web search.

## Other projects worth exploring (not copied here)

- FastMCP — https://github.com/PrefectHQ/fastmcp — Python framework for MCP servers and clients.
- OpenAI Agents SDK — https://github.com/openai/openai-agents-python — agent workflows, tools, handoffs, and guardrails.
- Langflow — https://github.com/langflow-ai/langflow — visual builder for AI workflows and agents (MIT).
- Streamlit — https://github.com/streamlit/streamlit — Python framework for data apps and dashboards.
- Awesome LLM Apps — https://github.com/Shubhamsaboo/awesome-llm-apps — broad catalogue of agents, skills, and RAG apps (Apache-2.0).

Review each project's current documentation, dependencies, API costs, and license before deployment or redistribution. Never commit API keys, passwords, or other secrets.
