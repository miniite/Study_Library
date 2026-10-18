---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/data_virtualization"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use the External Table Wizard with ODBC data sources

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization)

<!-- explainer:start -->
> **From Microsoft Learn** - This page details the steps for using the Create External Table wizard for ODBC Data sources
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

One of the key scenarios for SQL Server 2019 is the ability to virtualize data. This process allows the data to stay in its original location. You can *virtualize* the data in a SQL Server instance so that it can be queried there like any other table in SQL Server. This process minimizes the need for ETL processes. This process is possible with the use of PolyBase connectors. For more information on data virtualization, see [Get started with PolyBase](<overview/_index.md>).

This video provides an introduction into data virtualization:

> [!VIDEO https://channel9.msdn.com/Shows/Data-Exposed/Introducing-Data-Virtualization/player?WT.mc_id=dataexposed-c9-niner]

## Start the External Table wizard

Connect to the master instance by using the IP address/port number of the **sql-server-master** endpoint obtained by using [**azdata cluster endpoints list**](https://learn.microsoft.com/en-us/sql/big-data-cluster/deployment-guidance#endpoints) command. Expand your **Databases** node in the Object Explorer. Then select one of the databases where you want to virtualize the data from an existing SQL Server instance. Right-click the database, and select **Create External Table** to start the Virtualize Data wizard. You also can start the Virtualize Data wizard from the command palette. Use Ctrl+Shift+P in Windows, or use Cmd+Shift+P with a Mac.

![Virtualize Data wizard](<../../_media/virtualize_data_wizard_e6d832.png>)
## Select a data source

If you started the wizard from one of the databases, the destination dropdown list fills automatically. You also have the option to enter or change the destination database on this page. The external data source types supported by the wizard are SQL Server, Oracle, MongoDB, and Teradata.

> **Note**
>SQL Server is highlighted by default.

![Select a data source](<../../_media/select_data_source_04d3e3.png>)

Select **Next** to proceed.

## Create a database master key

In this step, you create a database master key. Creating a master key is required. A master key secures the credentials used by an external data source. Choose a strong password for your master key. Also, back up the master key by using **BACKUP MASTER KEY**. Store the backup in a secure off-site location.

![Create a database master key](<../../_media/virtualize_data_master_key_3f7a7c.png>)

> **Important**
> If you already have a database master key, this step will be automatically bypassed.

## Enter external data source credentials

In this step, enter your external data source and the credential details to create an external data source object. The credentials are used for the database object to connect to the data source. Enter a name for the external data source. An example is Test. Provide the external data source SQL Server connection details. Enter the **Server name** and the **Database name** where you want your external data source created.

The next step is to configure a credential. Enter a name for the credential. This name is the database scoped credential that's used to securely store the sign-in information for the external data source you create. An example is `TestCred`. Enter a username and password to connect to the data source.

![Screenshot showing Step 3 - Create a connection to your Data Source.](<../../_media/data_source_credentials_04cc13.png>)

## External data table mapping

On the next page, select the tables for which you want to create external views. When you select parent databases, the child tables are included, too. After you select tables, a mapping table appears on the right. Here, you can make changes to types. You also can change the name of the selected external table itself.

![Screenshot showing Step 4 - Map your data source objects to your external table.](<../../_media/data_table_map_3d9be8.png>)

> **Note**
>To change the mapping view, double-click another selected table.

> **Important**
>The photo type isn't supported by the External Table tool. If you create an external view with a photo type in it, an error appears after the table is created. The table is still created though.

## Summary

This step shows a summary of your selections. It provides the name of the database scoped credential and the external data source objects created in the destination database. Select **Generate script** to script out in T-SQL the syntax that's used to create the external data source. Select **Create** to create the external data source object.

![Summary screen](<../../_media/virtualize_data_summary_f2f6ac.png>)

If you select **Create**, you see the external data source object created in the destination database.

![External data sources](<../../_media/external_data_sources_cc3e3d.png>)

If you select **Generate script**, you see the T-SQL query that's generated to create the external data source object.

![Generate script](<../../_media/generated_script_36980f.png>)

> **Note**
> **Generate script** should be visible only on the last page of the wizard. Currently, it shows on all pages.

## Related content

- [Introducing SQL Server Big Data Clusters](https://learn.microsoft.com/en-us/previous-versions/sql/big-data-cluster/big-data-cluster-overview)
