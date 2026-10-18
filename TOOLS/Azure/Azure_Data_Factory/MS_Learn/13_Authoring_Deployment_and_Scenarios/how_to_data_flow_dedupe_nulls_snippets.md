---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/how_to_data_flow_dedupe_nulls_snippets"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-data-flow-dedupe-nulls-snippets"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dedupe rows and find nulls by using data flow snippets

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/how-to-data-flow-dedupe-nulls-snippets)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to easily dedupe rows and find nulls by using code snippets in data flows
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-data-flow-dedupe-nulls-snippets](https://learn.microsoft.com/en-us/azure/data-factory/how-to-data-flow-dedupe-nulls-snippets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

By using code snippets in mapping data flows, you can easily perform common tasks such as data deduplication and null filtering. This article explains how to easily add those functions to your pipelines by using data flow script snippets.
<br>
> [!VIDEO https://learn-video.azurefd.net/vod/player?id=9caa524f-5af1-4bfa-845f-72a170ac0e5d]

## Create a pipeline

1. Select **New Pipeline**.

1. Add a data flow activity.

1. Select the **Source settings** tab, add a source transformation, and then connect it to one of your datasets.

    ![Screenshot of the &quot;Source settings&quot; pane for adding a source type.](<../_media/snippet_adf_2_23765a.png>)

    The dedupe and null check snippets use generic patterns that take advantage of data flow schema drift. The snippets work with any schema from your dataset, or with datasets that have no pre-defined schema.

1. In the "Distinct row using all columns" section of [Data flow script (DFS)](<../14_Reference/data_flow_script/04_Script_snippets.md#distinct-row-using-all-columns>), copy the code snippet for DistinctRows.

1. [Go to the Data Flow Script documentation page and copy the code snippet for Distinct Rows.](<../14_Reference/data_flow_script/04_Script_snippets.md#distinct-row-using-all-columns>)

    ![Screenshot of a source snippet.](<../_media/snippet_adf_3_102204.png>)

1. In your script, after the definition for `source1`, hit Enter, and then paste the code snippet.

1. Do either of the following:

   * Connect this pasted code snippet to the source transformation that you created earlier in the graph by typing **source1** in front of the pasted code.

   * Alternatively, you can connect the new transformation in the designer by selecting the incoming stream from the new transformation node in the graph.

     ![Screenshot of the &quot;Conditional split settings&quot; pane.](<../_media/snippet_adf_4_609e33.png>)

   Now your data flow will remove duplicate rows from your source by using the aggregate transformation, which groups by all rows by using a general hash across all column values.
    
1. Add a code snippet for splitting your data into one stream that contains rows with nulls and another stream without nulls. To do so:

1. [Go back to the Snippet library and this time copy the code for the NULL checks.](<../14_Reference/data_flow_script/04_Script_snippets.md#check-for-nulls-in-all-columns>)

   b. In your data flow designer, select **Script** again, and then paste this new transformation code at the bottom. This action connects the script to your previous transformation by placing the name of that transformation in front of the pasted snippet.

   Your data flow graph should now look similar to this:

    ![Screenshot of the data flow graph.](<../_media/snippet_adf_1_97affb.png>)

  You have now created a working data flow with generic deduping and null checks by taking existing code snippets from the Data Flow Script library and adding them into your existing design.

## Related content

* Build the rest of your data flow logic by using mapping data flows [transformations](<../07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_overview.md>).
