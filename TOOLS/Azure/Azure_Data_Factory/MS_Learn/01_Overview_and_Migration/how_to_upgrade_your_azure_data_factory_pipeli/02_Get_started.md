---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration/how_to_upgrade_your_azure_data_factory_pipeli/02_Get_started"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-upgrade-your-azure-data-factory-pipelines-to-fabric-data-factory"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade to Fabric Data Factory - Get started

[← Why upgrade to Fabric Data Factory](<01_Why_upgrade_to_Fabric_Data_Factory.md>) · [What to expect →](<03_What_to_expect.md>) · section 2/6 of [Upgrade to Fabric Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Upgrade your Azure Data Factory to Fabric at your own pace. Explore the benefits and get started with View in Fabric (Preview).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-upgrade-your-azure-data-factory-pipelines-to-fabric-data-factory](https://learn.microsoft.com/en-us/azure/data-factory/how-to-upgrade-your-azure-data-factory-pipelines-to-fabric-data-factory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You need an existing Azure Data Factory instance with pipelines. The fastest way to start is to select **View in Fabric (Preview)**. In one click, it brings your existing factory into Fabric so you can explore it—no project plan and no commitment.

### Step 1: Select View in Fabric (Preview)

In your [Azure Data Factory](https://adf.azure.com) authoring canvas, select **View in Fabric (Preview)**.

![Screenshot showing the View in Fabric (Preview) entry point in Azure Data Factory.](<../../_media/view_in_fabric_e5d534.png>)

The first time you select **View in Fabric (Preview)**, an onboarding panel opens and
explains what you can do with Data Factory in Fabric. Select the checkbox to
agree to the terms and conditions, and then select **Try Fabric Data Factory**
to continue.

![Screenshot showing the Fabric onboarding panel with the terms and conditions checkbox and Try Fabric Data Factory button.](<../../_media/fabric_terms_and_conditions_for_privacy_547313.png>)

You're then guided through the factory setup in Fabric:

1. **Verify your Fabric license.** If you don't have a Fabric license, you're
   prompted to sign up for a free license.

   ![Screenshot showing the Fabric sign-up page.](<../../_media/fabric_signup_76e057.png>)

1. **Select a Fabric capacity.** Choose a capacity, such as a Trial capacity.

   > **Note**
   > Viewing your data factory in Fabric doesn't consume any capacity. Capacity
   > is only consumed when you upgrade to Fabric-native capabilities or create
   > new Fabric artifacts in the workspace.

1. **Set up the Fabric workspace.** Fabric creates a new workspace for your
   Azure Data Factory artifacts with the same name as your data factory, or
   reuses the existing workspace if one was created previously.

1. **Set up the Azure Data Factory item.** Your data factory is surfaced in
   Fabric as an Azure Data Factory item in the workspace.

1. **Share Fabric workspace access (optional).** You can add directly assigned
   Azure Data Factory users and groups as Fabric workspace viewers. Existing
   Fabric roles are kept. Later ADF role changes aren't synchronized, and
   access isn't automatically removed. To skip and continue, select **Continue
   without adding access**. You can manage workspace access later in Fabric.

![Screenshot showing the Setting up your factory in Fabric panel with the license, capacity, workspace, Azure Data Factory item, and share access steps.](<../../_media/setup_factory_panel_da7efa.png>)

After setup completes, a short orientation walks you through Data Factory in Fabric the first time you arrive.

![Screenshot showing the first onboarding screen for Data Factory in Fabric.](<../../_media/onboarding_your_existing_data_factory_in_d242e7.png>)

![Screenshot showing the second onboarding screen for Data Factory in Fabric.](<../../_media/onboarding_foundations_remain_the_same_5f762f.png>)

![Screenshot showing the third onboarding screen for Data Factory in Fabric.](<../../_media/onboarding_what_is_better_in_fabric_2eea3e.png>)

That's it—you can now edit, manage, monitor, and run pipelines from within Fabric, just as you do in Azure Data Factory. Nothing is upgraded, and pipeline execution and billing remain in Azure Data Factory.

![Screenshot showing the Azure Data Factory in its new Fabric workspace.](<../../_media/fabric_view_09f34b.png>)

### Step 2: Review readiness

Select **Assess and Upgrade** to open your readiness assessment.

![Screenshot showing the Assess and Upgrade button in Fabric.](<../../_media/assess_and_upgrade_29d2ab.png>)

This tool evaluates your Azure Data Factory estate and shows how ready it is to move to Fabric-native capabilities. It's **read-only and informational**—running it changes nothing and doesn't start an upgrade. You can also download your assessment report.

Key things to know:

- **It covers your whole estate automatically.** The assessment gives an aggregate view of all your pipelines, computed from your existing Azure Data Factory metadata.
- **It's available on demand** from your factory in Fabric, so you can check your status whenever you want.
- **It categorizes your pipelines** so you know what to do next:

  - **Ready**: Can move to Fabric-native today (for example, copy activities and basic orchestration).
  - **Review**: Needs manual adjustments before upgrade (for example, converting Synapse notebooks or Spark Job Definitions (SJDs) to Fabric-native assets), or includes capabilities that aren't fully supported yet. See [Known limitations](#known-limitations).

If the assessment indicates that you're ready to upgrade, the next step is to select the pipelines you want to upgrade.

![Screenshot showing the readiness assessment results in Fabric with Select pipelines and Review connections options.](<../../_media/readiness_assessment_1517a6.png>)

### Step 3: Map connections and start upgrade

Next, select **Review connections** to map your Azure Data Factory linked
services to Fabric connections. Many connections are created for you
automatically—see [Connections created automatically during upgrade](#connections-created-automatically-during-upgrade).

![Screenshot showing the mapping of linked services to Fabric connections.](<../../_media/map_connections_16bce2.png>)

![Screenshot showing the expanded view of connection mapping.](<../../_media/map_connections_expanded_view_29a5ad.png>)

When you're ready, select **Start upgrade (Preview)** to upgrade your pipelines to Fabric native pipelines.

Selected pipelines upgrade into a folder prefixed with the source factory name, so you can easily identify them and they don't collide with existing items. A confirmation message appears when the upgrade finishes.

![Screenshot showing the results after upgrading pipelines to Fabric Data Factory.](<../../_media/upgrade_results_aaae6b.png>)

For more detail on what happens behind the scenes, see [What to expect](#what-to-expect).
