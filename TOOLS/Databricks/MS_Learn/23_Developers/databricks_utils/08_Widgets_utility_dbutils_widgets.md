---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_utils/08_Widgets_utility_dbutils_widgets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Utilities ( dbutils ) reference - Widgets utility (dbutils.widgets)

[← Secrets utility (dbutils.secrets)](<07_Secrets_utility_dbutils_secrets.md>) · [Databricks Utilities API library →](<09_Databricks_Utilities_API_library.md>) · section 8/9 of [Databricks Utilities ( dbutils ) reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Understand and learn how to use Databricks Utilities to work with files, object storage, and secrets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The widgets utility module contains commands to parameterize notebooks. See [Databricks widgets](<../../20_Notebooks/widgets/_index.md>).

The following table lists the available commands for this utility, which you can retrieve using `dbutils.widgets.help()`.

| Command | Description |
| --- | --- |
| [combobox](#dbutils-widgets-combobox) | Creates a combobox input widget with a given name, default value, and choices |
| [dropdown](#dbutils-widgets-dropdown) | Creates a dropdown input widget a with given name, default value, and choices |
| [get](#dbutils-widgets-get) | Retrieves current value of an input widget |
| [getAll](#dbutils-widgets-getall) | Retrieves a map of all widget names and their values |
| [getArgument](#dbutils-widgets-getargument) | Deprecated. Equivalent to get |
| [multiselect](#dbutils-widgets-multiselect) | Creates a multiselect input widget with a given name, default value, and choices |
| [remove](#dbutils-widgets-remove) | Removes an input widget from the notebook |
| [removeAll](#dbutils-widgets-removeall) | Removes all widgets in the notebook |
| [text](#dbutils-widgets-text) | Creates a text input widget with a given name and default value |

### combobox command (dbutils.widgets.combobox)

`combobox(name: String, defaultValue: String, choices: Seq, label: String): void`

Creates and displays a combobox widget with the specified programmatic name, default value, choices, and optional label.

To display complete help for this command, run:

```
dbutils.widgets.help("combobox")
```

#### Example

This example creates and displays a combobox widget with the programmatic name `fruits_combobox`. It offers the choices `apple`, `banana`, `coconut`, and `dragon fruit` and is set to the initial value of `banana`. This combobox widget has an accompanying label `Fruits`. This example ends by printing the initial value of the combobox widget, `banana`.

##### Python

```python
dbutils.widgets.combobox(
  name='fruits_combobox',
  defaultValue='banana',
  choices=['apple', 'banana', 'coconut', 'dragon fruit'],
  label='Fruits'
)

print(dbutils.widgets.get("fruits_combobox"))

# banana
```

##### R

```r
dbutils.widgets.combobox(
  name='fruits_combobox',
  defaultValue='banana',
  choices=list('apple', 'banana', 'coconut', 'dragon fruit'),
  label='Fruits'
)

print(dbutils.widgets.get("fruits_combobox"))

# [1] "banana"
```

##### Scala

```scala
dbutils.widgets.combobox(
  "fruits_combobox",
  "banana",
  Array("apple", "banana", "coconut", "dragon fruit"),
  "Fruits"
)

print(dbutils.widgets.get("fruits_combobox"))

// banana
```

##### SQL

```sql
CREATE WIDGET COMBOBOX fruits_combobox DEFAULT "banana" CHOICES SELECT * FROM (VALUES ("apple"), ("banana"), ("coconut"), ("dragon fruit"))

SELECT :fruits_combobox

-- banana
```

### dropdown command (dbutils.widgets.dropdown)

`dropdown(name: String, defaultValue: String, choices: Seq, label: String): void`

Creates and displays a dropdown widget with the specified programmatic name, default value, choices, and optional label.

To display complete help for this command, run:

```
dbutils.widgets.help("dropdown")
```

#### Example

This example creates and displays a dropdown widget with the programmatic name `toys_dropdown`. It offers the choices `alphabet blocks`, `basketball`, `cape`, and `doll` and is set to the initial value of `basketball`. This dropdown widget has an accompanying label `Toys`. This example ends by printing the initial value of the dropdown widget, `basketball`.

##### Python

```python
dbutils.widgets.dropdown(
  name='toys_dropdown',
  defaultValue='basketball',
  choices=['alphabet blocks', 'basketball', 'cape', 'doll'],
  label='Toys'
)

print(dbutils.widgets.get("toys_dropdown"))

# basketball
```

##### R

```r
dbutils.widgets.dropdown(
  name='toys_dropdown',
  defaultValue='basketball',
  choices=list('alphabet blocks', 'basketball', 'cape', 'doll'),
  label='Toys'
)

print(dbutils.widgets.get("toys_dropdown"))

# [1] "basketball"
```

##### Scala

```scala
dbutils.widgets.dropdown(
  "toys_dropdown",
  "basketball",
  Array("alphabet blocks", "basketball", "cape", "doll"),
  "Toys"
)

print(dbutils.widgets.get("toys_dropdown"))

// basketball
```

##### SQL

```sql
CREATE WIDGET DROPDOWN toys_dropdown DEFAULT "basketball" CHOICES SELECT * FROM (VALUES ("alphabet blocks"), ("basketball"), ("cape"), ("doll"))

SELECT :toys_dropdown

-- basketball
```

### get command (dbutils.widgets.get)

`get(name: String): String`

Gets the current value of the widget with the specified programmatic name. This programmatic name can be either:

- The name of a custom widget in the notebook, for example, `fruits_combobox` or `toys_dropdown`.
- The name of a custom parameter passed to the notebook as part of a notebook task, for example `name` or `age`. For more information, see the coverage of [parameters for notebook tasks](<../../07_Data_Engineering/task_parameters.md>) in the jobs UI or the `notebook_params` field in the [Trigger a new job run](https://docs.databricks.com/api/workspace/jobs) (`POST /jobs/run-now`) operation in the Jobs API.

To display complete help for this command, run:

```
dbutils.widgets.help("get")
```

#### Example

This example gets the value of the widget that has the programmatic name `fruits_combobox`.

##### Python

```python
dbutils.widgets.get('fruits_combobox')

# banana
```

##### R

```r
dbutils.widgets.get('fruits_combobox')

# [1] "banana"
```

##### Scala

```scala
dbutils.widgets.get("fruits_combobox")

// res6: String = banana
```

##### SQL

```sql
SELECT :fruits_combobox

-- banana
```

This example gets the value of the notebook task parameter that has the programmatic name `age`. This parameter was set to `35` when the related notebook task was run.

##### Python

```python
dbutils.widgets.get('age')

# 35
```

##### R

```r
dbutils.widgets.get('age')

# [1] "35"
```

##### Scala

```scala
dbutils.widgets.get("age")

// res6: String = 35
```

##### SQL

```sql
SELECT :age

-- 35
```

### getAll command (dbutils.widgets.getAll)

`getAll: map`

Gets a mapping of all current widget names and values. This can be especially useful to quickly pass widget values to a `spark.sql()` query.

This command is available in Databricks Runtime 13.3 LTS and above. It is only available for Python and Scala.

To display complete help for this command, run:

```
dbutils.widgets.help("getAll")
```

#### Example

This example gets the map of widget values and passes it as parameter arguments in a Spark SQL query.

##### Python

```python
df = spark.sql("SELECT * FROM table where col1 = :param", dbutils.widgets.getAll())
df.show()

# Query output
```

##### Scala

```scala
val df = spark.sql("SELECT * FROM table where col1 = :param", dbutils.widgets.getAll())
df.show()

// res6: Query output
```

### getArgument command (dbutils.widgets.getArgument)

`getArgument(name: String, optional: String): String`

Gets the current value of the widget with the specified programmatic name. If the widget does not exist, an optional message can be returned.

Note

This command is deprecated. Use [dbutils.widgets.get](#dbutils-widgets-get) instead.

To display complete help for this command, run:

```
dbutils.widgets.help("getArgument")
```

#### Example

This example gets the value of the widget that has the programmatic name `fruits_combobox`. If this widget does not exist, the message `Error: Cannot find fruits combobox` is returned.

##### Python

```python
dbutils.widgets.getArgument('fruits_combobox', 'Error: Cannot find fruits combobox')

# Deprecation warning: Use dbutils.widgets.text() or dbutils.widgets.dropdown() to create a widget and dbutils.widgets.get() to get its bound value.
# Out[3]: 'banana'
```

##### R

```r
dbutils.widgets.getArgument('fruits_combobox', 'Error: Cannot find fruits combobox')

# Deprecation warning: Use dbutils.widgets.text() or dbutils.widgets.dropdown() to create a widget and dbutils.widgets.get() to get its bound value.
# [1] "banana"
```

##### Scala

```scala
dbutils.widgets.getArgument("fruits_combobox", "Error: Cannot find fruits combobox")

// command-1234567890123456:1: warning: method getArgument in trait WidgetsUtils is deprecated: Use dbutils.widgets.text() or dbutils.widgets.dropdown() to create a widget and dbutils.widgets.get() to get its bound value.
// dbutils.widgets.getArgument("fruits_combobox", "Error: Cannot find fruits combobox")
//                 ^
// res7: String = banana
```

### multiselect command (dbutils.widgets.multiselect)

`multiselect(name: String, defaultValue: String, choices: Seq, label: String): void`

Creates and displays a multiselect widget with the specified programmatic name, default value, choices, and optional label.

To display complete help for this command, run:

```
dbutils.widgets.help("multiselect")
```

#### Example

This example creates and displays a multiselect widget with the programmatic name `days_multiselect`. It offers the choices `Monday` through `Sunday` and is set to the initial value of `Tuesday`. This multiselect widget has an accompanying label `Days of the Week`. This example ends by printing the initial value of the multiselect widget, `Tuesday`.

##### Python

```python
dbutils.widgets.multiselect(
  name='days_multiselect',
  defaultValue='Tuesday',
  choices=['Monday', 'Tuesday', 'Wednesday', 'Thursday',
    'Friday', 'Saturday', 'Sunday'],
  label='Days of the Week'
)

print(dbutils.widgets.get("days_multiselect"))

# Tuesday
```

##### R

```r
dbutils.widgets.multiselect(
  name='days_multiselect',
  defaultValue='Tuesday',
  choices=list('Monday', 'Tuesday', 'Wednesday', 'Thursday',
    'Friday', 'Saturday', 'Sunday'),
  label='Days of the Week'
)

print(dbutils.widgets.get("days_multiselect"))

# [1] "Tuesday"
```

##### Scala

```scala
dbutils.widgets.multiselect(
  "days_multiselect",
  "Tuesday",
  Array("Monday", "Tuesday", "Wednesday", "Thursday",
    "Friday", "Saturday", "Sunday"),
  "Days of the Week"
)

print(dbutils.widgets.get("days_multiselect"))

// Tuesday
```

##### SQL

```sql
CREATE WIDGET MULTISELECT days_multiselect DEFAULT "Tuesday" CHOICES SELECT * FROM (VALUES ("Monday"), ("Tuesday"), ("Wednesday"), ("Thursday"), ("Friday"), ("Saturday"), ("Sunday"))

SELECT :days_multiselect

-- Tuesday
```

### remove command (dbutils.widgets.remove)

`remove(name: String): void`

Removes the widget with the specified programmatic name.

To display complete help for this command, run:

```
dbutils.widgets.help("remove")
```

Important

If you add a command to remove a widget, you cannot add a subsequent command to create a widget in the same cell. You must create the widget in another cell.

#### Example

This example removes the widget with the programmatic name `fruits_combobox`.

##### Python

```python
dbutils.widgets.remove('fruits_combobox')
```

##### R

```r
dbutils.widgets.remove('fruits_combobox')
```

##### Scala

```scala
dbutils.widgets.remove("fruits_combobox")
```

##### SQL

```sql
REMOVE WIDGET fruits_combobox
```

### removeAll command (dbutils.widgets.removeAll)

`removeAll: void`

Removes all widgets from the notebook.

To display complete help for this command, run:

```
dbutils.widgets.help("removeAll")
```

Important

If you add a command to remove all widgets, you cannot add a subsequent command to create any widgets in the same cell. You must create the widgets in another cell.

#### Example

This example removes all widgets from the notebook.

##### Python

```python
dbutils.widgets.removeAll()
```

##### R

```r
dbutils.widgets.removeAll()
```

##### Scala

```scala
dbutils.widgets.removeAll()
```

### text command (dbutils.widgets.text)

`text(name: String, defaultValue: String, label: String): void`

Creates and displays a text widget with the specified programmatic name, default value, and optional label.

To display complete help for this command, run:

```
dbutils.widgets.help("text")
```

#### Example

This example creates and displays a text widget with the programmatic name `your_name_text`. It is set to the initial value of `Enter your name`. This text widget has an accompanying label `Your name`. This example ends by printing the initial value of the text widget, `Enter your name`.

##### Python

```python
dbutils.widgets.text(
  name='your_name_text',
  defaultValue='Enter your name',
  label='Your name'
)

print(dbutils.widgets.get("your_name_text"))

# Enter your name
```

##### R

```r
dbutils.widgets.text(
  name='your_name_text',
  defaultValue='Enter your name',
  label='Your name'
)

print(dbutils.widgets.get("your_name_text"))

# [1] "Enter your name"
```

##### Scala

```scala
dbutils.widgets.text(
  "your_name_text",
  "Enter your name",
  "Your name"
)

print(dbutils.widgets.get("your_name_text"))

// Enter your name
```

##### SQL

```sql
CREATE WIDGET TEXT your_name_text DEFAULT "Enter your name"

SELECT :your_name_text

-- Enter your name
```
