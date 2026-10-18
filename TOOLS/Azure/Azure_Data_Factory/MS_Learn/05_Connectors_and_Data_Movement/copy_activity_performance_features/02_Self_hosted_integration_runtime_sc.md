---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_activity_performance_features/02_Self_hosted_integration_runtime_sc"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-features"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy activity performance optimization features - Self-hosted integration runtime scalability

[← Configuring performance features with UI + Data Integration Units](<01_Configuring_performance_features_w.md>) · [Parallel copy →](<03_Parallel_copy.md>) · section 2/4 of [Copy activity performance optimization features](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn about the key features that help you optimize the copy activity performance in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-features](https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you would like to achieve higher throughput, you can either scale up or scale out the Self-hosted IR:

- If the CPU and available memory on the Self-hosted IR node are not fully utilized, but the execution of concurrent jobs is reaching the limit, you should scale up by increasing the number of concurrent jobs that can run on a node.  See [here](<../../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/07_High_availability_and_scalability.md#scale-up>) for instructions.
- If on the other hand, the CPU is high on the Self-hosted IR node or available memory is low, you can add a new node to help scale out the load across the multiple nodes.  See [here](<../../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/07_High_availability_and_scalability.md#high-availability-and-scalability>) for instructions.

Note in the following scenarios, single copy activity execution can leverage multiple Self-hosted IR nodes:

- Copy data from file-based stores, depending on the number and size of the files.
- Copy data from partition-option-enabled data store (including [Azure SQL Database](<../connector_azure_sql_database/05_Copy_activity_properties.md#azure-sql-database-as-the-source>), [Azure SQL Managed Instance](<../connector_azure_sql_managed_instance/06_Copy_activity_properties.md#sql-managed-instance-as-a-source>), [Azure Synapse Analytics](<../connector_azure_sql_data_warehouse/06_Copy_Activity_properties.md#azure-synapse-analytics-as-the-source>), [Oracle](<../connector_oracle/06_Copy_activity_properties.md#oracle-as-source>), [Netezza](<../connector_netezza/06_Copy_Activity_properties.md#netezza-as-source>), [SAP HANA](<../connector_sap_hana/05_Copy_activity_properties.md#sap-hana-as-source>), [SAP Open Hub](<../connector_sap_business_warehouse_open_hub/08_Copy_activity_properties.md#sap-bw-open-hub-as-source>), [SAP Table](<../connector_sap_table/06_Copy_activity_properties.md#sap-table-as-source>), [SQL Server](<../connector_sql_server/06_Copy_activity_properties.md#sql-server-as-a-source>), and [Teradata](<../connector_teradata/06_Copy_activity_properties.md#teradata-as-source>)), depending on the number of data partitions.
