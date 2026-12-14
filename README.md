# Multi-Agent Market Research with CrewAI

**Should you build this product?** Give the crew an idea. Five agents investigate the market, compare alternatives, identify potential buyers, propose a first version and write a business recommendation.

[Read the sample report](market_research_creww/reports/report.md) · [Run V2](#run-v2) · [Architecture](docs/architecture.md) · [Hinglish revision](docs/revision-hinglish.md) · [Troubleshooting](docs/troubleshooting.md)

## See one decision

The example asks whether creators would pay for a tool that turns a YouTube video into posts for several social platforms. The crew evaluates that opportunity. It does not publish to social accounts.

| What the saved memo says | What a reviewer should check |
| --- | --- |
| **Conditional Go** for a creator-focused pilot | Do creators return for the next upload? |
| Repurposing could save time | Compare time spent editing a draft with time spent writing from scratch. |
| A paid product may be viable | Check actual willingness to pay and the processing cost per video. |

The [saved memo](market_research_creww/reports/report.md) comes from the long-form Python folder. Its numbers and projections are generated estimates. [Walk through one claim](docs/sample-review.md) before relying on it.

## How the five agents work

```mermaid
flowchart TD
    I["Product idea"] --> M["1. Market research"]
    M --> C["2. Competitor analysis"]
    C --> U["3. Customer insights"]
    U --> S["4. Product strategy"]
    S --> B["5. Business analysis"]
    B --> Q{"V2 recommendation"}
    Q --> G["Go"]
    Q --> P["Conditional Go"]
    Q --> N["No-Go"]
```

All three versions run in sequence. Each task after the first receives **all earlier results**. The final analyst can inspect the customer findings directly, even if the strategy summary leaves something out.

| Agent | Main question | V2 output |
| --- | --- | --- |
| [Market Research Specialist](market_research_crew_v2/agents/market_research_specialist.jsonc) | Is there demand, and what limits growth? | `market.md` |
| [Competitive Intelligence Analyst](market_research_crew_v2/agents/competitive_intelligence_analy.jsonc) | Which alternatives exist and what gaps remain? | `competitors.md` |
| [Customer Insights Researcher](market_research_crew_v2/agents/customer_insights_researcher.jsonc) | Who would use it, and what might they pay for? | `customers.md` |
| [Product Strategy Advisor](market_research_crew_v2/agents/product_strategy_advisor.jsonc) | Which three features should the first version prioritize? | `strategy.md` |
| [Business Analyst and Report Synthesizer](market_research_crew_v2/agents/business_analyst_and_report_sy.jsonc) | What risks, evidence and validation test support the decision? | `report.md` |

## Choose a version

| Project | Best for | CrewAI in lockfile | Available tools | Saved results |
| --- | --- | --- | --- | --- |
| [Compact Python](market_research_crew/README.md) | Learning Python decorators, YAML and explicit task context | 1.15.52 | Serper search for all five agents | Final report |
| [Long-form Python](market_research_creww/README.md) | Reading a complete example and studying longer prompts | 1.3.0 | Serper, website and Selenium scraping for all five | Final report, with a sample included |
| [V2 JSONC](market_research_crew_v2/README.md) | Reviewing each step and tracing evidence | 1.15.52 | Serper for the first three agents | Four briefs and a final report |

The Python folders differ by one letter. **`market_research_creww`** with two final w’s contains the sample. Each project has its own dependencies and should run from its own directory.

## Run V2

Use Git, [uv](https://docs.astral.sh/uv/getting-started/installation/) and Python 3.10–3.13. The example uses PowerShell with Python 3.11. If you already cloned this repository, start in its root and skip the first two lines.

```powershell
git clone https://github.com/udayrastogi0531/MultiTasking_Market_Research_Crew.git
Set-Location .\MultiTasking_Market_Research_Crew
Set-Location .\market_research_crew_v2
uv sync --locked --python 3.11
```

Create a local `.env` beside [crew.jsonc](market_research_crew_v2/crew.jsonc). Replace these placeholders in your editor.

```dotenv
GROQ_API_KEY=your_local_groq_key
SERPER_API_KEY=your_local_serper_key
```

V2 selects `groq/openai/gpt-oss-120b`. Check that your account has access. The run calls external services and may use paid quota. Keep your keys private and use a non-confidential brief.

```powershell
git check-ignore .env
uv run --locked --env-file .env crewai run
```

When prompted for `product_idea`, try this brief.

> A service that turns a YouTube video into editable LinkedIn and Instagram drafts for independent creators in India.

Open `reports/report.md` for the decision. To see where it came from, read the other four files in the same folder. A repeat run can replace them. [V2 setup and expected files](market_research_crew_v2/README.md)

## How to check a recommendation

```mermaid
flowchart TD
    R["Pick a claim in report.md"] --> F["Find its earlier brief"]
    F --> L{"Is there a source?"}
    L -->|Yes| V["Check date, scope and wording"]
    V --> S{"Does it support the claim?"}
    L -->|No| A["Label the assumption"]
    S -->|No| A
    S -->|Yes| K["Keep the supported claim"]
    A --> T["Propose a test"]
```

V2 asks the first three agents to search at most once each. The final two work from earlier results. The search and word limits are prompt instructions. Check the logs and actual files if those limits matter. With `max_rpm=1`, pauses between requests are expected.

## Find your way around

- **Change the idea** in [Python inputs](market_research_crew/src/market_research_crew/main.py) or the [V2 crew definition](market_research_crew_v2/crew.jsonc).
- **Follow the code** in the [architecture walkthrough](docs/architecture.md), including the task dependency table and two diagrams.
- **Prepare for an interview** with [Hinglish revision notes and seven questions](docs/revision-hinglish.md).
- **Debug a run** with [PowerShell checks](docs/troubleshooting.md) for environments, credentials, input and output.
- **Review the business case** with a [small validation experiment](docs/sample-review.md).

Maintained by [Uday Prakash Rastogi](https://github.com/udayrastogi0531)
