---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/copy_into_transact_sql/04_FAQ"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# COPY INTO (Transact-SQL) - FAQ

[← Examples](<03_Examples.md>) · [Related content →](<05_Related_content.md>) · section 4/12 of [COPY INTO (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/12)** - Use the COPY statement in Azure Synapse Analytics and Warehouse in Microsoft Fabric to load data from Azure Storage and OneLake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### How does the performance of the COPY command compare to PolyBase?

The performance of the COPY command can be better depending on your workload.

- The warehouse can't automatically split compressed files. For the best loading performance, consider splitting your input into multiple files when loading compressed CSVs.

- The warehouse can automatically split large uncompressed CSV files for parallel loading, so you usually don't need to manually split uncompressed CSV files. In certain cases where automatic file splitting isn't feasible due to data characteristics, manually splitting large CSVs might still benefit performance.

### What is the file splitting guidance for the COPY command loading compressed CSV files?

The following table outlines the number of files you should use. When you reach the recommended number of files, you get better performance with larger files. The number of files is determined by the number of compute nodes multiplied by 60. For example, at 6000 DWU, you have 12 compute nodes, so you have 12 * 60 = 720 partitions. For a simple file splitting experience, see [How to maximize COPY load throughput with file splits](https://techcommunity.microsoft.com/blog/azuresynapseanalyticsblog/how-to-maximize-copy-load-throughput-with-file-splits/1314474).

| DWU | Number of files |
| :---: | :---: |
| 100 | 60 |
| 200 | 60 |
| 300 | 60 |
| 400 | 60 |
| 500 | 60 |
| 1,000 | 120 |
| 1,500 | 180 |
| 2,000 | 240 |
| 2,500 | 300 |
| 3,000 | 360 |
| 5,000 | 600 |
| 6,000 | 720 |
| 7,500 | 900 |
| 10,000 | 1200 |
| 15,000 | 1800 |
| 30,000 | 3600 |

### What is the file splitting guidance for the COPY command loading Parquet or ORC files?

You don't need to split Parquet and ORC files because the COPY command automatically splits files. For best performance, Parquet and ORC files in the Azure storage account should be 256 MB or larger.

### Are there any limitations on the number or size of files?

There are no limitations on the number or size of files. However, for best performance, use files that are at least 4 MB. Also, limit the count of source files to a maximum of 5,000 files for better performance.

### Are there any known issues with the COPY statement?

If you have an Azure Synapse workspace that you created before December 7, 2020, you might run into a similar error message when authenticating by using Managed Identity: `com.microsoft.sqlserver.jdbc.SQLServerException: Managed Service Identity isn't enabled on this server. Please enable Managed Service Identity and try again.`

To work around this problem, re-register the workspace's managed identity:

1. Install Azure PowerShell. See [Install PowerShell](https://learn.microsoft.com/en-us/powershell/azure/install-az-ps?toc=/azure/synapse-analytics/sql-data-warehouse/toc.json&bc=/azure/synapse-analytics/sql-data-warehouse/breadcrumb/toc.json).
1. Register your workspace's managed identity by using PowerShell: 
   ```powershell
   Connect-AzAccount
   Select-AzSubscription -SubscriptionId <subscriptionId>
   Set-AzSqlServer -ResourceGroupName your-database-server-resourceGroup -ServerName your-SQL-servername -AssignIdentity
   ```
