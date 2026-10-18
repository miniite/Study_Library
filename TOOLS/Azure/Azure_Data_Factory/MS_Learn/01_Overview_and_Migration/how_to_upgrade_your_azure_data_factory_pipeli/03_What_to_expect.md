---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration/how_to_upgrade_your_azure_data_factory_pipeli/03_What_to_expect"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-upgrade-your-azure-data-factory-pipelines-to-fabric-data-factory"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade to Fabric Data Factory - What to expect

[← Get started](<02_Get_started.md>) · [Known limitations →](<04_Known_limitations.md>) · section 3/6 of [Upgrade to Fabric Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Upgrade your Azure Data Factory to Fabric at your own pace. Explore the benefits and get started with View in Fabric (Preview).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-upgrade-your-azure-data-factory-pipelines-to-fabric-data-factory](https://learn.microsoft.com/en-us/azure/data-factory/how-to-upgrade-your-azure-data-factory-pipelines-to-fabric-data-factory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section explains what happens behind the scenes and how to validate your results. You don't need it to get started—it's here when you want the detail.

### Viewing your factory in Fabric

- Fabric creates a new workspace with the same name as your Azure Data Factory and assigns it to the capacity you choose.
- You can add existing Azure Data Factory users as **Viewer** members of the new workspace during setup. If you skip this step, no workspace access is added. A Fabric workspace Admin with write permission on the data factory can add access later by using **Share workspace access** in the management hub under ADF in Microsoft Fabric.
- **You get a full view of your estate.** Pipelines, linked services, triggers, and integration runtime configurations surface through live references to your Azure Data Factory, and you can monitor recent pipeline run history—status, duration, and errors—directly in Fabric.
- **Nothing changes in Azure Data Factory.** Authoring, execution, permissions, and billing all continue in Azure Data Factory exactly as before.

### Connections created automatically during upgrade

The experience automatically creates connections for authentication methods it can safely and reliably map from Azure Data Factory to Fabric's managed identity and security model, without requiring customer-managed infrastructure or network configuration.

| Connector | Azure Data Factory authentication | Fabric authentication |
| --- | --- | --- |
| Azure Blob Storage | Account key; Shared access signature (SAS); Service principal; System-assigned managed identity | Account key; Shared access signature (SAS); Service principal; Workspace identity (system-assigned managed identity) |
| Azure Data Lake Storage Gen2 | Account key; Shared access signature (SAS); Service principal; System-assigned managed identity | Account key; Shared access signature (SAS); Service principal; Workspace identity (system-assigned managed identity) |
| SQL Server | SQL authentication; Service principal; System-assigned managed identity | Basic authentication; Service principal; Workspace identity (system-assigned managed identity) |
| Azure SQL Database | SQL authentication; Service principal; System-assigned managed identity | Basic authentication; Service principal; Workspace identity (system-assigned managed identity) |
| Azure Data Explorer (Kusto) | Service principal; System-assigned managed identity | Service principal; Workspace identity (system-assigned managed identity) |
| Azure Cosmos DB for NoSQL | Account key | Account key |
| Azure Cosmos DB for MongoDB | Basic authentication | Basic authentication |
| Azure SQL Managed Instance | Account key; Service principal | Basic authentication; Service principal |
| Azure Database for PostgreSQL | Basic authentication | Basic authentication |
| Azure Database for MySQL | Basic authentication | Basic authentication |
| MySQL | Basic authentication | Basic authentication |
| PostgreSQL | Basic authentication | Basic authentication |

For other connections, either select an existing Fabric connection or [create a new one](https://learn.microsoft.com/en-us/fabric/data-factory/data-source-management) from workspace settings. Then begin your upgrade by selecting **Start upgrade (Preview)**.

> **Note**
> If you don't map any connections, pipelines still upgrade, but activities that depend on unmapped connections are deactivated. Configure the required Fabric connections and re-enable those activities before you run the pipelines.

### Upgrade behavior

- Pipelines upgrade into a Fabric workspace with the same name as your Azure Data Factory.
- Pipeline names must be unique within a workspace.
- If a pipeline with the same name already exists in the workspace, the upgrade tool skips that pipeline.
- To keep names unique, upgraded pipelines use the format `<Source factory or workspace name>_<Pipeline name>`.
- You can view your existing factory structure in Fabric before upgrade.

### After you upgrade

After upgrade, complete the following tasks:

1. Validate all connections and credentials.
1. Re-enable and configure triggers, which are disabled by default.
1. Run end-to-end tests to confirm pipeline behavior.
1. Validate in a nonproduction environment before you upgrade production workloads.
