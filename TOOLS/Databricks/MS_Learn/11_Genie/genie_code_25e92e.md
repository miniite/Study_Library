---
id: "TOOLS/Databricks/MS_Learn/11_Genie/genie_code_25e92e"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/getting-started/genie-code"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie Code for agent observability and evaluation

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/getting-started/genie-code)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Genie Code to analyze traces, debug errors, review evaluations, and get instrumentation guidance for your agents using natural language.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/getting-started/genie-code](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/getting-started/genie-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie Code provides a natural language interface for understanding, debugging, and improving your agents within MLflow. It has read access to everything in your experiment, from traces, prompts, and datasets to evaluation runs, scorers, and labeling sessions — so you can explore your observability and evaluation data conversationally instead of writing queries or navigating multiple UI pages.

To get started, click the Genie Code icon in the top-right of your workspace while viewing an experiment.

## Capabilities

Genie Code can help you with a wide range of observability and evaluation tasks, including:

- **Trace analysis and debugging**: Investigate failing traces, find errors, examine span trees, pinpoint root causes, analyze latency, and identify bottlenecks in your agent's execution flow. Deep-dive into any trace to inspect its full span hierarchy, including inputs, outputs, metadata, and token usage at every step.
- **Metrics and performance**: Compute latency percentiles (P50/P95/P99), track error rates and throughput over time, analyze token usage patterns and costs, and compare performance across different time periods or filters.
- **Quality and evaluations**: Review assessment scores from human feedback, LLM judges, and programmatic checks. Inspect evaluation datasets, check registered scorers and their configurations, and get help setting up `mlflow.genai.evaluate()` with the right scorers.
- **Labeling and review**: View labeling sessions and who's assigned to review traces, and inspect labeling schemas to understand feedback criteria such as ratings, comments, and expectations.
- **Prompt registry**: Browse prompts in Unity Catalog, view templates, versions, and aliases.
- **Instrumentation guidance**: Get help adding tracing to your code with `autolog()`, `@mlflow.trace`, or manual spans, with runnable code snippets you can paste directly into Azure Databricks notebooks.

Note

Genie Code reads data logged to your MLflow experiment: traces, span trees, evaluation scores, labeling sessions, registered prompts, and scorers. The trace analysis and debugging capability reads this logged data, not your application source code. "Pinpoint root causes" means identifying the span, input pattern, or execution step in the traces where a failure occurred, not the line of source code that caused it. Prompt templates not registered in Unity Catalog are also outside its scope.

## Example questions

Here are some things you can ask Genie Code:

- "Help me discover issues with my agent's tool calling in the traces for this experiment over the last 3 hours"
- "Identify cases where users get frustrated in the conversations with my agent"
- "Which sessions have the lowest user feedback scores, and what went wrong in those conversations?"
- "What are the most common failure patterns in my traces this past week, and what scorers should I add to catch them?"
- "Which spans consume the most tokens across all my traces?"
- "Find traces where the retriever returned no results but the agent still tried to answer"
- "Help me set up evaluation for my RAG agent with the right scorers"

## Requirements

To use Genie Code for agent observability and evaluation, your workspace needs the following:

- Partner-powered AI features enabled for both the account and workspace. See [Partner-powered AI features](<partner_powered.md>).
- Your workspace must be in a supported region. Genie Code is a [Designated Service](https://learn.microsoft.com/en-us/azure/databricks/resources/designated-services) that uses Geos to manage data residency. See [Geo availability of Genie Code features](<genie_code.md#geo-availability>).

## Additional resources

- [Tracing overview](<../13_Develop_agents/overview.md>) - Learn about MLflow Tracing for end-to-end observability.
- [Evaluate and improve](<../13_Develop_agents/eval_monitor.md>) - Set up evaluation and monitoring for your GenAI agents.
- [What is agent observability and quality?](<../13_Develop_agents/agent_observability_and_quality.md>) - Get started with MLflow 3 for GenAI.
