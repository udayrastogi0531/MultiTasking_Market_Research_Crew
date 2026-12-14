# Setup and troubleshooting

[Overview](../README.md) · [Compact setup](../market_research_crew/README.md) · [Long-form setup](../market_research_creww/README.md) · [V2 setup](../market_research_crew_v2/README.md)

## Start in the correct working copy

If you copied the projects into a separate clone, open the clone in VS Code. In the terminal, run these checks.

```powershell
git rev-parse --show-toplevel
git remote get-url origin
git status --short --branch
```

The remote should point to `udayrastogi0531/MultiTasking_Market_Research_Crew`. If a different project’s environment is active, open a fresh terminal or deactivate it. Enter one project folder before running uv.

## Local checks before a live run

```powershell
Get-Location
Test-Path .\pyproject.toml
Test-Path .\uv.lock
uv --version
uv sync --locked --python 3.11
git check-ignore .env
```

Both path checks should print `True`. Dependency installation may use the network. The local `.env` path should be ignored by Git. Keep credentials out of screenshots and public reports.

**For either Python variant**, check syntax without calling a model.

```powershell
uv run --locked python -m compileall -q src
```

**For V2**, check which task refers to each agent file. This PowerShell check works because the current top-level `crew.jsonc` contains plain JSON. The files under `agents/` include comments.

```powershell
$crew = Get-Content .\crew.jsonc -Raw -Encoding utf8 | ConvertFrom-Json
$crew.tasks | ForEach-Object {
    [pscustomobject]@{
        Agent = $_.agent
        ProfileFound = (Test-Path ("agents/" + $_.agent + ".jsonc"))
        Output = $_.output_file
    }
}
```

Expect five rows with `ProfileFound` set to `True`. This verifies filenames only.

## Find the first failing step

| Symptom | Check |
| --- | --- |
| `uv` is unavailable | [Install uv](https://docs.astral.sh/uv/getting-started/installation/) and reopen the shell. |
| Project file missing | Use the folder containing the intended `pyproject.toml`. The repository root holds three projects. |
| Virtual environment mismatch | Check the path in the warning. Both Python packages use the same import name. Start a fresh terminal and run the chosen folder’s sync command. |
| `run_crew` missing | V2 uses `uv run --locked --env-file .env crewai run`. The two Python folders define `run_crew`. |
| `train`, `test` or `replay` fails | The Python project files advertise extra scripts, but the checked-in `main.py` files define only `run()`. |
| Input missing | Use the exact key `product_idea`. Enter it interactively in V2 or set it in `inputs`. |
| Authentication failure | Check the provider and key names in the local folder. V2 uses `GROQ_API_KEY`. Serper uses `SERPER_API_KEY`. The Python variants leave the model choice to the environment. |
| Groq model unavailable | Check the model your account can access and the active `llm` field in each of the five V2 profiles. |
| Slow requests or rate limits | Compact and V2 both set `max_rpm=1`. Wait for the configured delay. For a quota error, check the provider’s request and token limits. |
| Context or token limit exceeded | Look at the length of the earlier outputs and tool results. Shorten the briefs or choose a compatible model. Lower request frequency alone cannot shrink a large prompt. |
| Browser driver problem | The Python modules instantiate Selenium tools. Check the installed browser and driver if the traceback mentions Selenium. |
| Only one report | Both Python crews save only the final task. For V2, inspect the last completed task and the project’s own `reports` folder. |
| Git shows LF to CRLF warnings | These describe line-ending conversion on Windows. Check `git status` and the push result separately. |

## Confirm that a report is new

```powershell
Get-ChildItem .\reports\*.md | Select-Object Name, Length, LastWriteTime
git status --short
```

The long-form folder already includes a report. Check its timestamp, the product idea and the exit status of the generation command before treating the file as a new result. Review the contents for private inputs or unsupported claims before sharing.
