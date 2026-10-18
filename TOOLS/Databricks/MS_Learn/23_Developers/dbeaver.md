---
id: "TOOLS/Databricks/MS_Learn/23_Developers/dbeaver"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/dbeaver"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# DBeaver integration with Azure Databricks

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/dbeaver)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use DBeaver with Azure Databricks. DBeaver is an open-source database tool for developers and database administrators.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/dbeaver](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/dbeaver); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This article covers DBeaver, which is developed by a third party. To contact the provider, see the [issues](https://github.com/dbeaver/dbeaver/issues) page of the [dbeaver/dbeaver](https://github.com/dbeaver/dbeaver) repository on GitHub.

[DBeaver](https://dbeaver.io/) is a local, multi-platform database tool for developers, database administrators, data analysts, data engineers, and others who need to work with databases. DBeaver supports Azure Databricks as well as other popular databases.

This article describes how to use your local development machine to install, configure, and use the free, open source DBeaver Community Edition (CE) to work with databases in Azure Databricks.

Note

This article was tested with macOS, [Databricks JDBC Driver](https://databricks.com/spark/jdbc-drivers-download) version 2.6.36, and [DBeaver CE](https://dbeaver.io/download/) version 23.3.0.

## Requirements

Before you install DBeaver, your local development machine must meet the following requirements:

- A Linux 64-bit, macOS, or Windows 64-bit operating system. (Linux 32-bit is supported but not recommended.)
- The [Databricks JDBC Driver](https://databricks.com/spark/jdbc-drivers-archive) onto your local development machine, extracting the `DatabricksJDBC42.jar` file from the downloaded `DatabricksJDBC42-<version>.zip` file.

You must also have an Azure Databricks [cluster](<../18_Compute/configure/_index.md>) or [SQL warehouse](<../18_Compute/sql_warehouse.md>) to connect with DBeaver.

## Step 1: Install DBeaver

Download and install [DBeaver CE](https://dbeaver.io/download/) as follows:

- **Linux**: Download and run one of the Linux installers from the [Download](https://dbeaver.io/download/) page on the DBeaver website. `snap` and `flatpak` installation options are provided on this page as well.
- **macOS**: Use [Homebrew](https://brew.sh/) to run `brew install --cask dbeaver-community`, or use [MacPorts](https://www.macports.org/) to run `sudo port install dbeaver-community`. A macOS installer is also available from the [Download](https://dbeaver.io/download/) page on the DBeaver website.
- **Windows**: Use [Chocolatey](https://chocolatey.org/) to run `choco install dbeaver`. A Windows installer is also available from the [Download](https://dbeaver.io/download/) page on the DBeaver website.

## Step 2: Configure the Azure Databricks JDBC Driver for DBeaver

Set up DBeaver with information about the Databricks JDBC Driver that you downloaded earlier.

1. Start DBeaver.
2. If you are prompted to create a new database, click **No**.
3. If you are prompted to connect to or select a database, click **Cancel**.
4. Click **Database > Driver Manager**.
5. In the **Driver Manager** dialog box, click **New**.
6. In the **Create new driver** dialog box, click the **Libraries** tab.
7. Click **Add File**.
8. Navigate to the folder to which you extracted the Azure Databricks JDBC Driver.
9. Navigate one level lower to find the `.jar` file.
10. Highlight the `.jar` file and click **Open**.
11. On the **Settings** tab, for **Driver Name**, enter `Databricks`.
12. On the **Settings** tab, for **Class Name**, enter `com.databricks.client.jdbc.Driver`.
13. Click **OK**.
14. In the **Driver Manager** dialog box, click **Close**.

## Step 3: Connect DBeaver to your Azure Databricks databases

Use DBeaver to connect to the cluster or SQL warehouse to access the databases in your Azure Databricks workspace.

1. In DBeaver, click **Database > New Database Connection**.
2. In the **Connect to a database** dialog box, on the **All** tab, click **Databricks**, and then click **Next**.
3. Click the **Main** tab and enter a value in the **JDBC URL** field for your Azure Databricks resource. For the **JDBC URL** field syntax, see [Authentication settings for the Databricks JDBC Driver (Simba)](<authentication_0641b1/_index.md>).
4. Click **Test Connection**.

   Tip

   You should start your Azure Databricks resource before testing your connection. Otherwise the test might take several minutes to complete while the resource starts.
5. If the connection succeeds, in the **Connection Test** dialog box, click **OK**.
6. In the **Connect to a database** dialog box, click **Finish**.

In the **Database Navigator** window, a **Databricks** entry is displayed. To change the connection's name to make it easier to identify:

1. Right-click **Databricks**, and then click **Edit Connection**.
2. In the **Connection configuration** dialog box, click **General**.
3. For **Connection name**, replace `Databricks` with a different name for the connection.
4. Click **OK**.

Repeat the instructions in this step for each resource that you want DBeaver to access.

## Step 4: Use DBeaver to browse data objects

Use DBeaver to access data objects in your Azure Databricks workspace such as tables and table properties, views, indexes, data types, and other data object types.

1. In DBeaver, in the **Database Navigator** window, right-click the connection that you want to use.
2. If **Connect** is enabled, click it. (If **Connect** is disabled, you are already connected.)

   Tip

   You should start your resource before trying to connect to it. Otherwise the connection might take several minutes to complete while the resource starts.
3. Expand the connection that you just connected to.
4. Expand and browse available data objects. Double-click a data object to get more information about it.

Repeat the instructions in this step to access additional data objects.

## Step 5: Use DBeaver to run SQL statements

Use DBeaver to load the sample `trips` table from the `samples` catalog's `nyctaxi` schema.

1. In DBeaver, in the **Database Navigator** window, right-click the connection that you want to use.
2. If **Connect** is enabled, click it. (If **Connect** is disabled, you are already connected.)

   Tip

   You should start your resource before trying to connect to it. Otherwise the connection might take several minutes to complete while the resource starts.
3. Click **SQL Editor > New SQL Script**.
4. On the **(connection-name) Script-1** tab, enter this SQL statement:

   ```sql
   SELECT * FROM samples.nyctaxi.trips;
   ```
5. Click **SQL Editor > Execute SQL script**.

## Next steps

- Use the [Database object editor](https://dbeaver.com/docs/dbeaver/Database-Object-Editor/) to work with database object properties, data, and entity relation diagrams.
- Use the [Data editor](https://dbeaver.com/docs/dbeaver/Data-Editor/) to view and edit data in a database table or view.
- Use the [SQL editor](https://dbeaver.com/docs/dbeaver/SQL-Editor/) to work with SQL scripts.
- Work with [entity relation diagrams](https://dbeaver.com/docs/dbeaver/ER-Diagrams/) (ERDs) in DBeaver.
- [Import and export data](https://dbeaver.com/docs/dbeaver/Data-transfer) into and from DBeaver.
- [Migrate data](https://dbeaver.com/docs/dbeaver/Data-migration) using DBeaver.
- [Troubleshoot JDBC driver issues](https://dbeaver.com/docs/dbeaver/JDBC-Tracing) with DBeaver.

## Additional resources

- [DBeaver documentation](https://dbeaver.com/docs/dbeaver)
- [DBeaver support](https://github.com/dbeaver/dbeaver/issues)
- [DBeaver editions](https://dbeaver.com/edition/)
- [CloudBeaver](https://github.com/dbeaver/cloudbeaver/)
