---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_flow_troubleshoot_connector_format/04_Azure_Data_Lake_Storage_Gen2"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-connector-format"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot connector and format issues in mapping data flows in Azure Data Factory - Azure Data Lake Storage Gen2

[← Azure Data Lake Storage Gen1](<03_Azure_Data_Lake_Storage_Gen1.md>) · [Azure Database for PostgreSQL →](<05_Azure_Database_for_PostgreSQL.md>) · section 4/11 of [Troubleshoot connector and format issues in mapping data flows in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - Learn how to troubleshoot data flow problems related to connector and format in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-connector-format](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-connector-format); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Failed with an error: "Error while reading file XXX. It's possible the underlying files have been updated."

#### Symptoms

When you use the ADLS Gen2 as a sink in the data flow (to preview data, debug/trigger run, etc.) and the partition setting in **Optimize** tab in the **Sink** stage isn't default, you might find the job fails with the following error message:

`Job failed due to reason: Error while reading file abfss:REDACTED_LOCAL_PART@prod.dfs.core.windows.net/import/data/e3342084-930c-4f08-9975-558a3116a1a9/part-00000-tid-7848242374008877624-aaaabbbb-0000-cccc-1111-dddd2222eeee-1-1-c000.csv. It is possible the underlying files have been updated. You can explicitly invalidate the cache in Spark by running 'REFRESH TABLE tableName' command in SQL or by recreating the Dataset/DataFrame involved.`

#### Cause

1. You don't assign a proper permission to your MI/SP authentication.
1. You might have a customized job to handle files that you don't want, which will affect the data flow's middle output.

#### Recommendation
1. Check if your linked service has the R/W/E permission for Gen2. If you use the MI auth/SP authentication, at least grant the Storage Blob Data Contributor role in the Access control (IAM).
1. Confirm if you have specific jobs that move/delete files to other place whose name doesn't match your rule. Because data flows write down partition files into the target folder firstly and then do the merge and rename operations, the middle file's name might not match your rule.
