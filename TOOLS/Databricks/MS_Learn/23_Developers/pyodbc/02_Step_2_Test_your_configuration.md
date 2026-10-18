---
id: "TOOLS/Databricks/MS_Learn/23_Developers/pyodbc/02_Step_2_Test_your_configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/pyodbc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Python and pyodbc to Azure Databricks - Step 2: Test your configuration

[← Requirements + Step 1: Download, install, and configure software](<01_Requirements_Step_1_Download_insta.md>) · [Using a DSN-less connection →](<03_Using_a_DSN_less_connection.md>) · section 2/4 of [Connect Python and pyodbc to Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to connect to data in Azure Databricks from your local Python code by using the pyodbc open source module.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/pyodbc](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/pyodbc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you write and run Python code to use your Azure Databricks cluster or Databricks SQL warehouse to query the `trips` table in the `samples` catalog's `nyctrips` schema and display the results.

1. Create a file named `pyodbc-demo.py` with the following content. Replace `<dsn-name>` with the name of the ODBC DSN that you created earlier, save the file, and then run the file with your Python interpreter.

   ```python
   import pyodbc

   # Connect to the Databricks cluster by using the
   # Data Source Name (DSN) that you created earlier.
   conn = pyodbc.connect("DSN=<dsn-name>", autocommit=True)

   # Run a SQL query by using the preceding connection.
   cursor = conn.cursor()
   cursor.execute(f"SELECT * FROM samples.nyctaxi.trips")

   # Print the rows retrieved from the query.
   for row in cursor.fetchall():
     print(row)
   ```
2. To speed up running the code, [start the cluster](<../../18_Compute/clusters_manage/_index.md>) that corresponds to the `HTTPPath` setting in your DSN.
3. Run the `pyodbc-demo.py` file with your Python interpreter. Information about the table's rows are displayed.

## Next steps

- To run the Python test code against a different cluster or SQL warehouse, create a different DSN and change `<dsn-name>` to the DSN's name.
- To run the Python test code with a different SQL query, change the `execute` command string.
