---
id: "TOOLS/Databricks/MS_Learn/23_Developers/connect_databricks_excel_python_r"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/connect-databricks-excel-python-r"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Azure Databricks from Python or R

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/connect-databricks-excel-python-r)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Databricks ODBC driver to connect Azure Databricks using Python or R.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/connect-databricks-excel-python-r](https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/connect-databricks-excel-python-r); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this page, you learn how to use the Databricks ODBC driver to connect Azure Databricks with Python or R language. Once you establish the connection, you can access the data in Azure Databricks from the Python or R clients. You can also use the clients to further analyze the data.

## Prerequisites

- You must have an Azure Databricks workspace, a Spark cluster, and sample data associated with your cluster.
- Download the Databricks ODBC driver from [Databricks driver download page](https://databricks.com/spark/odbc-driver-download). Install the 64-bit version of the driver.
- Set up a personal access token in Databricks. For instructions, see [Token management](<auth.md>).

## Set up a DSN

A data source name (DSN) contains the information about a specific data source. An ODBC driver needs this DSN to connect to a data source. In this section, you set up a DSN that can be used with the Databricks ODBC driver to connect to Azure Databricks from clients like Python or R.

1. From the Azure Databricks workspace, navigate to the Databricks cluster.

   ![Open Databricks cluster](<../_media/open_databricks_cluster_6bd351_b66a11.png>)
2. Under the **Configuration** tab, click the **JDBC/ODBC** tab and copy the values for **Server Hostname** and **HTTP Path**. You need these values to complete the steps in this page.

   ![Get Databricks configuration](<../_media/get_databricks_jdbc_configuration_6a8de9_4e9ee9.png>)
3. On your computer, start **ODBC Data Sources** application 64-bit.

   ![Launch ODBC Data Sources app](<../_media/launch_odbc_app_4753ef_87777f.png>)
4. Under the **User DSN** tab, click **Add**. In the **Create New Data Source** dialog box, select **Databricks ODBC Driver**, and then click **Finish**.

   ![Add ODBC data source](<../_media/add_new_user_dsn_cb6439_e4c717.png>)
5. In the ODBC driver configuration dialog box, provide the following values:

   ![Configure DSN](<../_media/odbc_dsn_setup_24071e_1a24bd.png>)

   The following table provides information on the values to provide in the dialog box.

   | Field | Value |
   | --- | --- |
   | **Data Source Name** | Provide a name for the data source. |
   | **Host(s)** | Provide the value that you copied from the Databricks workspace for *Server hostname*. |
   | **Port** | Enter *443*. |
   | **Authentication** > **Mechanism** | Select *User name and password*. |
   | **User name** | Enter *token*. |
   | **Password** | Enter the token value that you copied from the Databricks workspace. |

   Perform the following additional steps in the DSN setup dialog box.

   - Click **HTTP Options**. In the dialog box that opens up, paste the value for *HTTP Path* that you copied from Databricks workspace. Click **OK**.
   - Click **SSL Options**. In the dialog box that opens up, select the **Enable SSL** check box. Click **OK**.
   - Click **Test** to test the connection to Azure Databricks. Click **OK** to save the configuration.
   - In the **ODBC Data Source Administrator** dialog box, click **OK**.

You now have your DSN set up. In the next sections, you use this DSN to connect to Azure Databricks from Python or R.

## Connect from R

Note

This section provides information on how to integrate an R Studio client running on your desktop with Azure Databricks. For instructions on how to use R Studio on the Azure Databricks cluster itself, see [R Studio Server on Azure Databricks](<hosted_rstudio_server/_index.md>).

In this section, you use an R language IDE to reference data available in Azure Databricks. Before you begin, you must have the following installed on the computer.

- An IDE for R language. This page uses RStudio for Desktop. You can install it from [R Studio download](https://www.rstudio.com/products/rstudio/download/).
- If you use RStudio for Desktop as your IDE, also install Microsoft R Client from <https://aka.ms/rclient/>.

Open RStudio and do the following steps:

1. Reference the `RODBC` package. This enables you to connect to Azure Databricks using the DSN you created earlier.
2. Establish a connection using the DSN.
3. Run a SQL query on the data in Azure Databricks. In the following snippet, *radio\_sample\_data* is a table that already exists in Azure Databricks.
4. Perform some operations on the query to verify the output.

The following code snippet performs these tasks:

```r
# reference the 'RODBC' package
require(RODBC)

# establish a connection using the DSN you created earlier
conn <- odbcConnect("<ENTER DSN NAME HERE>")

# run a SQL query using the connection you created
res <- sqlQuery(conn, "SELECT * FROM radio_sample_data")

# print out the column names in the query output
names(res)

# print out the number of rows in the query output
nrow (res)
```

## Connect from Python

In this section, you use a Python IDE (such as IDLE) to reference data available in Azure Databricks. Before you begin, complete the following prerequisites:

- Install Python from [here](https://www.python.org/downloads/). Installing Python from this link also installs IDLE.
- From a command prompt on the computer, install the `pyodbc` package. Run the following command:

  ```bash
  pip install pyodbc
  ```

Open IDLE and do the following steps:

1. Import the `pyodbc` package. This enables you to connect to Azure Databricks using the DSN you created earlier.
2. Establish a connection using the DSN you created earlier.
3. Run a SQL query using the connection you created. In the following snippet, *radio\_sample\_data* is a table that already exists in Azure Databricks.
4. Perform operations on the query to verify the output.

The following code snippet performs these tasks:

```python
# import the `pyodbc` package:
import pyodbc

# establish a connection using the DSN you created earlier
conn = pyodbc.connect("DSN=<ENTER DSN NAME HERE>", autocommit=True)

# run a SQL query using the connection you created
cursor = conn.cursor()
cursor.execute("SELECT * FROM radio_sample_data")

# print the rows retrieved by the query.
for row in cursor.fetchall():
    print(row)
```

## Next steps

- To learn about sources from where you can import data into Azure Databricks, see [Data sources for Azure Databricks](<../06_Data_guides/formats.md>).
