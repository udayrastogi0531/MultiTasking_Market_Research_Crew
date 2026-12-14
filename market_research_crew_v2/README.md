# V2 · Five agents and five reports

[Overview](../README.md) · [Crew definition](crew.jsonc) · [Architecture](../docs/architecture.md) · [Troubleshooting](../docs/troubleshooting.md)

Choose V2 when you want to inspect what each step contributed to the final recommendation. The [project settings](pyproject.toml) point CrewAI at `crew.jsonc`. It declares the tasks, agent IDs, execution order and report paths.

## Run locally

Start in a fresh PowerShell terminal at the repository root. Install [uv](https://docs.astral.sh/uv/getting-started/installation/) first. The [lockfile](uv.lock) selects CrewAI 1.15.52.

```powershell
Set-Location .\market_research_crew_v2
uv sync --locked --python 3.11
```

Create a local `.env` beside `crew.jsonc`. Replace the placeholders privately. The configured model is `groq/openai/gpt-oss-120b` on Groq. The first three agents also have access to Serper search.

```dotenv
GROQ_API_KEY=your_local_groq_key
SERPER_API_KEY=your_local_serper_key
```

Confirm that your account can access the model. Use a public brief because the model and search services can receive parts of it. A run may use paid quota or overwrite previous reports.

```powershell
git check-ignore .env
uv run --locked --env-file .env crewai run
```

The checked-in `inputs` object is empty. At the interactive prompt for `product_idea`, try **A service that turns one YouTube video into editable social posts for small creators.** For a repeatable input, replace the empty `inputs` field in [crew.jsonc](crew.jsonc) with the following value, retaining the comma before `max_rpm`.

```jsonc
"inputs": {
  "product_idea": "A service that turns one YouTube video into editable social posts for small creators."
},
```

See [CrewAI’s JSON crew format](https://docs.crewai.com/en/concepts/crews) for how the CLI resolves agent files and input placeholders.

## Follow the files

```mermaid
flowchart TD
    Q["Product idea"] --> M["Market research"]
    M --> C["Competitor analysis"]
    C --> U["Customer research"]
    M --> F["Three research briefs"]
    C --> F
    U --> F
    F --> S["Product strategy"]
    F --> A["Business analyst"]
    S --> A
    A --> D["Decision and validation test"]
```

The diagram groups the first three results for readability. The customer task receives both preceding outputs. Each file below is an expected result of a successful run.

| Agent profile | Output under `reports/` | What to look for |
| --- | --- | --- |
| [Market research](agents/market_research_specialist.jsonc) | `market.md` | Demand, trends and constraints, with up to three relevant links |
| [Competitive intelligence](agents/competitive_intelligence_analy.jsonc) | `competitors.md` | Up to three alternatives, their pricing and gaps. Missing facts should be marked unknown. |
| [Customer insights](agents/customer_insights_researcher.jsonc) | `customers.md` | Two personas, pain points and assumptions about willingness to pay |
| [Product strategy](agents/product_strategy_advisor.jsonc) | `strategy.md` | Three prioritized MVP features, feasibility and a success measure |
| [Business analysis](agents/business_analyst_and_report_sy.jsonc) | `report.md` | Go, Conditional Go or No-Go, with evidence, risks and a practical test |

## Settings that affect the run

- The first three agents have `SerperDevTool`. Their prompts ask for at most one search each. The last two have empty tool lists and use previous results.
- The first four tasks ask for at most 150 words each. The final task asks for at most 500. These and the search limits are instructions to the model. The config contains no hard counter for either.
- `max_rpm: 1` slows requests. `memory: false` leaves cross-run memory disabled. Explicit task context still works within one run.
- `verbose: true` is set on the crew. Individual profiles set `verbose` and `allow_delegation` to false. The crew assigns the tasks.
- The short IDs `competitive_intelligence_analy` and `business_analyst_and_report_sy` match filenames. Keep references and filenames in sync.

## Inspect the result

```powershell
Get-ChildItem .\reports\*.md | Select-Object Name, Length, LastWriteTime
Get-Content .\reports\report.md -Encoding utf8
```

Pick a claim in the recommendation. Find the earlier brief that introduced it, then open the original source. A URL is useful only if the page supports that claim.
