---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/live_app_testing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/live-app-testing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Test an agent with the Chat UI

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/live-app-testing)

<!-- explainer:start -->
> **From Microsoft Learn** - The MLflow Review App Chat UI lets domain experts chat with your deployed agent and give immediate feedback to vibe check responses before production.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/live-app-testing](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/live-app-testing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The MLflow Review App includes a built-in chat interface that allows domain experts to interactively test your agent and provide immediate feedback. Use the Chat UI as a way to vibe check your app.

Important

The Review App Chat UI requires an agent deployed to a [Model Serving endpoint](<author_agent_model_serving/_index.md>). It does not currently support agents deployed on [Databricks Apps](<author_agent/_index.md>). If you deploy your agent on Databricks Apps, you can still [label existing traces](<label_existing_traces/_index.md>) for evaluation. Databricks is building review and feedback support directly into the [chatbot template](<chat_app.md>).

## When to use Chat UI testing

Chat UI testing is ideal when you want to:

- Test conversational flows and multi-turn interactions with domain experts
- Collect expert feedback on application responses and behavior
- Validate updates in a safe environment before production deployment

## Prerequisites

- MLflow and required packages must be installed. The features described in this guide require MLflow version 3.1.0 or above. Run the following command to install or upgrade the MLflow SDK, including extras needed for Databricks integration:

  ```bash
  pip install --upgrade "mlflow[databricks]>=3.1.0" openai "databricks-connect>=16.1"
  ```
- Your development environment must be connected to the [MLflow Experiment](<core_concepts/_index.md>) where your agent traces are logged.

  - Follow [What is agent observability and quality?](<agent_observability_and_quality.md>) to connect your development environment.
- Domain experts must have all of the following to use the Review App's Chat UI:

  - **Account provisioning**: The reviewer must be provisioned in your Databricks account. Account admins can use account-level SCIM provisioning to sync users from your identity provider, or manually register users and groups. See [User and group management](<../25_Administration/scim.md>) for details.
  - **Workspace access entitlement**: The reviewer must have the **Workspace access** entitlement for the workspace that hosts the experiment. The Review App loads through workspace UI routes that require this entitlement, so account provisioning alone is not enough. See [Assign a user to a workspace](<../25_Administration/users/_index.md>) to assign entitlements.
  - **Endpoint access**: **CAN\_QUERY** permission on the model serving endpoint.

## Set up and collect feedback with the Chat UI

The MLflow Review App's Chat UI connects to a deployed version of your agent, allowing domain experts to chat with your app and provide immediate feedback. Follow these steps to set up the Chat UI and collect feedback:

1. [Package your app using Custom Agents](<author_agent_model_serving/_index.md>) and [deploy it using Deploy on Apps](<deploy_agent/_index.md>) as a Model Serving endpoint.
2. Add the endpoint to your experiment's review app:

   Note

   The below example adds a Databricks hosted LLM to the review app. Replace the endpoint with your app's endpoint from step 1.

   ```python
   from mlflow.genai.labeling import get_review_app

   # Get review app for current MLflow experiment
   review_app = get_review_app()

   # Connect your deployed agent endpoint
   review_app.add_agent(
       agent_name="claude-sonnet",
       model_serving_endpoint="databricks-claude-sonnet-4-5",
   )

   print(f"Share this URL: {review_app.url}/chat")
   ```
3. Once configured, share the Review App URL with your domain experts. They'll be able to:

- Access the chat interface through their web browser
- Interact with your application by typing questions
- Provide feedback after each response using the built-in feedback controls
- Continue the conversation to test multiple interactions

## Review App content rendering

The Chat UI uses domain expert queries as input, live agent endpoint responses as output, and stores results in MLflow traces. You don't need to provide a custom labeling schema, as this approach uses fixed feedback questions.

The Review App automatically renders different content types from your MLflow Trace:

- **Retrieved documents**: Documents within a [`RETRIEVER` span](<overview.md>) are rendered for display
- **OpenAI format messages**: Inputs and outputs of the MLflow Trace following OpenAI chat conversations are rendered:
  - `outputs` that contain an OpenAI format [ChatCompletions](https://platform.openai.com/docs/api-reference/chat/object) object
  - `inputs` or `outputs` dicts that contain a `messages` key with an [array of OpenAI format chat messages](https://platform.openai.com/docs/api-reference/chat/create#chat-create-messages)
    - If the `messages` array contains OpenAI format tool calls, they are also rendered
- **Dictionaries**: Inputs and outputs of the MLflow Trace that are dicts are rendered as pretty-printed JSONs

Otherwise, the content of the `input` and `output` from the root span of each trace are used as the primary content for review.

## View chat feedback

All interactions and feedback collected through the Chat UI are automatically captured as traces in MLflow.

To view the traces from chat interactions:

1. Navigate to the MLflow UI
2. Find the experiment associated with your Review App session
3. Browse the traces to see the full conversation history
4. Review the feedback attached to each response

## Next steps

- Learn how to [label existing traces](<label_existing_traces/_index.md>) for more systematic feedback collection
- Explore [end-user feedback collection](<human_feedback.md>) for production applications

**Next step:** [Evaluation dataset reference](<eval_datasets/_index.md>)
