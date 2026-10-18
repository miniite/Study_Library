---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/database_objects_e3b4c9/05_View_table_contents_and_details"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/discover/database-objects"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Explore database objects - View table contents and details

[← Explore tables and views](<04_Explore_tables_and_views.md>) · [overview ↑](<_index.md>) · section 5/5 of [Explore database objects](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to explore database objects like catalogs, schemas, tables, and views with Catalog Explorer and SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/discover/database-objects](https://learn.microsoft.com/en-us/azure/databricks/discover/database-objects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can view most table details with either Catalog Explorer or SQL. Some details are only available in the Catalog Explorer UI.

Select a table in Catalog Explorer to explore table details.

### Explore table columns

Note

Users with only the `BROWSE` privilege on an object cannot explore table columns using the `SHOW COLUMNS` SQL command.

#### SQL

Run the following command to view table columns.

```sql
SHOW COLUMNS IN table_name
```

See [SHOW COLUMNS](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-columns).

#### Catalog Explorer

Select the **Columns** tab to view table columns.

### View sample data

#### SQL

Run the following command to view 1000 records from a table.

```sql
SELECT * FROM table_name LIMIT 1000;
```

See [Query data](<../query/_index.md>).

#### Catalog Explorer

Select the **Sample Data** tab to view sample data. You must have access to active compute to sample data.

### Explore table data using an LLM

You can ask natural language questions about your data using Sample Data Explorer in Catalog Explorer.

For any dataset, click the **Sample Data** tab and ask a question about the data. Genie generates SQL using table metadata and row-level sample data as context. After the query is generated, you can validate and run it against the underlying table. You can also enable auto-run to execute generated SQL automatically each time. You must have access to an active compute resource and [Partner-powered AI features](<../../11_Genie/partner_powered.md>) enabled.

![Explore data using an LLM.](<../../_media/llm_sample_data_1af05a_665458.png>)

For more information, see [Explore sample data with Genie Code](<../../11_Genie/sample_data_explorer.md>).

### See table details

Note

Users with only the `BROWSE` privilege on an object cannot view table details using the `DESCRIBE TABLE` SQL command.

#### SQL

Run the following command to describe a table.

```sql
DESCRIBE TABLE table_name
```

Run the following command to display table properties for a table.

```sql
SHOW TBLPROPERTIES table_name
```

See [DESCRIBE TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-table) and [SHOW TBLPROPERTIES](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-tblproperties).

#### Catalog Explorer

Select the **Details** tab to review table details, including table properties.

### View table history

Table history is available for Delta tables. All Unity Catalog managed tables are Delta tables.

#### SQL

Run the following command to review table history.

```sql
DESCRIBE HISTORY table_name
```

See [DESCRIBE HISTORY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-describe-history).

#### Catalog Explorer

Select the **History** tab to review table history.

### View frequent queries and users

If the table is registered in Unity Catalog, you can view the most frequent queries made on the table and users who accessed the table in the past 30 days using Catalog Explorer. See [View table insights and popularity](<../table_insights.md>).

## View primary key and foreign key relationships

For tables with foreign keys defined, click **View relationships** ![View relationships button](<../../_media/pk_fk_view_relationships_172e78_49bc99.svg>) at the top-right of the **Columns** tab. The Entity Relationship Diagram (ERD) opens. The ERD displays the primary key and foreign key relationships between tables in a graph, providing a clear and intuitive representation of how data entities connect.

![Entity relationship diagram](<../../_media/ce_erd_c194d6_cb3ff5.png>)

For more information about primary key and foreign key constraints, see [Constraints on Azure Databricks](<../../21_Tables/constraints.md>). For more information about entity relationship diagrams, see [View the Entity Relationship Diagram](<../entity_relationship_diagram.md>).
