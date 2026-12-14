# MultiTasking Market Research Crew

A collection of CrewAI projects for exploring how agents divide up market research tasks.

## How to read a project

Open a project folder and start with its README. For a configuration-based crew, use the following files to trace a request from its input to its expected result.

| File or folder | What to look for |
| --- | --- |
| `crew.jsonc` | How the crew is configured, which tasks it defines and what inputs they expect |
| `agents/` | Each agent's role, goal and available tools |
| `knowledge/` | Local reference material, if configured for the crew |
| `tools/` and `skills/` | Additional capabilities the project may use |
| `pyproject.toml` and `uv.lock` | Python requirements and dependency versions |

## Example research brief

Which customers would benefit most from a study planner for engineering students in India? Compare alternatives, identify gaps and list the evidence needed to test each conclusion.

## Working locally

Clone the repository, then follow the setup instructions inside the project you want to run. Keep credentials in a local `.env` file. Review source material and generated reports before publishing them.

Maintained by [Uday Prakash Rastogi](https://github.com/udayrastogi0531)
