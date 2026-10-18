---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/create_and_edit_prompts/03_Step_3_Edit_the_prompt"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/create-and-edit-prompts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and edit prompts - Step 3. Edit the prompt

[← Step 2: Use the prompt in your application](<02_Step_2_Use_the_prompt_in_your_appl.md>) · [overview ↑](<_index.md>) · section 3/3 of [Create and edit prompts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to create new prompts and manage versions in the MLflow Prompt Registry using the UI and Python SDK
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/create-and-edit-prompts](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/create-and-edit-prompts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Prompt versions are immutable after you create them. To edit a prompt, you must create a new version. This Git-like versioning maintains complete history and enables rollbacks.

### Use the Databricks MLflow UI

To create a new version:

1. On the **Prompts** tab, click ![New versions button.](<../../_media/new_version_button_5531d4_b190e7.png>) next to the prompt you want to edit.

   ![Edit existing prompt.](<../../_media/create_new_version_be9383_3a0dcd.png>)
2. Type your prompt and click **Save**.

#### Compare prompt templates (text diff)

To compare the template text between prompt versions:

1. On the **Prompts** tab, click the name of the prompt.

   ![Prompt name in table.](<../../_media/prompt_name_in_table_cfd2cd_fa4218.png>)
2. At the upper left, click **Compare** and select the versions to compare.

   ![Compare prompts screen.](<../../_media/prompt_versions_ui_802789_e19693.png>)

#### Compare prompt quality across evaluation runs

The **Compare** button shows a text diff between templates. To compare which version produces better outputs, run evaluations on both versions using the same dataset and judges, then use the evaluation run comparison. See [Evaluate prompt versions](<../evaluate_prompts/_index.md>) and [Compare evaluation runs](<../evaluate_app/_index.md>).

### Use the Python SDK

Create a new version by calling [`mlflow.genai.register_prompt()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.register_prompt) with an existing prompt name:

```python
import mlflow

# Define the improved template
new_template = """\
You are an expert summarizer. Condense the following content into exactly {{ num_sentences }} clear and informative sentences that capture the key points.

Content: {{content}}

Your summary should:
- Contain exactly {{num_sentences}} sentences
- Include only the most important information
- Be written in a neutral, objective tone
- Maintain the same level of formality as the original text
"""

# Register a new version
updated_prompt = mlflow.genai.register_prompt(
    name=f"{uc_schema}.{prompt_name}",
    template=new_template,
    commit_message="Added detailed instructions for better output quality",
    tags={
        "author": "data-science-team@company.com",
        "improvement": "Added specific guidelines for summary quality"
    }
)

print(f"Created version {updated_prompt.version} of '{updated_prompt.name}'")
```

## Step 4. Use the new prompt

The following code shows how to use the prompt.

```python
# Load a specific version using URI syntax
prompt = mlflow.genai.load_prompt(name_or_uri=f"prompts:/{uc_schema}.{prompt_name}/2")

# Or load from specific version
prompt = mlflow.genai.load_prompt(name_or_uri=f"{uc_schema}.{prompt_name}", version="2")
```

## Step 5. Search and discover prompts

To find prompts in your Unity Catalog schema:

```python
# REQUIRED format for Unity Catalog - specify catalog and schema
results = mlflow.genai.search_prompts("catalog = 'main' AND schema = 'default'")

# Using variables for your schema
catalog_name = uc_schema.split('.')[0]  # 'main'
schema_name = uc_schema.split('.')[1]   # 'default'
results = mlflow.genai.search_prompts(f"catalog = '{catalog_name}' AND schema = '{schema_name}'")

# Limit results
results = mlflow.genai.search_prompts(
    filter_string=f"catalog = '{catalog_name}' AND schema = '{schema_name}'",
    max_results=50
)
```

## Example notebook

#### Create and edit prompts example notebook

[Get notebook](https://docs.databricks.com/notebooks/source/mlflow3/create-edit-prompts.html)

## Additional resources

- [Evaluate prompt versions](<../evaluate_prompts/_index.md>) - Compare different prompt versions to identify the best performer.
- [Track prompts with app versions](<../track_prompts_app_versions/_index.md>) - Link prompt versions to your application versions.
- [Use prompts in deployed apps](<../use_prompts_in_deployed_apps.md>) - Deploy prompts to production with aliases.
