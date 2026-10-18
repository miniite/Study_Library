---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration/how_to_assess_your_synapse_pipelines_for_upgr"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-assess-your-synapse-pipelines-for-upgrade"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Assess your Azure Synapse Analytics pipelines for upgrade to Fabric Data Factory

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/how-to-assess-your-synapse-pipelines-for-upgrade)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to assess which Azure Synapse Analytics pipelines are ready to upgrade to Fabric Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-assess-your-synapse-pipelines-for-upgrade](https://learn.microsoft.com/en-us/azure/data-factory/how-to-assess-your-synapse-pipelines-for-upgrade); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the built-in upgrade assessment to quickly check Azure Synapse Analytics pipeline readiness and identify activity compatibility issues before upgrading to Fabric.

In [Azure Synapse Analytics](https://web.azuresynapse.net), open the pipelines you'd like to assess for migration. In the Integrate hub, select **Migrate to Fabric (Preview)** > **Get started (preview)**

![Screenshot showing how to run the Azure Synapse Analytics migration assessment.](<../_media/start_synapse_pipelines_migration_assess_1d4393.png>)

This opens a side pane showing a preview of the list of pipelines in your Synapse workspace with expandable list of activities within the pipeline.

![Screenshot showing Synapse Analytics migration assessment results with option to select pipelines for migration.](<../_media/view_synapse_pipelines_assessment_result_15dead.png>)

You can export both ADF and Synapse assessment results as a .csv file, which lists pipeline names, activity-level statuses, and compatibility notes.

Some results point to features that are still in progress or out of scope. Use the results to prioritize the fixes and begin migration.

## What the assessment statuses mean
You’ll see one of the four results for each pipeline (and summarized at the factory level):

| Status            | Meaning                                                 |
|-------------------|---------------------------------------------------------|
| **Ready**         | Good to go for migration                                |
| **Needs review**  | Requires changes before migration, such as global parameters |
| **Coming soon**   | Support in progress; migrate later                      |
| **Not compatible**| No equivalent in Fabric; refactor required              |

### View activity-level compatibility for each pipeline
In the assessment side pane, expand each pipeline to see:

- Activity-level status (which activities block migration).
- A summary of Ready/Needs review/Not compatible counts across pipelines.

![Screenshot showing a drill-down of the assessment details.](<../_media/detailed_assessment_drilldown_393a3f.png>)

Use this list to build your to-do plan (what to fix, what to defer, and what to replace).

### Start migration after assessment
When your assessment shows acceptable readiness:
1. Select Next to begin the  migration flow.
1. Refer to planning guides for best practices.

## FAQ

**Why do I see Coming soon?**

Answer: It means the product team is actively adding support for those items. 
If they're critical to your pipeline, plan to migrate later when support is added, redesign the affected steps, or as an alternative use the [PowerShell upgrade tool](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-pipelines-powershell-upgrade-module-for-azure-data-factory-to-fabric) for scripted migration scenarios.

**What if only one activity is Not compatible?**

Answer: You can still migrate the pipeline after you refactor or replace that activity. The assessment helps you identify exactly where to focus.

**Can I rerun the assessment after making changes?**

Answer: Yes, you can rerun anytime to validate updates.

## Related content

[Upgrade your Azure Data Factory pipelines to Fabric (preview)](<how_to_upgrade_your_azure_data_factory_pipeli/_index.md>)

[Upgrade Azure Data Factory Mapping Data Flows pipelines to Fabric (preview)](https://learn.microsoft.com/en-us/fabric/data-factory/dataflow-gen2-mapping-data-flows-transforms-upgrade)

[Upgrade your Azure Synapse Analytics pipelines to Fabric (preview)](<how_to_upgrade_your_azure_synapse_analytics_p.md>)

[Compare Azure Data Factory and Fabric Data Factory](https://learn.microsoft.com/en-us/fabric/data-factory/compare-fabric-data-factory-and-azure-data-factory)

[Migration best practices](https://learn.microsoft.com/en-us/fabric/data-factory/migration-best-practices)

[Connector parity](https://learn.microsoft.com/en-us/fabric/data-factory/connector-parity)
