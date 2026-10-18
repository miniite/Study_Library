---
id: "TOOLS/Databricks/MS_Learn/23_Developers/datagrip"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/datagrip"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# DataGrip integration with Azure Databricks

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/datagrip)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use DataGrip with Azure Databricks. DataGrip is an integrated development environment (IDE) from JetBrains for database developers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/datagrip](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/datagrip); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This article covers DataGrip, which is developed by a third party. To contact the provider, see [DataGrip Support](https://intellij-support.jetbrains.com/hc/en-us/?datagrip).

[DataGrip](https://www.jetbrains.com/datagrip/) is an integrated development environment (IDE) for database developers that provides a query console, schema navigation, explain plans, smart code completion, real-time analysis and quick fixes, refactorings, version control integration, and other features.

This article describes how to use your local development machine to install, configure, and use DataGrip to work with databases in Azure Databricks.

Note

This article was tested with macOS, [Databricks JDBC Driver](https://databricks.com/spark/jdbc-drivers-download) version 2.6.36, and [DataGrip](https://www.jetbrains.com/datagrip/download) version 2023.3.1.

## Requirements

Before you install DataGrip, your local development machine must meet the following requirements:

- A Linux, macOS, or Windows operating system.
- Download the [Databricks JDBC Driver](https://databricks.com/spark/jdbc-drivers-download) onto your local development machine, extracting the `DatabricksJDBC42.jar` file from the downloaded `DatabricksJDBC42-<version>.zip` file.
- An Azure Databricks [cluster](<../18_Compute/configure/_index.md>) or [SQL warehouse](<../18_Compute/sql_warehouse.md>) to connect with DataGrip.

## Step 1: Install DataGrip

Download and install [DataGrip](https://www.jetbrains.com/datagrip/download).

- **Linux**: Download the `.zip` file, extract its contents, and then follow the instructions in the `Install-Linux-tar.txt` file.
- **macOS**: Download and run the `.dmg` file.
- **Windows**: Download and run the `.exe` file.

For more information, see [Install DataGrip](https://www.jetbrains.com/help/datagrip/installation-guide.html) on the DataGrip website.

## Step 2: Configure the Databricks JDBC Driver for DataGrip

Set up DataGrip with information about the Databricks JDBC Driver that you downloaded earlier.

1. Start DataGrip.
2. Click **File > Data Sources**.
3. In the **Data Sources and Drivers** dialog box, click the **Drivers** tab.
4. Click the **+** (**Driver**) button to add a driver.
5. For **Name**, enter `Databricks`.
6. On the **General** tab, in the **Driver Files** list, click the **+** (**Add**) button.
7. Click **Custom JARs**.
8. Browse to and select the `DatabricksJDBC42.jar` file that you extracted earlier, and then click **Open**.
9. For **Class**, select `com.databricks.client.jdbc.Driver`.
10. Click **OK**.

## Step 3: Connect DataGrip to your Azure Databricks databases

1. In DataGrip, click **File > Data Sources**.
2. On the **Data Sources** tab, click the **+** (**Add**) button.
3. Select the **Databricks** driver that you added in the preceding step.
4. On the **General** tab, for **URL**, enter the value of the **JDBC URL** field for your Azure Databricks resource. For the **JDBC URL** field syntax, see [Authentication settings for the Databricks JDBC Driver (Simba)](<authentication_0641b1/_index.md>).

   Note

   The `ConnCatalog` [driver capability setting](<capability_6cf116.md#catalog-schema>) must be specified on the JDBC URL, otherwise schemas cannot be identified.
5. Click **Test Connection**.

   Tip

   You should start your resource before testing your connection. Otherwise the test might take several minutes to complete while the resource starts.
6. If the connection succeeds, on the **Schemas** tab, check the boxes for the schemas that you want to be able to access, for example **All schemas**.
7. Click **OK**.

Repeat the instructions in this step for each resource that you want DataGrip to access.

## Step 4: Use DataGrip to browse tables

Use DataGrip to access tables in your Azure Databricks workspace.

1. In DataGrip, in the **Database** window, expand your resource node, expand the schema you want to browse, and then expand **tables**.
2. Double-click a table. The first set of rows from the table are displayed.

Repeat the instructions in this step to access additional tables.

To access tables in other schemas, in the **Database** window's toolbar, click the **Data Source Properties** icon. In the **Data Sources and Drivers** dialog box, on the **Schemas** tab, check the box for each additional schema you want to access, and then click **OK**.

## Step 5: Use DataGrip to run SQL statements

Use DataGrip to load the sample `trips` table from the `samples` catalog's `nyctaxi` schema.

1. In DataGrip, click **File > New > SQL File**.
2. Enter a name for the file, for example `select_trips`.
3. In the `select_trips.sql` file tab, enter the following SQL statement:

   ```sql
   SELECT * FROM samples.nyctaxi.trips;
   ```
4. Select the `SELECT` statement.
5. On the file tab's toolbar, click the **Execute** icon.

## Next steps

- Learn more about the [Query console](https://www.jetbrains.com/help/datagrip/query-consoles.html) in DataGrip.
- Learn about the [Data editor](https://www.jetbrains.com/help/datagrip/table-editor.html) in DataGrip.
- Learn more about the various [tool windows](https://www.jetbrains.com/help/datagrip/tool-windows-reference.html) in DataGrip.
- Learn how to [search in DataGrip](https://www.jetbrains.com/help/datagrip/how-to-find-things-in-datagrip.html).
- Learn how to [export data in DataGrip](https://www.jetbrains.com/help/datagrip/export-data-in-ide.html).
- Learn how to [find and replace text using regular expressions](https://www.jetbrains.com/help/datagrip/tutorial-finding-and-replacing-text-using-regular-expressions.html) in DataGrip.

## Additional resources

- [DataGrip documentation](https://www.jetbrains.com/help/datagrip)
- [DataGrip Support](https://intellij-support.jetbrains.com/hc/en-us/?datagrip)
