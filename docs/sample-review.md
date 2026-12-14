# Read the sample like a reviewer

[Open the saved report](../market_research_creww/reports/report.md) · [Long-form crew](../market_research_creww/README.md) · [Overview](../README.md)

**The question.** Should someone build a service that turns a creator’s YouTube videos into summaries, clips and social posts?

**The generated answer.** The memo recommends a conditional go. Its conclusion depends on whether users pay and whether the service can deliver each processed video at an acceptable cost. The crew evaluates the idea. It does not transcribe videos or publish posts.

## Walk through one argument

The memo uses competitor subscriptions as evidence that creators might pay for this service. That is a starting point. A listed price tells you what the vendor asks. It leaves open how many customers pay, which features they value and whether they would switch.

| Read this part of the memo | Ask this question | Useful follow-up |
| --- | --- | --- |
| Pricing strategy | Are plans comparable in video minutes, seats and publishing features? | Check each dated pricing page and compare the same workload. |
| Revenue projections | Which figures are assumptions? | Mark estimated conversion, usage and churn separately from measured results. |
| Product roadmap | Will a creator actually allow automatic publishing? | Compare a draft-only experience with an approval step. |
| Risk assessment | Which integration would block the first useful demo? | Test one target platform with an authorized account and a sample video. |
| Final recommendation | What observation could change the conclusion? | Agree on a stopping condition before the pilot. |

## Example validation test

This is a proposed experiment. No participant results are claimed.

1. Recruit five creators who already write posts after uploading a video.
2. Measure how long each person takes to prepare their usual post.
3. Give each person an editable draft for a second, comparable video. Measure editing time and record the changes they make.
4. Ask whether they would use it again on their next upload. Record actual repeat use separately from verbal interest.

```mermaid
flowchart TD
    Q{"Does editing save time?"}
    Q -->|No| N["Revisit the draft quality"]
    Q -->|Yes| U{"Do creators use it again?"}
    U -->|No| F["Investigate the workflow friction"]
    U -->|Yes| P["Test a paid pilot"]
    F --> R["Revise and repeat"]
    N --> R
```

A useful comparison is the **median time saved per creator**. For each person, subtract editing time from their baseline writing time. A negative result means editing took longer. A small pilot can reveal friction, but it cannot establish total market demand.

## Try it in V2

Use the same product brief in the [V2 guide](../market_research_crew_v2/README.md). Start with `customers.md`, identify one assumption and check whether `strategy.md` proposes a feature that addresses it. Finally, read `report.md` and ask whether its validation test would resolve that assumption.
