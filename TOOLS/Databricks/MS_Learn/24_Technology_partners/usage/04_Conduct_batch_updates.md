---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/usage/04_Conduct_batch_updates"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-power-platform/usage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure Databricks data on Microsoft Power Platform - Conduct batch updates

[← Create Dataverse virtual tables with your Azure Databricks data](<03_Create_Dataverse_virtual_tables_wi.md>) · [Concurrent writes →](<05_Concurrent_writes.md>) · section 4/5 of [Use Azure Databricks data on Microsoft Power Platform](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to build apps in Power Apps and flows in Power Automate using Databricks data on Microsoft Power Platform.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-power-platform/usage](https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-power-platform/usage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you need to perform bulk create, update, or delete operations in response to Power Apps inputs, Databricks recommends to implement a Power Automate flow. To accomplish this, do the following:

1. Create a canvas app using your Azure Databricks connection in Power Apps.
2. Create a Power Automate flow using the Azure Databricks connection and use Power Apps as the trigger.
3. In the Power Automate trigger, add the input fields that you want to pass from Power Apps to Power Automate.
4. Create a collection object within Power Apps to collect all of your changes.
5. Add the Power Automate flow to your canvas app.
6. Call the Power Automate flow from your canvas app and iterate over the collection using a `ForAll` command.

   ```sql
   ForAll(collectionName, FlowName.Run(input field 1, input field 2, input field 3, …)
   ```
