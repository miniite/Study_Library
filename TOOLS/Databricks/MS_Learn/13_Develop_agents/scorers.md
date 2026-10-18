---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/scorers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/scorers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Scorers and LLM judges

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/scorers)

<!-- explainer:start -->
> **From Microsoft Learn** - Scorers in MLflow define the evaluation criteria for your agent and return pass/fail, numeric, or categorical scores. Use the same scorers in development and production.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/scorers](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/scorers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Scorers are a key component of the MLflow GenAI evaluation framework. They provide a unified interface to define evaluation criteria for your models, agents, and applications. Like their name suggests, scorers score how well your application did based on the evaluation criteria. This could be a pass/fail, true/false, numerical value, or a categorical value.

You can use the same scorer for [evaluation in development](<evaluate_app/_index.md>) and [monitoring in production](<production_monitoring/_index.md>) to keep evaluation consistent throughout the application lifecycle.

Choose the right type of scorer depending on how much customization and control you need. Each approach builds on the previous one, adding more complexity and control.

Start with [built-in judges](#built-in-judges) for quick evaluation. As your needs evolve, build [custom LLM judges](<custom_judge.md>) for domain-specific criteria and create [custom code-based scorers](<custom_scorers.md>) for deterministic business logic.

| **Approach** | **Level of customization** | **Use cases** |
| --- | --- | --- |
| [**Built-in judges**](<judges.md>) | Minimal (moderate for Guidelines judges) | Quickly try LLM evaluation with built-in scorers such as `Correctness` and `RetrievalGroundedness`. Built-in judges also include [**Guidelines judges**](<guidelines/_index.md>), built-in judges that check whether responses pass or fail custom natural-language rules, such as style or factuality guidelines. |
| [**Custom judges**](<custom_judge.md>) | Full | Create fully customized LLM judges with detailed evaluation criteria and feedback optimization. Capable of returning numerical scores, categories, or boolean values. |
| [**Code-based scorers**](<custom_scorers.md>) | Full | Programmatic and deterministic scorers that evaluate things like exact matching, format validation, and performance metrics. |
| [**Third-party scorers**](<third_party_scorers.md>) | Full | When you need specialized metrics available from open-source evaluation frameworks. |

The following screenshot shows the results from the built-in LLM judge `Safety` and a custom scorer `exact_match`:

![Example metrics from scorers](<../_media/basic_scorer_example_ui_fa9847_f7d7d2.png>)

## How scorers work

A scorer receives a [Trace](<overview.md>) from either `evaluate()` or the monitoring service. It then does the following:

1. Parses the `trace` to extract specific fields and data that are used to assess quality
2. Runs the scorer to perform the quality assessment based on the extracted fields and data
3. Returns the quality assessment as [`Feedback`](<dev_annotations/_index.md>) to attach to the `trace`

![Evaluation traces](<../_media/predefined_traces_996643_c339bb.png>)

![Evaluation UI](<../_media/predefined_ui_8501bf_f3f047.png>)

## LLMs as judges

LLM judges are a type of MLflow `Scorer` that uses Large Language Models for quality assessment.

Think of a judge as an AI assistant specialized in quality assessment. It can evaluate your app's inputs, outputs, and even explore the entire execution trace to make assessments based on criteria you define. For example, a judge can understand that `give me healthy food options` and `food to keep me fit` are similar queries.

Note

Judges are a type of scorer that use LLMs for evaluation. Use them directly with `mlflow.genai.evaluate()` or wrap them in [custom scorers](<custom_scorers.md>) for advanced scoring logic.

### Built-in LLM judges

MLflow provides research-validated built-in judges for common quality dimensions like relevance, safety, groundedness, and correctness. For the complete list and detailed guidance on each judge, see [Built-in LLM judges](<judges.md>).

### Multi-turn judges

For conversational AI systems, MLflow also provides built-in judges that evaluate entire conversations rather than individual turns. See [Multi-turn judges](<judges.md#multi-turn-judges>).

### Custom LLM judges

In addition to built-in judges, you can create your own judges using custom prompts and instructions.

Use custom LLM judges when you need to define specialized evaluation tasks, need more control over grades or scores (not just pass/fail), or need to validate that your agent made appropriate decisions and performed operations correctly for your specific use case. Use [judge alignment](<align_judges/_index.md>) to train custom LLM judges to match human evaluation standards through systematic feedback.

See [Custom judges](<custom_judge.md>).

### Select the LLM that powers the judge

By default, each judge uses a [Databricks-hosted LLM](#llm-judge-trust) designed to perform GenAI quality assessments. You can change the judge model by using the `model` argument in the judge definition. Specify the model in the format `<provider>:/<model-name>`. For example:

```python
from mlflow.genai.scorers import Correctness

Correctness(model="databricks:/databricks-gpt-5-mini")
```

## Information about the models powering LLM judges

- LLM judges might use third-party services to evaluate your AI applications, including Azure OpenAI operated by Microsoft.
- For Azure OpenAI, Databricks has opted out of Abuse Monitoring so no prompts or responses are stored with Azure OpenAI.
- When cross-Geo processing is disabled, LLM judges process content in the workspace's [Databricks Geo](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos). If no eligible in-Geo model is available, the judge returns a geo-restriction error. When [cross-Geo processing](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos#cross-geo-processing) is enabled, LLM judges can process content in other Geos.
- Disabling [Partner-powered AI features](<../11_Genie/partner_powered.md>) prevents the LLM judge from calling partner-powered models. You can still use LLM judges by providing your own model.
- LLM judges are intended to help customers evaluate their AI agents/applications, and LLM judge outputs should not be used to train, improve, or fine-tune an LLM.

### Judge accuracy

Databricks continuously improves judge quality through:

- **Research validation** against human expert judgment
- **Metrics tracking**: Cohen's Kappa, accuracy, F1 score
- **Diverse testing** on academic and real-world datasets

## Code-based scorers

Custom code-based scorers offer the ultimate flexibility to define precisely how your agent's quality is measured. You can define evaluation metrics tailored to your specific business use case, whether based on simple heuristics, advanced logic, or programmatic evaluations.

Use custom scorers for the following scenarios:

1. Defining a custom heuristic or code-based evaluation metric.
2. Customizing how the data from your app's trace is mapped to built-in LLM judges.
3. Using your own LLM (rather than a Databricks-hosted LLM judge) for evaluation.
4. Any other use cases where you need more flexibility and control than provided by custom LLM judges.

See [Code-based scorers](<custom_scorers.md>).

**Next step:** [Built-in LLM judges](<judges.md>)
