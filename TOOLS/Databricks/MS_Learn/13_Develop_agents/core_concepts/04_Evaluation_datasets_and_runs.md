---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/core_concepts/04_Evaluation_datasets_and_runs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/concepts/core-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Core concepts for agent observability - Evaluation datasets and runs

[← Scorers](<03_Scorers.md>) · [overview ↑](<_index.md>) · section 4/4 of [Core concepts for agent observability](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - The conceptual model behind agent observability and quality, including its components and how they connect in the quality loop. These components include traces, spans, sessions, scorers, evaluation datasets and runs, human feedback, and production monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/concepts/core-concepts](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/concepts/core-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Evaluation datasets

An **evaluation dataset** is a versioned, curated collection of test cases. Each record has:

- `inputs`: what to send to the agent
- `expectations` *(optional)*: the correct output, used by scorers that need ground truth

You build datasets by selecting representative traces from production or development, writing cases from scratch, or importing from external sources. Datasets are versioned so you can track how your test suite grows over time.

**Related:** [Build an evaluation dataset](<../build_eval_dataset/_index.md>)

### Evaluation runs

An **evaluation run** is the result of calling [`mlflow.genai.evaluate()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.evaluate). Give it a dataset and a list of scorers; it:

1. Runs your agent on every input in the dataset, capturing traces.
2. Applies each scorer to every trace, producing feedback assessments.
3. Stores aggregated pass rates and metrics alongside the individual traces.

Use evaluation runs to answer: *did this change improve quality?* and *did it regress anything else?* Compare runs side by side to track progress across iterations. Evaluation runs are a special type of MLflow Run and are [queryable programmatically](<../evaluate_app/_index.md>).

**Related:** [Run an evaluation](<../evaluate_app/_index.md>) · [How evaluation works](<../eval_harness/_index.md>)

---

## Production monitoring

**Production monitoring** schedules scorers to run automatically on live agent traffic. Attach a scorer to your deployed agent and the monitoring service scores incoming traces on a rolling basis, writing feedback assessments back to the same trace.

The feedback format is identical to offline evaluation, so quality trends are directly comparable between dev and prod. Production monitoring closes the loop: it surfaces new failures in live traffic, which you then curate into your evaluation dataset to fix in the next iteration.

**Related:** [Production monitoring overview](<../production_monitoring/_index.md>) · [Start and configure monitoring](<../manage_production_scorers/_index.md>)

---

## How it all fits together

Each concept serves a specific stage of the quality loop:

| Stage | Key concept(s) |
| --- | --- |
| Trace your agent | Traces, spans |
| Find an issue | Traces, sessions, UI and SQL querying, natural-language analysis via Genie Code |
| Collect feedback and curate a dataset | Assessments (feedback + expectations), evaluation datasets |
| Write a scorer, fix the agent, and evaluate the fix | Scorers, evaluation runs |
| Monitor production | Production monitoring, scheduled scorers |

The loop connects them: production monitoring identifies new failure cases → you curate them into a dataset → you write or tune a scorer → you evaluate to confirm the fix → the improved agent goes to production → monitoring watches for the next issue.

---

## Next steps

- [Instrument your agent](<../overview.md>) — add tracing to your agent in a few lines
- [Observe and find issues](<../observe_with_traces.md>) — explore and analyze captured traces
- [Build an evaluation dataset](<../build_eval_dataset/_index.md>) — curate traces into structured test cases
- [Run an evaluation](<../evaluate_app/_index.md>) — score your agent against a dataset
- [Set up production monitoring](<../production_monitoring/_index.md>) — detect quality regressions in live traffic
