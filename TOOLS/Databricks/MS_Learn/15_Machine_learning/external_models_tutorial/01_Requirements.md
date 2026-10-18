---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/external_models_tutorial/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create external model endpoints to query OpenAI models - Requirements

[← overview](<_index.md>) · [Step 2: Create and manage an external model endpoint →](<02_Step_2_Create_and_manage_an_extern.md>) · section 1/4 of [Tutorial: Create external model endpoints to query OpenAI models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - This tutorial provides step-by-step instructions for configuring and querying an external model endpoint that serves OpenAI models.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models-tutorial](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Databricks Runtime 13.0 ML or above.
- MLflow 2.9 or above.
- OpenAI API keys.
- Install the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/tutorial) version 0.205 or above.

## (Optional) Step 0: Store the OpenAI API key using the Databricks Secrets CLI

You can provide your API keys either as plaintext strings in Step 3 or by using Azure Databricks Secrets.

To store the OpenAI API key as a secret, you can use the Databricks Secrets CLI (version 0.205 and above). You can also use the [REST API for secrets](https://docs.databricks.com/api/workspace/secrets/putsecret).

The following creates the secret scope named, `my_openai_secret_scope`, and then creates the secret `openai_api_key` in that scope.

```sh
databricks secrets create-scope my_openai_secret_scope
databricks secrets put-secret my_openai_secret_scope openai_api_key
```

## Step 1: Install MLflow with external models support

Use the following to install an MLflow version with external models support:

```sh
%pip install mlflow[genai]>=2.9.0
```
