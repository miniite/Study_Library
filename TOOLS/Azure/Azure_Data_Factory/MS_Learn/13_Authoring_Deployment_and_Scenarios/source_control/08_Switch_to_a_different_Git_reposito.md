---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/source_control/08_Switch_to_a_different_Git_reposito"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/source-control"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Source control in Azure Data Factory - Switch to a different Git repository

[← Troubleshooting Git integration](<07_Troubleshooting_Git_integration.md>) · [overview ↑](<_index.md>) · section 8/8 of [Source control in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn how to configure source control in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/source-control](https://learn.microsoft.com/en-us/azure/data-factory/source-control); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To switch to a different Git repository, go to Git configuration page in the management hub under **Source control**. Select **Disconnect**. 

![Git icon](<../../_media/remove_repository_b73481.png>)

Enter your data factory name and select **confirm** to remove the Git repository associated with your data factory.

![Remove the association with the current Git repo](<../../_media/remove_repository_2_70577d.png>)

After you remove the association with the current repo, you can configure your Git settings to use a different repo and then import existing Data Factory resources to the new repo.

> **Important**
> Removing Git configuration from a data factory doesn't delete anything from the repository. The factory contains all published resources. You can continue to edit the factory directly against the service.

## Related content

* To learn more about monitoring and managing pipelines, see [Monitor and manage pipelines programmatically](<../../11_Monitoring_Troubleshooting_and_Cost/monitor_programmatically.md>).
* To implement continuous integration and deployment, see [Continuous integration and delivery (CI/CD) in Azure Data Factory](<../continuous_integration_delivery/_index.md>).
