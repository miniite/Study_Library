---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/genie_slack/05_Data_routing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Genie app for Slack - Data routing

[← Configuration levels and overrides](<04_Configuration_levels_and_overrides.md>) · [Monitor usage with audit logs →](<06_Monitor_usage_with_audit_logs.md>) · section 5/7 of [Databricks Genie app for Slack](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - The Databricks Genie app for Slack lets users ask natural-language data questions in a Slack DM, group, or channel by mentioning @Genie for instant answers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack](https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie processes your questions and stores conversation history in your workspace's region. Requests between Slack and your workspace pass through a central Azure Databricks service in the Azure Databricks control plane. The central service doesn't persist or log any request or answer content. It stores only the mapping between your Slack workspace and your Azure Databricks workspace.

The central service runs in the `us-west-2` region, regardless of your workspace's region. If your workspace uses an IP access list, add the outbound IPs of the Azure Databricks control plane in the `us-west-2` region. See [Outbound IPs from Azure Databricks control plane](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region#outbound).

When you ask a question in Slack:

1. Slack sends your question to the central service.
2. The central service forwards the request to your Azure Databricks workspace.
3. Genie processes the request and generates an answer in your workspace.
4. The answer returns to Slack through the central service.
