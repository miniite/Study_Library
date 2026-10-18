---
id: "TOOLS/Databricks/MS_Learn/11_Genie/partner_powered"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/partner-powered"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Partner-powered AI features

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/partner-powered)

<!-- explainer:start -->
> **From Microsoft Learn** - The partner-powered AI features setting controls whether AI assistive features use partner-hosted models (Azure OpenAI, Anthropic) or Databricks-hosted models.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/partner-powered](https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/partner-powered); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The **partner-powered AI features** setting controls whether some features are powered by models hosted by a partner provider. By default, this setting is enabled for all workspaces that do not have a [compliance security profile (CSP)](<../26_Security_compliance/enhanced_security_compliance/_index.md>) enabled. For CSP workspaces, this setting is disabled by default.

Enabling this setting gives users access to more features. This setting can be disabled in either the [account](#account) or the [workspace](#workspace).

When enabled, features that use this setting are currently powered by Azure OpenAI service or Anthropic on Databricks.

Even when the setting is enabled, some features continue to use a Databricks-hosted model, such as Genie Code Autocomplete. For the hosting provider used by each feature, see the [table below](#features).

When the **partner-powered AI features** setting is disabled, AI assistive features use Databricks-hosted models where available for workspaces in the US and EU data boundary. For workspaces in other geographies, Databricks-hosted models require [cross geography processing](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos#enable-cross-geo-processing). Some features, such as Genie Code's agentic capabilities, are not available when the **partner-powered AI features** setting is disabled. Genie Code is still available without its agentic capabilities, using a Databricks-hosted model.

## Hosting provider used when partner-powered AI features setting is enabled and disabled

The table below lists the features that are affected by the **partner-powered AI features** setting, and which hosting provider each feature uses when the setting is enabled and disabled.

| Feature | Hosting provider when partner-powered AI features is enabled | Hosting provider when partner-powered AI features is disabled |
| --- | --- | --- |
| [Genie Code Autocomplete](<code_assistant/_index.md>) | Databricks | Databricks |
| [Genie Code agentic capabilities](<genie_code.md#requirements>) | Azure OpenAI service and Anthropic on Databricks† | **Feature is not available** |
| [Genie Code non-agentic capabilities](<genie_code.md>) | Azure OpenAI service | Databricks for non-CSP workspaces. For [CSP workspaces](<../26_Security_compliance/security_profile.md>), availability depends on the compliance standard.‡ |
| AI/BI dashboard [AI-assisted visualizations](<dashboard_agent.md>) and [companion Genie Agents](<../16_Business_intelligence/genie_spaces/_index.md>) (Public Preview) | Azure OpenAI service | **Feature is not available** |
| [Genie Agents Chat mode](<genie_agents.md>) | Azure OpenAI service | **Feature is not available** |
| [Genie Agents Agent mode](<concepts/_index.md>) | Anthropic on Databricks† | **Feature is not available** |
| [Genie One](<genie_one/_index.md>) | Anthropic on Databricks† | **Chat in Genie One is not available**. Users can still access Genie One and interact with data assets. |
| [Genie App Builder](<../19_Apps/genie_app_builder.md>) | Azure OpenAI service and Anthropic on Databricks† | **Feature is not available** |
| [AI-generated comments](<../06_Data_guides/ai_comments.md>) | Azure OpenAI service | Databricks |
| [LLMs as judges](<../13_Develop_agents/scorers.md>)\* | Azure OpenAI service | **Users must specify model to use** |
| [Synthetic data generation](<../13_Develop_agents/synthesize_evaluation_set/04_Information_about_the_models_power.md#information-about-the-models-powering-synthetic-data>)\* | Azure OpenAI service | **Feature is not available** |

\* These features are not [AI assistive features](<databricks_ai.md>), but require the **partner-powered AI features** setting.

† Anthropic on Databricks uses endpoints hosted by Databricks within the Databricks security perimeter.

‡ When partner-powered AI features are disabled, the Databricks-hosted models that power Genie Code are available in CSP workspaces with the HIPAA compliance standard. Other compliance standards are not supported.

For more information on AI assistive features, see [Databricks AI assistive features trust and safety](<databricks_ai_trust/_index.md>)

## For an account: Disable or enable partner-powered AI features

The **partner-powered AI features** setting is enabled by default. However, account admins can disable the setting for all workspaces within an account. Account admins can also enforce the setting for the entire account.

Enabling or disabling the **partner-powered AI features** setting for your account is captured as an account event in audit logs. See [Account-level authentication events](<../25_Administration/audit_logs_05dc40/_index.md>).

Tip

If you can't enable Genie Code or other partner-powered AI features using the following instructions, you might need to disable **Enforce data processing within workspace Geography for AI features**. See [Enable cross-Geo processing](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos#enable-cross-geo-processing).

1. As an account admin, log in to the [account console](https://accounts.azuredatabricks.net).

   Important

   If no users in your Microsoft Entra ID tenant have yet logged in to the account console, you or another user in your tenant must log in as the first account admin. To do this, you must be a Microsoft Entra ID Global Administrator, but only when you first log in to the Azure Databricks Account Console. Upon first login, you become an Azure Databricks account admin and no longer need the Microsoft Entra ID Global Administrator role to access the Azure Databricks account. As the first account admin, you can assign users in the Microsoft Entra ID tenant as additional account admins (who can assign more account admins). Additional account admins do not require specific roles in Microsoft Entra ID. See [Manage users, service principals, and groups](<../25_Administration/users_groups/_index.md>).
2. Click **Settings**.
3. Click the **Feature enablement** tab.
4. For the **Enable partner-powered AI features** option, select **Off** or **On**.
5. Prevent workspace overrides with the **Enforce** setting:

   ![Enforce setting that overrides a workspace setting.](<../_media/enforce_enable_ac46c6_c509c4.png>)

When partner-powered AI features are disabled, Databricks-hosted models continue to power AI assistive features when available.

## For a workspace: Disable or enable partner-powered AI features

If your account admin enables partner-powered AI features including Genie Code, it is enabled by default in workspaces. Unless the account admin chose to enforce the setting, workspace admins can disable it for their workspaces.

To disable partner-powered AI features in a workspace:

1. Click your username in the top bar of the Databricks workspace > **Settings**.
2. In the left pane under **Workspace admin**, click the **Advanced** tab.
3. To disable partner-powered AI features, click the toggle **Off** for **Partner-powered AI features**.
