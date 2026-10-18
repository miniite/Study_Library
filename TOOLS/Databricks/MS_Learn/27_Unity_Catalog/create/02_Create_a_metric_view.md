---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/create/02_Create_a_metric_view"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/create"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a metric view - Create a metric view

[← Prerequisites](<01_Prerequisites.md>) · [Define a metric view in SQL or YAML →](<03_Define_a_metric_view_in_SQL_or_YAM.md>) · section 2/4 of [Create a metric view](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Create metric views in Catalog Explorer using a visual editor for fields and measures, with no SQL or YAML required.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/create](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/create); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a metric view in Catalog Explorer using one of the following methods:

- **UI editor**: on the **UI** tab, define fields and measures interactively, without writing code.
- **YAML editor**: click the `<>` button to edit the definition directly. For the syntax, see [Metric view YAML syntax reference](<../yaml_reference/_index.md>). You can also use a YAML definition in a SQL statement to create a metric view. For the complete example in both YAML and SQL, see [Define a metric view in SQL or YAML](#sql-yaml).
- **Genie Code**: open Genie Code from the ![Sparkle genie code icon.](<../../_media/sparklegeniecodeicon_28f1d3_d802db.svg>) button in the upper-right corner and describe what you want in natural language. See [Use Genie Code](#genie-code).

The following steps use the **UI** tab and the `samples.tpch.orders` table, available in every workspace, to build an example sales analytics metric view. The completed metric view matches the definition in [Define a metric view in SQL or YAML](#sql-yaml). To learn more about this dataset, see [Sample datasets](<../../06_Data_guides/databricks_datasets.md#tpch>).

### Step 1: Create the metric view and open the editor

1. Click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the workspace sidebar.
2. Use the search bar to find `samples.tpch.orders`, then click the table name.
3. Click **Create** > **Metric view**. In the **Create metric view** dialog, enter a name, select a catalog and schema destination, then click **Create**.

The editor opens on the **UI** tab. The editor adds all source columns to the **Fields** tab automatically and adds a sample `COUNT(*)` measure.

![The metric view editing interface in Catalog Explorer.](<../../_media/ui_editor_a8c952_7aafd8.png>)

### Step 2: Add a join

The example joins the `customer` table so that customer attributes are available as fields. To add the join, click the join button in the upper-right corner of the editor:

1. For the source to join, select `samples.tpch.customer` and click **Add**.
2. Enter `customer` as the **Join name**.
3. Use the drop-downs to set the join condition to `source.o_custkey = customer.c_custkey`. To add more than one join column, click **+ Join Key**. To set a condition other than equality, click **Expression** and refine the condition.
4. Under **Join Cardinality**, select **Many-to-one**. For guidance on choosing a cardinality, see [Join cardinality](<../joins/03_Join_cardinality.md#join-cardinality>).
5. Select **At most one match** under query performance. Each order matches at most one customer, so this optimization is safe and sets `at_most_one_match: true` in the YAML definition.
6. Click **Join**.
7. In the **Add fields** dialog, click **Add all columns** to dynamically import all columns from the source table. If you want to add individual columns instead, **Skip** this step. Fields from the joined object appear in the drop-down with fields from the source.

Joins combine the source table with other tables or queries. For join modeling concepts, including star and snowflake schemas, and YAML patterns, see [Work with joins](<../basic_modeling/_index.md>).

### Step 3: Define a filter

The complete [YAML definition](#yaml-definition) later on this page includes a filter that limits the metric view to orders placed after January 1, 1990.

#### Enter expressions with Builder or Custom

When you define a filter, field, or measure, you set its expression using one of two options in the **Expression** section:

- **Builder**: Select from context-aware drop-downs, and the editor composes the SQL expression for you.
- **Custom**: Enter the SQL expression directly.

The steps that follow use **Builder** for simple column filtering, transforms, and aggregations, and **Custom** for expressions that Builder can't compose, such as `CASE` statements and composed measures.

To define the filter:

1. Click ![Filter icon.](<../../_media/filtericon_1da994_2884a6.svg>) **Filter** in the upper-right corner of the metric view editor.
2. Set the filter expression:
   - In **Builder**, select the **Column** `source.o_orderdate`, the **Operator** `Greater than`, and the **Value** `1990-01-01`.
   - In **Custom**, write the SQL expression `source.o_orderdate > '1990-01-01'`.

A filter applies to all queries that reference the metric view. For filter modeling concepts and YAML patterns, see [Apply filters](<../basic_modeling/_index.md>).

### Step 4: Add fields

When you define a filter, field, or measure, you set its expression using one of two options in the **Expression** section:

- **Builder**: Select from context-aware drop-downs, and the editor composes the SQL expression for you. The available choices change based on the column type and values.
- **Custom**: Enter the SQL expression directly.

The steps that follow switch between the two options based on the complexity of each expression. Use **Builder** for simple column transforms and aggregations, and switch to **Custom** for expressions that Builder can't compose, such as `CASE` statements and composed measures.

The example defines three fields: two transformed columns from the source and one column from the joined `customer` table. Fields, also called dimensions, behave like regular table columns. A field can be a categorical column used for grouping and filtering, or an unaggregated numeric column that you can aggregate at query time. For more about modeling fields, see [Fields](<../basic_modeling/03_Fields.md#fields>).

The editor adds all source columns to the **Fields** tab automatically. To match the example, remove the columns you don't need so that only `source.o_orderdate`, `source.o_orderstatus`, and `customer.c_mktsegment` remain.

To remove a field:

1. Click the **Fields** tab.
2. Click the checkbox to the left of the field name to select the fields that you want to remove.
3. Click **Delete**.

To delete individual fields, use the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) to the right of the field name.

When you edit a field, you can also add metadata:

- **Display name**: a descriptive label.
- **Comment**: a description of the field.
- **Synonyms**: alternative names that help AI tools discover the field. See [Synonyms](<../agent_metadata/02_Synonyms.md#synonyms>).
- **Format**: custom data formatting that controls how values display. Format is only available for numeric, date, and datetime columns. See [Format specifications](<../agent_metadata/03_Format_specifications.md#format-specifications>).
- **Governed tags**: [governed tags](<../governed_tags/_index.md>) for classification and governance.

![The field editor in the metric view UI.](<../../_media/dimension_editor_56ff67_c54f00.png>)

To define each field, click its name on the **Fields** tab, build its expression, and add an optional comment. To run the transformation and view the result, click ![Play Icon](<../../_media/playicon_38fb6a_76d05f.svg>) **Preview**.

1. **Order Month**: Click **Builder**. Then, select `source.o_orderdate` and apply a month transform to produce `DATE_TRUNC('MONTH', source.o_orderdate)`. Add the comment `Month of order`.
2. **Order Status**: Click **Custom**. Then, add the comment `Status of order` and enter the following expression:

   ```sql
   CASE
     WHEN source.o_orderstatus = 'O' THEN 'Open'
     WHEN source.o_orderstatus = 'P' THEN 'Processing'
     WHEN source.o_orderstatus = 'F' THEN 'Fulfilled'
   END
   ```
3. **Market Segment**: In **Builder**, select the `customer.c_mktsegment` column from the joined `customer` table. Add the comment `Customer market segment`.

### Step 5: Add measures

The example defines three measures. Measures are aggregate expressions that produce business metrics, such as total revenue or order count. The editor adds a `COUNT(*)` measure automatically; you can edit or remove it.

When you edit a measure, you can also add a **Display name**, **Comment**, **Synonyms**, **Format**, and **Governed tags**, the same metadata available for [fields](#add-fields).

To add each measure, on the **Measures** tab click **+**, build its expression, and add an optional comment. To run the aggregation and view the result, click ![Play Icon](<../../_media/playicon_38fb6a_76d05f.svg>) **Preview**. When you add a measure, Genie suggestions appear at the top of the measure editor pane; click a suggestion to create that measure.

1. **Order Count**: In **Builder**, select the **Count** aggregation to produce `COUNT(1)`. Add the comment `Total number of orders`.
2. **Total Revenue**: In **Builder**, select `source.o_totalprice` and the **Sum** aggregation to produce `SUM(source.o_totalprice)`. Add the comment `Sum of all order prices`.
3. **Total Revenue per Customer**: In **Custom**, enter `SUM(source.o_totalprice) / COUNT(DISTINCT source.o_custkey)`. Add the comment `Average revenue per unique customer`.

![Preview a measure in the metric view UI.](<../../_media/preview_measure_175a68_ae7229.png>)

To add a window measure for time-series calculations such as moving averages or running totals, click **+ Window** while editing the measure. See [Window measures](<../advanced_techniques/01_Window_measures.md#window-measures>).

### Step 6: Save the metric view

Click **Save**. The completed metric view matches the definition in [Define a metric view in SQL or YAML](#sql-yaml).
