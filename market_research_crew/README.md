# Compact Python crew

[All three versions](../README.md) · [Task dependencies](../docs/architecture.md) · [Troubleshooting](../docs/troubleshooting.md)

This is the easiest version to read if you are learning how CrewAI connects Python methods to YAML. It asks five agents for short answers about one product idea. The final analyst writes `reports/report.md`.

## Run from PowerShell

Start in the repository root in a fresh terminal. Use [uv](https://docs.astral.sh/uv/getting-started/installation/) with Python 3.10–3.13.

```powershell
Set-Location .\market_research_crew
uv sync --locked --python 3.11
```

Create a local `.env` beside [pyproject.toml](pyproject.toml). For the default OpenAI setup, replace these placeholders in your editor.

```dotenv
OPENAI_API_KEY=your_local_openai_key
SERPER_API_KEY=your_local_serper_key
```

The Python agents leave model selection to CrewAI and your environment. If you use another provider, configure the model as well as its credentials. V2’s Groq settings only apply to V2. See [CrewAI model configuration](https://docs.crewai.com/en/concepts/llms).

Open [main.py](src/market_research_crew/main.py) and edit the value of `product_idea` inside `run()` if you want a different brief. Keep the key because the task prompts use `{product_idea}`. Try this example.

```python
inputs = {"product_idea": "A revision planner for engineering students preparing for campus placements in India"}
```

Use a non-confidential brief. The model and search requests can send parts of it to external services and may incur charges. Make a copy of any earlier report you want to keep.

```powershell
git check-ignore .env
uv run --locked --env-file .env run_crew
Get-Content .\reports\report.md -Encoding utf8 -TotalCount 15
```

## Read the implementation

| File | What to find |
| --- | --- |
| [main.py](src/market_research_crew/main.py) | The default YouTube product idea and the call to `kickoff(inputs=inputs)` |
| [agents.yaml](src/market_research_crew/config/agents.yaml) | Five roles with goals and backstories |
| [tasks.yaml](src/market_research_crew/config/tasks.yaml) | Instructions, a 150-word target for each task and the assigned agent |
| [crew.py](src/market_research_crew/crew.py) | Tool access, task dependencies, file output and `Process.sequential` |
| [uv.lock](uv.lock) | The locked CrewAI version, 1.15.52 |

## Three details worth checking

- **Search results.** The shared toolkit contains `SerperDevTool(n_results=3)`. The setting requests three results per query. An agent can still make more than one query.
- **Tool access.** The module creates two scraper objects too. Only `web_search_tool` appears in `toolkit`, which all five agents receive. A scraper can therefore cause an import or initialization problem even though the agents cannot call it.
- **Timing.** The crew sets `max_rpm=1` and `verbose=True`. Expect pauses. A task can require multiple model requests, so five tasks do not imply a five-minute run.

## Try a small experiment

The competitive prompt asks for several competitor profiles and a comparison table in just 150 words. Keep the idea fixed, narrow that prompt to two alternatives and rerun. Compare how many prices or features you can verify from linked sources. That tells you more than word count alone.
