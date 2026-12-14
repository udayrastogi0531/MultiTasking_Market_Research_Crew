# Architecture · Follow one product idea

[Overview](../README.md) · [Compact Python](../market_research_crew/README.md) · [Long-form Python](../market_research_creww/README.md) · [V2](../market_research_crew_v2/README.md)

Both Python projects supply a YouTube content repurposing idea. V2 accepts a brief at runtime. In every version, `product_idea` is the shared input. The crew uses it to fill `{product_idea}` in the task prompts.

## Two ways to describe the same workflow

```mermaid
flowchart TD
    subgraph P["Python and YAML"]
        I["main.py inputs"] --> K["kickoff"]
        Y["agents.yaml and tasks.yaml"] --> C["crew.py"]
        C --> K
    end
    subgraph J["V2 JSONC"]
        A["Five agent profiles"] --> D["crew.jsonc"]
        V["Product idea"] --> L["CrewAI CLI"]
        D --> L
    end
    K --> S["Sequential tasks"]
    L --> S
    S --> B["Business recommendation"]
```

Each path represents a separate run. The two paths do not execute together.

| Question | Python crew | V2 |
| --- | --- | --- |
| Where is the input? | [main.py](../market_research_crew/src/market_research_crew/main.py) | Prompt or `inputs` in [crew.jsonc](../market_research_crew_v2/crew.jsonc) |
| Who does the work? | [agents.yaml](../market_research_crew/src/market_research_crew/config/agents.yaml) | [Five agent files](../market_research_crew_v2/agents/) |
| What is the deliverable? | [tasks.yaml](../market_research_crew/src/market_research_crew/config/tasks.yaml) | Each task’s `description` and `expected_output` |
| What sets the dependencies? | Decorated methods in [crew.py](../market_research_crew/src/market_research_crew/crew.py) | The task names in each `context` list |
| What writes a file? | `output_file` on the final task | `output_file` on each task |

## Order and context answer different questions

**Order** tells you when a task runs. **Context** tells you which earlier results it receives. In this repository each task after the first explicitly names every earlier task.

| Step | Python task | Earlier results passed in | V2 destination |
| --- | --- | --- | --- |
| 1 | `market_research_task` | None | `reports/market.md` |
| 2 | `competitive_intelligence_task` | Market | `reports/competitors.md` |
| 3 | `customer_insights_task` | Market, competitors | `reports/customers.md` |
| 4 | `product_strategy_task` | Market, competitors, customers | `reports/strategy.md` |
| 5 | `business_analyst_task` | Market, competitors, customers, strategy | `reports/report.md` |

The strategist can inspect the competitor comparison directly. It does not have to rely on the customer researcher remembering every detail. The trade-off is a larger input for later model calls.

## Trace the final handoff

```mermaid
sequenceDiagram
    participant C as Crew
    participant R as Research tasks
    participant S as Product strategist
    participant B as Business analyst
    C->>R: Run market, competitor and customer tasks in order
    R-->>C: Three separate findings
    C->>S: Provide all three findings
    S-->>C: MVP, feasibility and roadmap
    C->>B: Provide the three findings plus strategy
    B-->>C: Recommendation and risks
    Note over C,B: Final task writes reports/report.md
```

The `context` entries refer to task outputs during the run. The Markdown files are saved copies. Editing a saved file does not automatically re-run a task or update the next agent’s context.

## Where tool access changes

| Version | Research, competitors, customers | Strategy and business |
| --- | --- | --- |
| [Compact](../market_research_crew/src/market_research_crew/crew.py) | Serper, three results requested per query | Same toolkit |
| [Long-form](../market_research_creww/src/market_research_crew/crew.py) | Serper, website scraping and Selenium scraping | Same toolkit |
| [V2](../market_research_crew_v2/agents/) | Serper, prompts request at most one search per research task | No tools assigned |

For Python, follow the value passed to `tools=toolkit`. For V2, read the active `tools` array in each profile and ignore commented examples. Access to a tool alone cannot establish which sources a run actually consulted.

## A change you can reason about

Imagine changing the product from auto-posting to preparing drafts for approval. Market size may stay similar, but competitors, purchase criteria and the minimum feature set can all change. Update the input and run the full sequence again. Then compare the V2 customer and strategy files before reading the new recommendation.
