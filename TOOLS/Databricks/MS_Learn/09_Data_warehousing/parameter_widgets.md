---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/parameter_widgets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/sql-editor/parameter-widgets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with parameter widgets

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/user/sql-editor/parameter-widgets)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure parameter widgets in Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/sql-editor/parameter-widgets](https://learn.microsoft.com/en-us/azure/databricks/sql/user/sql-editor/parameter-widgets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you add a [named parameter marker](<query_parameters.md>) to a query, Azure Databricks displays a parameter widget in the UI. Widgets let users set parameter values without editing the query directly. You can configure each widget's type, title, and default value.

Parameter widgets are supported in the SQL editor, notebooks, AI/BI dashboards, and Genie Agents, but behave differently across these surfaces. This page describes parameter widgets in the SQL editor. For other surfaces, see:

- [Work with dashboard parameters](<../16_Business_intelligence/parameters/_index.md>) for dashboards
- [Add query parameters](<../11_Genie/tune_quality/01_Add_SQL_examples_and_instructions.md#add-query-parameters>) for Genie Agents
- [Databricks widgets](<../20_Notebooks/widgets/_index.md>) for notebooks

In the SQL editor, any parameter type (String, Integer, Decimal, Date, Timestamp) can use any widget type.

## Parameter syntax in the new SQL editor

The new SQL editor uses named parameter syntax, the same syntax used by other Azure Databricks tools like AI/BI dashboards, Genie Agents, and notebooks. Named parameters are prefixed with a colon, for example `:parameter_name`. See [Named parameter markers](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-parameter-marker#named-parameter-markers) for the SQL reference documentation.

You must modify queries written in the legacy SQL editor that use double curly braces (**{{}}**) to mark parameters before they can run in the new SQL editor. See [Named parameter syntax examples](<query_parameters.md#named-parameter-syntax-examples>) for examples of converting parameter syntax from the legacy SQL editor to named parameter markers.

## Configure a parameter widget

1. Add a named parameter marker to your query. A widget appears in the UI.
2. Click the gear icon beside the widget to open the widget dialog.

   ![Parameter widget settings with fields for parameter name, widget label, widget type, parameter type, and default parameter value.](<../_media/widget_dialog_f66fd8_c1ddfb.png>)
3. Set the following fields:

   - **Parameter name**: The parameter name as it appears in the query. If you change the parameter name, in the widget dialog, you must also change it in the query.
   - **Widget label**: A string that described the widget
   - **Widget type**: Controls how users input the value. See [Widget types](#widget-types) below.
   - **Parameter type**: The parameter data type. See [Parameter types](<query_parameters.md#parameter-types>).
4. Click away from the widget dialog to save your changes.

## Edit, remove, and reorder widgets

**Edit**: Click the gear icon beside the widget to reopen the settings pane.

**Remove**: Delete the parameter marker from the query. The widget is removed automatically.

**Reorder**: Use the drag handle to the left of a widget to reorder.

## Widget types

Azure Databricks supports the following widget types for query parameters:

| Widget type | Description |
| --- | --- |
| [Dropdown](#dropdown) | Users must choose from a predefined list. |
| [Combobox](#combobox) | Users can choose from a predefined list or type a custom value. |
| [Text input](#text-input) | Accepts any free-form value with no suggestions. |
| [Multiselect](#multiselect) | Users can select more than one value from a predefined list. |
| [Dynamic dropdown](#dynamic-dropdown) | Populates choices from a saved query instead of a static list. |
| [Date and Timestamp range](#date-and-timestamp-range) | Defines a start and end range using `.min` and `.max` parameters. |

### Text input

Accepts a free-form value directly from the user. Use this widget when no predefined options are needed.

```sql
SELECT * FROM samples.tpch.region WHERE r_name = :region_param
```

### Dropdown

Presents a predefined list of values. Users must select from the list — free-form entry is not allowed. Enter allowed values in the settings pane, one per line.

```sql
SELECT * FROM samples.tpch.orders WHERE o_orderstatus = :status_param
```

To create a dropdown widget type:

1. Click the gear icon beside the `:status_param` widget.
2. Set **Widget type** to **Dropdown**.
3. Set **Parameter type** to **String**.
4. Enter values into the **Choices for parameter value** text entry field. Click **Add** or press enter between each value.

### Combobox

Presents a predefined list of suggested values but also allows users to type a custom value not in the list. Use a combobox when common options are useful for convenience but you want to allow free-form input.

```sql
SELECT * FROM samples.tpch.part WHERE p_brand = :brand_param
```

### Multiselect

Allows users to select more than one value from a predefined list. The selected values are passed to the query as a collection.

```sql
SELECT * FROM samples.nyctaxi.trips WHERE
  array_contains(
    TRANSFORM(SPLIT(:list_parameter, ','), s -> TRIM(s)),
    CAST(dropoff_zip AS STRING)
  )
```

To add options for a multiselect dropdown list:

1. Click the gear icon beside the `list_parameter` widget.
2. Set **Widget type** to **Multiselect**.
3. Set **Parameter type** to **String**.
4. Enter values into the **Choices for parameter value** text entry field. Click **Add** or press enter between each value.

### Dynamic dropdown

Note

Dynamic dropdown widgets are available in the SQL editor only, not in notebooks.

Populates the list of choices from a saved query instead of a static list. As the underlying data changes, the available options update automatically.

To use a dynamic dropdown:

1. Create and save a query that returns the values you want in the dropdown:

   ```sql
   SELECT DISTINCT c_mktsegment FROM samples.tpch.customer ORDER BY c_mktsegment
   ```
2. In a new or existing query, add a named parameter marker:

   ```sql
   SELECT c_custkey, c_name, c_acctbal
   FROM samples.tpch.customer
   WHERE c_mktsegment = :segment_param
   ```
3. Click the gear icon beside the `segment_param` widget.
4. Set **Widget type** to **Dynamic dropdown**.
5. Click the **Query** field to open the **Select existing query** dialog. Select the saved query from step 1, then click **Select**.
6. Choose a **Default parameter value**.
7. Click **Apply Changes**.

Note

A dynamic dropdown displays a maximum of 1,024 values. If the saved query returns more than 1,024 values, the widget shows only the first 1,024 and does not display the rest.

### Date and Timestamp range

Date and Timestamp parameters support a **Range** widget type. When selected, Azure Databricks creates two parameters using `.min` and `.max` suffixes to define the start and end of the range.

```sql
SELECT * FROM samples.nyctaxi.trips
WHERE tpep_pickup_datetime
BETWEEN CAST(:date_range_min AS TIMESTAMP) AND CAST(:date_range_max AS TIMESTAMP)
```

Click the blue lightning bolt icon to select dynamic values such as `today`, `yesterday`, `this week`, `last week`, `last month`, or `last year`. These values update automatically.

Important

Dynamic date values are not compatible with scheduled queries.
