---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/genie_slack/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Genie app for Slack - Prerequisites

[← overview](<_index.md>) · [Set up the Databricks Genie app for Slack →](<02_Set_up_the_Databricks_Genie_app_fo.md>) · section 1/7 of [Databricks Genie app for Slack](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - The Databricks Genie app for Slack lets users ask natural-language data questions in a Slack DM, group, or channel by mentioning @Genie for instant answers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack](https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before installing the Databricks Genie app for Slack, do the following:

- An account admin must enable the **Databricks Genie for Slack** Public Preview in the account console.
- If your workspace uses an IP access list, add the outbound IPs of the Azure Databricks control plane in the `us-west-2` region. See [Outbound IPs from Azure Databricks control plane](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region#outbound).

## Install the Databricks Genie app for Slack

A Slack workspace administrator must install the Databricks Genie app for Slack using a direct URL:

1. Download the Databricks App for Slack by clicking the button:

   [![Databricks Genie app for Slack install button](<../../_media/slack_genie_button_small_fc6bf3_fe0ca6.png>)](https://accounts.cloud.databricks.com/api/2.0/slack-gateway/install)
2. You are redirected to the Slack authorization page. Review the requested permissions and click **Allow** to install the Databricks Genie app for Slack to your Slack workspace.

   Note

   If your Slack workspace requires admin approval for third-party apps, submit the install request and ask a Slack admin to approve it.
