---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/msft_m365_copilot"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-m365-copilot"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Genie on Microsoft 365 Copilot

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-m365-copilot)

<!-- explainer:start -->
> **From Microsoft Learn** - Set up and use the Databricks Genie app for Microsoft 365 Copilot to bring Genie chat into Microsoft 365 Copilot for natural-language data answers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-m365-copilot](https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-m365-copilot); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Chat with [Genie](<../11_Genie/chat/_index.md>) on Microsoft 365 Copilot to ask data questions and get answers. Set up the integration using the Databricks Genie app in Microsoft Teams or through Power Platform.

This integration uses the same model providers and trust and safety guarantees as Genie. See [Hosting provider used when partner-powered AI features setting is enabled and disabled](<../11_Genie/partner_powered.md#features>) and [Databricks AI assistive features trust and safety](<../11_Genie/databricks_ai_trust/_index.md>).

This page describes how to download, set up, and use the Databricks Genie app in Microsoft 365 Copilot.

Important

Azure Databricks agents might generate inaccurate responses. Verify before acting on agent output.

## Connect to Genie

Connect to Genie using one of the following methods:

- Install the Databricks Genie app in Microsoft Teams. Check you complete the prerequisites before installing. See [Databricks Genie app in Microsoft Teams](<msft_teams/_index.md>) for details.
- Connect to Genie Agents in Copilot Studio. You must create a connection to Power Platform from Azure Databricks, then connect to Copilot Studio. See [Create an Azure Databricks connection on Microsoft Power Platform](<setup.md>) and [Connect to Genie Agents in Copilot Studio](<copilot_studio.md#use-genie-copilot>) for details.

Databricks recommends connecting with the Databricks Genie app in Microsoft Teams. It uses Genie instead of individual Genie Agents, so the integration is easier to set up. This direct connection also provides lower latency.

## Chat with Genie on Microsoft 365 Copilot

After you establish a connection to Genie Agents, you can chat with Genie through Microsoft 365 Copilot using one of the following methods:

1. Access Genie from **More agents**:

   1. From the Microsoft 365 Copilot landing page, click **More agents** from the sidebar.
   2. Search for and select **Databricks Genie** if you installed the app from Microsoft Teams, or select the corresponding Copilot Studio connection you created.
   3. Send your question to Genie.
2. Ask Genie from **New chat**:

   1. Type `@Databricks` and select **Databricks Genie**.
   2. Send your question.

## Limitations

See [limitations](<msft_teams/08_Limitations.md#limitations>) for Databricks Genie app for Microsoft Teams.

## Additional resources

- [Use Genie One](<../11_Genie/genie_one/_index.md>)
- [Chat in Genie One](<../11_Genie/chat/_index.md>)
- [Databricks Genie app in Microsoft Teams](<msft_teams/_index.md>)
- [Azure Databricks and Microsoft Power Platform integration](<msft_power_platform.md>)
- For support, see the [Azure Databricks help center](https://help.databricks.com).
