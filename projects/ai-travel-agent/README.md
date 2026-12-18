# AI Travel Agent

Imported from https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/starter_ai_agents/ai_travel_agent.

This Streamlit app generates personalized travel itineraries using either an OpenAI-hosted model or a local Ollama model. It can export the itinerary as an iCalendar (.ics) file.

## Install

```bash
pip install -r requirements.txt
```

## Run the cloud version

```bash
streamlit run travel_agent.py
```

Enter your OpenAI API key and SerpAPI key in the app. Do not commit keys to the repository.

## Run the local version

Install and start Ollama, ensure the `llama3.2` model is available, then run:

```bash
ollama pull llama3.2
streamlit run local_travel_agent.py
```

The local version still uses SerpAPI for web search.

## License and attribution

This project is distributed under Apache License 2.0 by its upstream authors. See the repository-root `LICENSE-APACHE-2.0.txt` for the license text. Imported source files are from the upstream project.
