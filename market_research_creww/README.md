# Long-form Python crew

[Open the saved memo](reports/report.md) · [Review the example](../docs/sample-review.md) · [Compare versions](../README.md#choose-a-version)

Use this folder to inspect a complete example without configuring API keys. The saved memo evaluates a tool for turning YouTube videos into social posts. It describes a conditional go decision and proposes tests for customer conversion and costs. Its projections are generated estimates requiring independent validation.

## What is different here?

The outer folder ends in **`creww`**. The package inside is [src/market_research_crew](src/market_research_crew/), with one final `w`. Both Python variants share this import name, so give them separate environments.

The [crew definition](src/market_research_crew/crew.py) offers all five agents web search, page scraping and browser-based scraping. These are available tools. The saved article alone cannot establish which calls succeeded.

| Task | Requested length in [tasks.yaml](src/market_research_crew/config/tasks.yaml) |
| --- | --- |
| Market research | 1,500–2,000 words |
| Competitive analysis | 2,000–2,500 words |
| Customer insights | 2,000–2,500 words |
| Product strategy | 2,500–3,000 words |
| Business report | 3,000–4,000 words |

The last task receives all four earlier outputs. Longer responses can put pressure on the model’s context window. Only the final task has a file destination.

## Run a new analysis

Start at the repository root in a fresh PowerShell session. [pyproject.toml](pyproject.toml) pins CrewAI 1.3.0 and supports Python 3.10–3.13. Browser scraping may require a compatible browser and driver.

```powershell
Set-Location .\market_research_creww
uv sync --locked --python 3.11
```

In a local `.env` next to `pyproject.toml`, set credentials for your model and Serper. With the default OpenAI setup, the file should contain these keys.

```dotenv
OPENAI_API_KEY=your_local_openai_key
SERPER_API_KEY=your_local_serper_key
```

Choose a public product idea in [main.py](src/market_research_crew/main.py). Leave the `product_idea` key intact. Review [the roles](src/market_research_crew/config/agents.yaml) before sending the brief to external services. A live run may incur charges.

**Preserve the sample.** The output path is already tracked in Git. The following commands copy it to your temporary directory first.

```powershell
$backup = Join-Path $env:TEMP ("market-report-" + (Get-Date -Format yyyyMMdd-HHmmss) + ".md")
Copy-Item .\reports\report.md $backup -ErrorAction Stop
uv run --locked --env-file .env run_crew
git --no-pager diff --stat -- reports/report.md
```

Check the timestamp and read the result before committing a replacement. A pre-existing file can survive a failed run.
