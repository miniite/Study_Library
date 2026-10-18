---
id: "TOOLS/Databricks/MS_Learn/23_Developers/azure_devops/06_Step_4_Run_the_build_and_release_p"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/azure-devops"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Continuous integration and delivery on Azure Databricks using Azure DevOps - Step 4: Run the build and release pipelines

[← Step 3: Define the release pipeline](<05_Step_3_Define_the_release_pipeline.md>) · [overview ↑](<_index.md>) · section 6/6 of [Continuous integration and delivery on Azure Databricks using Azure DevOps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to use Azure DevOps to enable CI/CD for Azure Databricks projects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/azure-devops](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/azure-devops); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you run the pipelines manually. To learn how to run the pipelines automatically, see [Specify events that trigger pipelines](https://learn.microsoft.com/en-us/azure/devops/pipelines/build/triggers?view=azure-devops) and [Release triggers](https://learn.microsoft.com/en-us/azure/devops/pipelines/release/triggers?view=azure-devops#release-triggers).

To run the build pipeline manually:

1. On the **Pipelines** menu in the sidebar, click **Pipelines**.
2. Click your build pipeline's name, and then click **Run pipeline**.
3. For **Branch/tag**, select the name of the branch in your Git repository that contains all of the source code that you added. This example assumes that this is in the `release` branch.
4. Click **Run**. The build pipeline's run page appears.
5. To see the build pipeline's progress and to view the related logs, click the spinning icon next to **Job**.
6. After the **Job** icon turns to a green check mark, proceed to run the release pipeline.

To run the release pipeline manually:

1. After the build pipeline has run successfully, on the **Pipelines** menu in the sidebar, click **Releases**.
2. Click your release pipeline's name, and then click **Create release**.
3. Click **Create**.
4. To see the release pipeline's progress, in the list of releases, click the name of the latest release.
5. In the **Stages** box, click **Stage 1**, and click **Logs**.
