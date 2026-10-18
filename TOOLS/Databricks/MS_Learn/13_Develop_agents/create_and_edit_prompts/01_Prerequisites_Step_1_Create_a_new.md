---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/create_and_edit_prompts/01_Prerequisites_Step_1_Create_a_new"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/create-and-edit-prompts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and edit prompts - Prerequisites + Step 1. Create a new prompt

[← overview](<_index.md>) · [Step 2: Use the prompt in your application →](<02_Step_2_Use_the_prompt_in_your_appl.md>) · section 1/3 of [Create and edit prompts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to create new prompts and manage versions in the MLflow Prompt Registry using the UI and Python SDK
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/create-and-edit-prompts](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/create-and-edit-prompts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

1. Install MLflow and required packages

   ```bash
   pip install --upgrade "mlflow[databricks]>=3.14.0" openai
   ```
2. Create an MLflow experiment by following the [set up your environment quickstart](<../agent_observability_and_quality.md>).
3. Create or identify a Unity Catalog schema for storing prompts. You must have the `CREATE FUNCTION`, `EXECUTE`, and `MANAGE` privileges on the Unity Catalog schema.

You can create prompts in the Databricks MLflow UI, or programmatically using the MLflow Python SDK.

### Use the Databricks MLflow UI

To create a prompt in the UI:

1. Navigate to your MLflow experiment.
2. Click the **Prompts** tab.

   ![MLflow experiments page showing Prompts tab.](<../../_media/prompts_tab_060d88_32302f.png>)
3. Click ![the new prompt button](<../../_media/new_prompt_button_24adc3_f2f9a6.png>). A dialog appears.

   ![New Prompt dialog.](<../../_media/new_prompt_dialog_8cdc5f_6c168f.png>)
4. If you haven't yet selected a schema for this experiment, the dialog includes a **Target schema** field. To choose a schema:

   1. Next to the **Target schema** field, click **Choose** to open the schema picker.
   2. In the picker, select the schema you want and click **Confirm**. You must have the following permissions on the schema: `CREATE FUNCTION`, `EXECUTE`, and `MANAGE`.
5. In the **Name** field, type a name for the prompt. Prompt names can contain only letters, numbers, hyphens, underscores, and dots.
6. For **Prompt type**, select one of the following:

   - **Text**: A single text template. Use this for completion-style prompts.
   - **Chat**: A list of role-based messages (for example, `system` and `user`). Use this for chat-style prompts that target conversational models.
7. In the **Prompt** field, type your prompt content. Use `{{variable_name}}` syntax to define variables that you fill in at runtime.
8. (Optional) In the **Commit message** field, type a short description of this version. Commit messages are stored with the prompt version and help you track changes across versions.
9. Click **Create**.

The prompt appears in the UI:

![Registered Prompt in UI](<../../_media/registered_prompt_bca464_50743b.png>)

### Use the Python SDK

1. Link your MLflow experiment to a default Prompt Registry location by setting an experiment tag using [`mlflow.set_experiment_tags`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.set_experiment_tags). This lets SDKs and tools infer your Unity Catalog prompt schema automatically.

   Use the `mlflow.promptRegistryLocation` tag with the value `catalog.schema`:

   ```python
   import mlflow

   # Link the current MLflow experiment to a UC schema for prompts
   mlflow.set_experiment_tags({
       "mlflow.promptRegistryLocation": "main.default"
   })
   ```
2. Create prompts using [`mlflow.genai.register_prompt()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.register_prompt). Prompts use double-brace syntax (`{{variable}}`) for template variables.

   ```python
   # Replace with a Unity Catalog schema where you have CREATE FUNCTION, EXECUTE, and MANAGE privileges
   uc_schema = "main.default"
   # This table is created in the UC schema specified in the previous line
   prompt_name = "summarization_prompt"

   # Define the prompt template with variables
   initial_template = """\
    Summarize content you are provided with in {{num_sentences}} sentences.

   Content: {{content}}
   """

   # Register a new prompt
   prompt = mlflow.genai.register_prompt(
       name=f"{uc_schema}.{prompt_name}",
       template=initial_template,
       # all following parameters are optional
       commit_message="Initial version of summarization prompt",
       tags={
            "author": "data-science-team@company.com",
            "use_case": "document_summarization",
            "task": "summarization",
            "language": "en",
            "model_compatibility": "gpt-4"
        }
    )

   print(f"Created prompt '{prompt.name}' (version {prompt.version})")
   ```
