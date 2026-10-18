---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/serverless_budget_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/serverless-budget-policy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a serverless budget policy for an MLflow experiment

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/serverless-budget-policy)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure which serverless budget policy MLflow uses when it creates serverless workloads on behalf of an MLflow experiment, such as scheduled scorers for production monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/serverless-budget-policy](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/serverless-budget-policy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Set a [serverless budget policy](<../25_Administration/budget_policies.md>) on an MLflow experiment to control which policy MLflow uses for serverless workloads it runs against the experiment. Affected workloads include [scheduled scorers](<production_monitoring/_index.md>), [synthetic evaluation set generation](<synthesize_evaluation_set/_index.md>), and [agent evaluation](<evaluate_app/_index.md>).

By default, these workloads use the workspace's default serverless budget policy. If your workspace disables the default policy (for example, when each user and service principal must select a dedicated policy), MLflow cannot pick a fallback and registering a scorer or running an evaluation fails with the following error:

```text
403 Client Error: Forbidden
PERMISSION_DENIED: Unable to use fallback policies, please manually select a policy.
```

Set the policy on the experiment to unblock these workflows. MLflow then uses that policy for every serverless workload it creates for the experiment.

## Requirements

- Permission to use the budget policy you want to set. Users and service principals can only assign a policy that they are entitled to use.

## Set the budget policy in the UI

1. Open the MLflow experiment.
2. In the experiment **Details** panel, set the **Budget policy** to a policy you have access to use.

MLflow uses this policy for serverless workloads it creates on behalf of the experiment.

## Set the budget policy with the API

Use [`mlflow.set_experiment_tag()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.set_experiment_tag) to set the `mlflow.workload_creation_policy_id` tag on the experiment:

```python
import mlflow

mlflow.set_experiment_tag(
    experiment_id="<your-experiment-id>",
    key="mlflow.workload_creation_policy_id",
    value="<your-policy-id>",
)
```

After the tag is set, subsequent calls that create serverless workloads from the experiment (such as `Scorer.register()`) use the specified policy.

To find the ID of a budget policy, see [Attribute usage with serverless usage policies](<../25_Administration/budget_policies.md>).

## Additional resources

- [Attribute usage with serverless usage policies](<../25_Administration/budget_policies.md>) — Manage serverless budget policies across your account.

**Next step:** [Agent observability recipes](<recipes.md>)
