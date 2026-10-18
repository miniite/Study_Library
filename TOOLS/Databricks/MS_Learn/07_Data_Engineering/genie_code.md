---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/genie_code"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/genie-code"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie Code task for jobs

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/genie-code)

<!-- explainer:start -->
> **From Microsoft Learn** - Add a Genie Code task to a Lakeflow Job to run an autonomous AI agent from a natural-language prompt, using upstream task outputs and your Genie Code settings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/genie-code](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/genie-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Use the Genie Code task to run an autonomous agent as part of a job. Genie Code works from a natural-language prompt and runs with auto-approve.

## What the Genie Code task does

The Genie Code task type launches a new Genie Code chat with your prompt and produces a response. Genie Code reads data, calls tools, and acts on your prompt without requiring additional input or approval. After the run completes, you can open the chat and continue to interact with Genie Code.

Use a Genie Code task when you want to automate complex analysis, data operations, or decision-making as part of a scheduled job. For example:

- Summarize overnight job results and email a report.
- Analyze incoming data and flag anomalies.
- Investigate a Jira ticket and propose a fix.
- Generate a weekly compliance audit.

## Requirements

- Your workspaces must have access to Genie Code's agentic capabilities. See [Requirements](<../11_Genie/genie_code.md#requirements>).
- Your task prompt must comply with Genie Code usage policies.

## Configure a Genie Code task

Note

The jobs UI displays options dynamically based on other configured settings.

To add a Genie Code task:

1. Navigate to the **Tasks** tab in the Jobs UI.
2. Click ![Plus icon.](<../_media/plusicon_83f045_936c65.svg>) **Add task**.
3. Enter a name into the **Task name** field.
4. In the **Type** drop-down menu, select `Genie Code`.

### Configure the prompt

Enter a natural-language prompt in the **Prompt** field. The prompt describes what you want the agent to do when the task runs. For example:

```
Check the most recent results in the batch_errors table. If error_count is above 5, create a summary of the errors by type and severity, then post a summary to #data-ops Slack channel.
```

### (Optional) Configure parameters

To reuse one prompt across runs with different values, reference job parameters in the prompt. Job parameters are pushed down to the task automatically, so you do not configure parameters on the task itself.

1. Define job parameters as key-value pairs on the job, using **Edit parameters** in the **Job details** sidebar. See [Configure job parameters](<job_parameters.md>).
2. In the prompt, reference a parameter with `{{name}}`, where `name` is the job parameter's key.

For example, with a job parameter named `region`:

```
Summarize yesterday's sales for {{region}} and flag anomalies.
```

When the task runs, Azure Databricks replaces each `{{name}}` placeholder with the parameter's value. A placeholder with no matching parameter is left unchanged. A job parameter's value can be a static value or a dynamic value reference, such as an upstream task's value. See [Dynamic value references](<dynamic_value_references/_index.md>).

### Finalize job configuration

1. (Optional) To configure retries, run-duration or streaming-backlog thresholds, or notifications, see  [Advanced task settings](<configure_task/_index.md>).
2. Click **Save task**.

To edit, clone, disable, or delete this task, see [Configure and edit tasks in Lakeflow Jobs](<configure_task/_index.md>).

## How Genie Code job tasks work

### Autonomous execution with auto-approval

When a Genie Code task runs, the agent executes your prompt autonomously. Auto-approval is always on for job tasks, so you do not confirm tool calls during the run. The agent uses an AI classifier to check each action against your prompt and blocks risky operations that fall outside the intended scope.

To understand how auto-approval works and its limits, see [Approve tool actions](<../11_Genie/navigate_genie_code/_index.md>).

Warning

Auto-approve is a productivity feature, not a security boundary, and you cannot disable it for a job task. Because the task runs unattended, be deliberate about what production data, sensitive workspaces, or shared resources the prompt can reach.

### Reading upstream task outputs

The agent can read the outputs of upstream tasks in the same job as part of its work. Describe the upstream data you want it to use in your prompt, and the agent retrieves the relevant task outputs during the run.

### Genie Code settings and MCP connections

The task inherits your Genie Code settings and any custom Model Context Protocol (MCP) connections you have configured. The agent has access to the same tools and data sources you would use in an interactive Genie Code session.

### Output

Each task run produces a continuable Genie Code conversation thread. When the task completes, the **Run output** displays a link to the conversation, the task prompt, and the agent's response. For a successful run, the **Final response** shows the agent's final message. If the message is very long, the run output shows the first part and the conversation keeps the full text. Click **Open conversation** to review what the agent did, ask follow-up questions, or continue the work interactively.

A downstream task can use the final response of a successful run with the dynamic value reference `{{tasks.<task_name>.output.response}}`, for example in a task parameter or an If/else condition. See [Dynamic value references](<dynamic_value_references/_index.md>).

## Limitations

- **Auto-approval cannot be disabled**: Job tasks always run with auto-approval on. You cannot turn it off or review actions before they execute.

## Additional resources

- [Configure and edit tasks in Lakeflow Jobs](<configure_task/_index.md>): Configure and edit tasks in Lakeflow Jobs.
- [Genie Code features and capabilities](<../11_Genie/features_capabilities.md>): Learn how to use Genie Code in general.
- [Genie Code scheduled tasks](<../11_Genie/scheduled_tasks.md>): Schedule Genie Code prompts to run on a recurring basis. A scheduled task runs interactively and produces a chat in your chat list, while a Genie Code job task runs as part of a job workflow.
