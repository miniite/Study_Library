---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_sql_connector/06_API_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL Connector for Python - API reference

[← Testing](<05_Testing.md>) · [Telemetry collection →](<07_Telemetry_collection.md>) · section 6/8 of [Databricks SQL Connector for Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Demonstrates how to use the Databricks SQL Connector for Python, a Python library that allows you to run SQL commands on Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section contains API reference for the `databricks-sql-connector` package. See [databricks-sql-connector](https://pypi.org/project/databricks-sql-connector) in the Python Package Index (PyPI).

### Module

The `databricks.sql` module of the `databricks-sql-connector` package contains the method to initialize a connection to a SQL warehouse.

#### connect method

Initializes a connection to a SQL warehouse. Returns a [Connection object](#connection).

| Parameter | Type | Description |
| --- | --- | --- |
| `server_hostname` | `str` | Required. The server hostname for the all-purpose compute or SQL warehouse, for example `adb-1234567890123456.7.azuredatabricks.net`. To get the server hostname, see the instructions in [Get started](#get-started). |
| `http_path` | `str` | Required. The HTTP path of the all-purpose compute or SQL warehouse, for example `sql/protocolv1/o/1234567890123456/1234-567890-test123` for all-purpose compute or `/sql/1.0/warehouses/a1b234c567d8e9fa` for a SQL warehouse. To get the HTTP path, see the instructions in [Get started](#get-started). |
| `access_token`, `auth_type`, `credentials_provider`, `password`, `username` | `str` | Information about Azure Databricks authentication settings. For details see [Authentication](#authentication). |
| `session_configuration` | `dict[str, Any]` | A dictionary of Spark session configuration parameters. Setting a configuration is equivalent to using the `SET key=val` SQL command. Run the SQL command `SET -v` to get a full list of available configurations. Defaults to `None`. Example: `{"spark.sql.variable.substitute": True}` |
| `http_headers` | `List[Tuple[str, str]]]` | Optional. Additional (key, value) pairs to set in HTTP headers on every RPC request the client makes. Typical usage will not set any extra HTTP headers. Defaults to `None`. |
| `catalog` | `str` | Optional. Initial catalog to use for the connection. Defaults to `None` (in which case the default catalog, typically `hive_metastore` will be used). |
| `schema` | `str` | Optional. Initial schema to use for the connection. Defaults to `None` (in which case the default schema `default` will be used). *Since version 2.0* |
| `use_cloud_fetch` | `bool` | Optional. Whether to send fetch requests directly to the cloud object store to download chunks of data. Defaults to `True`. Set to `False` to send fetch requests directly to Azure Databricks. If `use_cloud_fetch` is set to `True` but network access is blocked, then the fetch requests will fail. *Since version 2.8* |
| `user_agent_entry` | `str` | Optional. The User-Agent entry to include in the HTTP request header for usage tracking. Defaults to `PyDatabricksSqlConnector`. |

### `Connection` class

Represents a connection to compute or a SQL warehouse.

#### Methods

The `Connection` class provides the following methods.

| Method | Description |
| --- | --- |
| `close` | Closes the connection to the database and releases all associated resources on the server. Any additional calls to this connection will throw an `Error`. No parameters. No return value. |
| `cursor` | Returns a new [Cursor object](#cursor) that enables traversal over the records in a database. No parameters. |

### `Cursor` class

Represents a mechanism for traversing over data records.

To create a `Cursor` object, call the `cursor` method of the [Connection` class](#connection).

#### Attributes

Selected `Cursor` attributes include the following:

| Attribute | Description |
| --- | --- |
| `arraysize` | Used with the `fetchmany` method, specifies the internal buffer size, which is also how many rows are actually fetched from the server at a time. The default value is `10000`. For narrow results (results in which each row does not contain a lot of data), you should increase this value for better performance. Read-write access. |
| `description` | Contains a Python `list` of `tuple` objects. Each of these `tuple` objects contains 7 values, with the first 2 items of each `tuple` object containing information describing a single result column as follows:   - `name`: The name of the column. - `type_code`: A string representing the type of the column. For example, an integer column will have a type code of `int`. The remaining 5 items of each 7-item `tuple` object are not implemented, and their values are not defined. They will typically be returned as 4 `None` values followed by a single `True` value. Read-only access. |

#### Methods

Selected `Cursor` methods include the following:

| Method | Description |
| --- | --- |
| `cancel` | Interrupts the running of any database query or command that the cursor has started. To release the associated resources on the server, call the `close` method after calling the `cancel` method. No parameters. No return value. |
| `close` | Closes the cursor and releases the associated resources on the server. Closing an already closed cursor might throw an error. No parameters. No return value. |
| `execute` | Prepares and then runs a database query or command. Parameters:   - `operation`: Required. The query or command to prepare and then run. Type: `str`   Example without the `parameters` parameter:   `cursor.execute('SELECT * FROM samples.nyctaxi.trips LIMIT 2')`   Example with the `parameters` parameter (using native positional parameters):   `cursor.execute('SELECT * FROM samples.nyctaxi.trips WHERE pickup_zip = ? LIMIT ?', ['10019', 2])` - `parameters`: Optional. A sequence of parameters to use with the `operation` parameter. The default is `None`. Type: `dictionary`   No return value. |
| `executemany` | Prepares and then runs a database query or command using all parameter sequences in the `seq_of_parameters` argument. Only the final result set is retained. Parameters:   - `operation`: Required. The query or command to prepare and then run. Type: `str` - `seq_of_parameters`: Required. A sequence of many sets of parameter values to use with the `operation` parameter. Type: `list` of `dict`   No return value. |
| `catalogs` | Execute a metadata query about the catalogs. Actual results should then be fetched using `fetchmany` or `fetchall`. Important fields in the result set include:   - Field name: `TABLE_CAT`. The name of the catalog. Type: `str`   No parameters. No return value. *Since version 1.0* |
| `schemas` | Execute a metadata query about the schemas. Actual results should then be fetched using `fetchmany` or `fetchall`. Important fields in the result set include:   - Field name: `TABLE_SCHEM`. The name of the schema. Type: `str` - Field name: `TABLE_CATALOG`. The catalog to which the schema belongs. Type: `str`   Parameters:   - `catalog_name`: Optional. A catalog name to retrieve information about. The `%` character is interpreted as a wildcard. Type: `str` - `schema_name`: Optional. A schema name to retrieve information about. The `%` character is interpreted as a wildcard. Type: `str`   No return value. *Since version 1.0* |
| `tables` | Execute a metadata query about tables and views. Actual results should then be fetched using `fetchmany` or `fetchall`. Important fields in the result set include:   - Field name: `TABLE_CAT`. The catalog to which the table belongs. Type: `str` - Field name: `TABLE_SCHEM`. The schema to which the table belongs. Type: `str` - Field name: `TABLE_NAME`. The name of the table. Type: `str` - Field name: `TABLE_TYPE`. The kind of relation, for example `VIEW` or `TABLE` (applies to Databricks Runtime 10.4 LTS and above as well as to Databricks SQL; prior versions of the Databricks Runtime return an empty string). Type: `str`   Parameters:   - `catalog_name`: Optional. A catalog name to retrieve information about. The `%` character is interpreted as a wildcard. Type: `str` - `schema_name`: Optional. A schema name to retrieve information about. The `%` character is interpreted as a wildcard. Type: `str` - `table_name`: Optional. A table name to retrieve information about. The `%` character is interpreted as a wildcard. Type: `str` - `table_types`: Optional. A list of table types to match, for example `TABLE` or `VIEW`. Type: `List[str]`   No return value. *Since version 1.0* |
| `columns` | Execute a metadata query about the columns. Actual results should then be fetched using `fetchmany` or `fetchall`. Important fields in the result set include:   - Field name: `TABLE_CAT`. The catalog to which the column belongs. Type: `str` - Field name: `TABLE_SCHEM`. The schema to which the column belongs. Type: `str` - Field name: `TABLE_NAME`. The name of the table to which the column belongs. Type: `str` - Field name: `COLUMN_NAME`. The name of the column. Type: `str`   Parameters:   - `catalog_name`: Optional. A catalog name to retrieve information about. The `%` character is interpreted as a wildcard. Type: `str` - `schema_name`: Optional. A schema name to retrieve information about. The `%` character is interpreted as a wildcard. Type: `str` - `table_name`: Optional. A table name to retrieve information about. The `%` character is interpreted as a wildcard. Type: `str` - `column_name`: Optional. A column name to retrieve information about. The `%` character is interpreted as a wildcard. Type: `str`   No return value. *Since version 1.0* |
| `fetchall` | Gets all (or all remaining) rows of a query. No parameters. Returns all (or all remaining) rows of the query as a Python `list` of `Row` objects. Throws an `Error` if the previous call to the `execute` method did not return any data or no `execute` call has yet been made. |
| `fetchmany` | Gets the next rows of a query. Parameters:   - `size`: Optional. The number of next rows to get. If not specified, the value of the `arraysize` attribute is used. Type: `int`.   Example: `cursor.fetchmany(10)`   Returns up to `size` (or the `arraysize` attribute if `size` is not specified) of the next rows of a query as a Python `list` of `Row` objects. If there are fewer than `size` rows left to be fetched, all remaining rows will be returned. Throws an `Error` if the previous call to the `execute` method did not return any data or no `execute` call has yet been made. |
| `fetchone` | Gets the next row of the dataset. No parameters. Returns the next row of the dataset as a single sequence as a Python `tuple` object, or returns `None` if there is no more available data. Throws an `Error` if the previous call to the `execute` method did not return any data or no `execute` call has yet been made. |
| `fetchall_arrow` | Gets all (or all remaining) rows of a query, as a PyArrow `Table` object. Queries returning very large amounts of data should use `fetchmany_arrow` instead to reduce memory consumption. No parameters. Returns all (or all remaining) rows of the query as a PyArrow table. Throws an `Error` if the previous call to the `execute` method did not return any data or no `execute` call has yet been made. *Since version 2.0* |
| `fetchmany_arrow` | Gets the next rows of a query as a PyArrow `Table` object. Parameters:   - `size`: Optional. The number of next rows to get. If not specified, the value of the `arraysize` attribute is used. Type: `int`.   Example: `cursor.fetchmany_arrow(10)`   Returns up to the `size` argument (or the `arraysize` attribute if `size` is not specified) of the next rows of a query as a Python PyArrow `Table` object. Throws an `Error` if the previous call to the `execute` method did not return any data or no `execute` call has yet been made. *Since version 2.0* |

### `Row` class

The row class is a tuple-like data structure that represents an individual result row in a SQL query result.
If the row contains a column with the name `"my_column"`, you can access the `"my_column"` field of `row` via
`row.my_column`. You can also use numeric indicies to access fields, for example `row[0]`.
If the column name is not allowed as an attribute method name (for example, it begins with a digit),
then you can access the field as `row["1_my_column"]`.

*Since version 1.0*

Selected `Row` methods include:

#### Methods

| Method | Description |
| --- | --- |
| `asDict` | Returns a dictionary representation of the row, which is indexed by field names. If there are duplicate field names, one of the duplicate fields (but only one) will be returned in the dictionary. Which duplicate field is returned is not defined. |

### Type conversions

The following table maps Apache Spark SQL data types to their Python data type equivalents.

| Apache Spark SQL data type | Python data type |
| --- | --- |
| `array` | `numpy.ndarray` |
| `bigint` | `int` |
| `binary` | `bytearray` |
| `boolean` | `bool` |
| `date` | `datetime.date` |
| `decimal` | `decimal.Decimal` |
| `double` | `float` |
| `int` | `int` |
| `map` | `str` |
| `null` | `NoneType` |
| `smallint` | `int` |
| `string` | `str` |
| `struct` | `str` |
| `timestamp` | `datetime.datetime` |
| `tinyint` | `int` |
