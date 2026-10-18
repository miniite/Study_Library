---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/workspace_model_registry/07_Control_notification_preferences"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model lifecycle using the Workspace Model Registry (legacy) - Control notification preferences

[← Use model for inference](<06_Use_model_for_inference.md>) · [Annotate a model or model version →](<08_Annotate_a_model_or_model_version.md>) · section 7/10 of [Manage model lifecycle using the Workspace Model Registry (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Learn how to manage the lifecycle of MLflow Models in the Workspace Model Registry (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can configure Workspace Model Registry to notify you by email about activity on registered models and model versions that you specify.

On the registered model page, the **Notify me about** menu shows three options:

![Email notifications menu](<../../_media/email_notifications_menu_b0f213_0caa97.png>)

- **All new activity**: Send email notifications about all activity on all model versions of this model. If you created the registered model, this setting is the default.
- **Activity on versions I follow**: Send email notifications only about model versions you follow. With this selection, you receive notifications for all model versions that you follow; you cannot turn off notifications for a specific model version.
- **Mute notifications**: Do not send email notifications about activity on this registered model.

The following events trigger an email notification:

- Creation of a new model version
- Request for a stage transition
- Stage transition
- New comments

You are automatically subscribed to model notifications when you do any of the following:

- Comment on that model version
- Transition a model version's stage
- Make a transition request for the model's stage

To see if you are following a model version, look at the Follow Status field on the [model version page](#model-version-page), or at the table of model versions on the [registered model page](#registered-model-page).

### Turn off all email notifications

You can turn off email notifications in the Workspace Model Registry Settings tab of the User Settings menu:

1. Click your username in the upper-right corner of the Azure Databricks workspace, and select **Settings** from the drop-down menu.
2. In the **Settings** sidebar, select **Notifications**.
3. Turn off **Model Registry email notifications**.

An account admin can turn off email notifications for the entire organization in the [admin settings page](<../../25_Administration/admin_concepts/_index.md>).

### Maximum number of emails sent

Workspace Model Registry limits the number of emails sent to each user per day per activity. For example, if you receive 20 emails in one day about new model versions created for a registered model, Workspace Model Registry sends an email noting that the daily limit has been reached, and no additional emails about that event are sent until the next day.

To increase the limit of the number of emails allowed, contact your Azure Databricks account team.

## Webhooks

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

[Webhooks](<../model_registry_webhooks/_index.md>) enable you to listen for Workspace Model Registry events so your integrations can automatically trigger actions. You can use webhooks to automate and integrate your machine learning pipeline with existing CI/CD tools and workflows. For example, you can trigger CI builds when a new model version is created or notify your team members through Slack each time a model transition to production is requested.
