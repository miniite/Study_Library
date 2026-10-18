---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_connectivity_configuration_transact"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/polybase-connectivity-configuration-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# PolyBase connectivity configuration (Transact-SQL)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/polybase-connectivity-configuration-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - Find out how to use sp_configure to display or change global configuration settings for PolyBase Hadoop and Azure Blob Storage connectivity.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/polybase-connectivity-configuration-transact-sql](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/polybase-connectivity-configuration-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Displays or changes global configuration settings for PolyBase Hadoop and Microsoft Azure Blob Storage connectivity.

![](<../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)

## Syntax

List all of the configuration options.

```syntaxsql
sp_configure
[ ; ]
```

Configure Hadoop connectivity.

```syntaxsql
sp_configure [ @configname = ] 'hadoop connectivity' ,
             [ @configvalue = ] { 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 }
[ ; ]

RECONFIGURE
[ ; ]
```

## Arguments

#### [ @configname = ] '*option_name*'

The name of a configuration option. *option_name* is **varchar(35)**, with a default of `NULL`. If not specified, the complete list of options is returned.

#### [ @configvalue = ] '*value*'

The new configuration setting. *value* is **int**, with a default of `NULL`. The maximum value depends on the individual option.

#### '*hadoop connectivity*'

Specifies the type of Hadoop data source for all connections from PolyBase to Hadoop clusters or Azure Blob Storage. For more information, see [CREATE EXTERNAL DATA SOURCE](<create_external_data_source_transact_sql/_index.md>).

The following list contains the Hadoop connectivity settings and their corresponding supported Hadoop data sources. Only one setting can be in effect at a time.

Options 1, 4, 7, and 8 allow multiple types of external data sources to be created and used across all sessions on the server.

- Option 0: Disable Hadoop connectivity

- Option 1: Hortonworks HDP 1.3 on Windows Server

- Option 1: Azure Blob Storage (WASB[S])

- Option 2: Hortonworks HDP 1.3 on Linux

- Option 3: Cloudera CDH 4.3 on Linux

- Option 4: Hortonworks HDP 2.0 on Windows Server

- Option 4: Azure Blob Storage (WASB[S])

- Option 5: Hortonworks HDP 2.0 on Linux

- Option 6: Cloudera CDH 5.1, 5.2, 5.3, 5.4, 5.5, 5.9, 5.10, 5.11, 5.12, and 5.13 on Linux

- Option 7: Hortonworks HDP 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 3.0 on Linux

- Option 7: Hortonworks HDP 2.1, 2.2, 2.3, 2.4 on Windows Server

- Option 7: Azure Blob Storage (WASB[S])

- Option 8: <sup>1</sup> Hortonworks HDP 3.1, Cloudera CDH 6.1, 6.2, 6.3, Azure Blob Storage (WASB[S]) and Azure Data Lake Storage Gen2 (ABFS[S])

<sup>1</sup> Option 8 was introduced with SQL Server 2019 (15.x) CU 11.

By default, the Hadoop connectivity is set to `0` (disabled). You should configure the PolyBase hadoop connectivity value after installing then enabling PolyBase. For more information, see [Install PolyBase on Windows](<polybase_installation/_index.md>) and [Configure PolyBase to access external data in Hadoop](<polybase_configure_hadoop/_index.md>).

#### RECONFIGURE

Updates the run value (`run_value`) to match the configuration value (`config_value`). See [Result Sets](#ResultSets) for definitions of `run_value` and `config_value`. The new configuration value set by `sp_configure` doesn't become effective until the run value is set by the `RECONFIGURE` statement. Then, after running `RECONFIGURE`, you must stop and restart the SQL Server service.

> **Important**
> When stopping the SQL Server service, the two additional services will also automatically stop: PolyBase Engine and Data Movement Service. After restarting the SQL Server engine service, manually start these two services again, as they won't start automatically.

## Return code values

`0` (success) or `1` (failure).

<a id="ResultSets"></a>

## Result set

When executed with no parameters, `sp_configure` returns a result set with five columns.

| Column name | Data type | Description |
| --- | --- | --- |
| `name` | **nvarchar(35)** | Name of the configuration option. |
| `minimum` | **int** | Minimum value of the configuration option. |
| `maximum` | **int** | Maximum value of the configuration option. |
| `config_value` | **int** | Value that was set using `sp_configure`. |
| `run_value` | **int** | Current value in use by PolyBase. This value is set by running `RECONFIGURE`.<br /><br />The `config_value` and `run_value` are usually the same unless the value is in the process of being changed.<br />A restart might be required before this run value is accurate, if the reconfiguration is in progress. |

## Remarks

In SQL Server, after running `RECONFIGURE`, for the run value of the 'hadoop connectivity' to take effect, you need to restart SQL Server.

In Azure Synapse Analytics, after running `RECONFIGURE`, for the run value of the 'hadoop connectivity' to take effect, you need to restart the Azure Synapse Analytics region.

In SQL Server 2022 (16.x) and later versions, Hadoop is no longer supported in PolyBase.

## Limitations

`RECONFIGURE` isn't allowed in an explicit or implicit transaction.

## Permissions

All users can execute `sp_configure` with no parameters or the *@configname* parameter.

Requires `ALTER SETTINGS` server-level permission or membership in the **sysadmin** fixed server role to change a configuration value or to run `RECONFIGURE`.

## Examples

### A. List all available configuration settings

The following example shows how to list all configuration options.

```sql
EXECUTE sp_configure;
```

The result returns the option name followed by the minimum and maximum values for the option. The `config_value` is the value that PolyBase uses when reconfiguration is complete. The `run_value` is the value that is currently being used. The `config_value` and `run_value` are usually the same unless the value is in the process of being changed.

### B. List the configuration settings for one configuration name

```sql
EXECUTE sp_configure @configname = 'hadoop connectivity';
```

### C. Set Hadoop connectivity

This example sets PolyBase to option 7. This option allows PolyBase to create and use external tables on Hortonworks HDP 2.1, 2.2, and 2.3 on Linux and Windows Server, and Azure Blob Storage. For example, SQL Server could have 30 external tables, with 7 of them referencing data on Hortonworks HDP 2.1 on Linux, 4 on Hortonworks HDP 2.2 on Linux, 7 on Hortonworks HDP 2.3 on Linux, and the other 12 referencing Azure Blob Storage.

This code configures external tables to reference data on Hortonworks HDP 2.1, 2.2, and 2.3 on Linux, and Azure Blob Storage.

```sql
EXECUTE sp_configure
    @configname = 'hadoop connectivity',
    @configvalue = 7;
GO

RECONFIGURE;
GO
```

## Related content

- [PolyBase overview](<overview/_index.md>)
- [sys.sp_configure (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-configure-transact-sql)
- [CREATE EXTERNAL TABLE (Transact-SQL)](<create_external_table_transact_sql/_index.md>)
- [CREATE EXTERNAL FILE FORMAT (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-file-format-transact-sql)
- [CREATE EXTERNAL DATA SOURCE (Transact-SQL)](<create_external_data_source_transact_sql/_index.md>)
