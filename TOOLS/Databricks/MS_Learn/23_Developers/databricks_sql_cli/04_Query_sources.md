---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_sql_cli/04_Query_sources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-sql-cli"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL CLI - Query sources

[← Authentication](<03_Authentication.md>) · [overview ↑](<_index.md>) · section 4/4 of [Databricks SQL CLI](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Demonstrates how to use the Databricks SQL command line interface (Databricks SQL CLI) to run SQL queries on Databricks SQL warehouses.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-sql-cli](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-sql-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Databricks SQL CLI enables you to run queries in the following ways:

- From a [query string](#query-string).
- From a [file](#file).
- In a read-evaluate-print loop ([REPL](#repl)) approach. This approach provides suggestions as you type.

### Query string

To run a query as a string, use the `-e` option followed by the query, represented as a string. For example:

```bash
dbsqlcli -e "SELECT * FROM default.diamonds LIMIT 2"
```

Output:

```bash
_c0,carat,cut,color,clarity,depth,table,price,x,y,z
1,0.23,Ideal,E,SI2,61.5,55,326,3.95,3.98,2.43
2,0.21,Premium,E,SI1,59.8,61,326,3.89,3.84,2.31
```

To switch output formats, use the `--table-format` option along with a value such as `ascii` for ASCII table format, for example:

```bash
dbsqlcli -e "SELECT * FROM default.diamonds LIMIT 2" --table-format ascii
```

Output:

```bash
+-----+-------+---------+-------+---------+-------+-------+-------+------+------+------+
| _c0 | carat | cut     | color | clarity | depth | table | price | x    | y    | z    |
+-----+-------+---------+-------+---------+-------+-------+-------+------+------+------+
| 1   | 0.23  | Ideal   | E     | SI2     | 61.5  | 55    | 326   | 3.95 | 3.98 | 2.43 |
| 2   | 0.21  | Premium | E     | SI1     | 59.8  | 61    | 326   | 3.89 | 3.84 | 2.31 |
+-----+-------+---------+-------+---------+-------+-------+-------+------+------+------+
```

For a list of available output format values, see the comments for the `table_format` setting in the `dbsqlclirc` file.

### File

To run a file that contains SQL, use the `-e` option followed by the path to a `.sql` file. For example:

```bash
dbsqlcli -e my-query.sql
```

Contents of the example `my-query.sql` file:

```sql
SELECT * FROM default.diamonds LIMIT 2;
```

Output:

```bash
_c0,carat,cut,color,clarity,depth,table,price,x,y,z
1,0.23,Ideal,E,SI2,61.5,55,326,3.95,3.98,2.43
2,0.21,Premium,E,SI1,59.8,61,326,3.89,3.84,2.31
```

To switch output formats, use the `--table-format` option along with a value such as `ascii` for ASCII table format, for example:

```bash
dbsqlcli -e my-query.sql --table-format ascii
```

Output:

```bash
+-----+-------+---------+-------+---------+-------+-------+-------+------+------+------+
| _c0 | carat | cut     | color | clarity | depth | table | price | x    | y    | z    |
+-----+-------+---------+-------+---------+-------+-------+-------+------+------+------+
| 1   | 0.23  | Ideal   | E     | SI2     | 61.5  | 55    | 326   | 3.95 | 3.98 | 2.43 |
| 2   | 0.21  | Premium | E     | SI1     | 59.8  | 61    | 326   | 3.89 | 3.84 | 2.31 |
+-----+-------+---------+-------+---------+-------+-------+-------+------+------+------+
```

For a list of available output format values, see the comments for the `table_format` setting in the `dbsqlclirc` file.

### REPL

To enter read-evaluate-print loop (REPL) mode scoped to the default database, run the following command:

```bash
dbsqlcli
```

You can also enter REPL mode scoped to a specific database, by running the following command:

```bash
dbsqlcli <database-name>
```

For example:

```bash
dbsqlcli default
```

To exit REPL mode, run the following command:

```bash
exit
```

In REPL mode, you can use the following characters and keys:

- Use the semicolon (`;`) to end a line.
- Use **F3** to toggle multiline mode.
- Use the spacebar to show suggestions at the insertion point, if suggestions are not already displayed.
- Use the up and down arrows to navigate suggestions.
- Use the right arrow to complete the highlighted suggestion.

For example:

```bash
dbsqlcli default

hostname:default> SELECT * FROM diamonds LIMIT 2;

+-----+-------+---------+-------+---------+-------+-------+-------+------+------+------+
| _c0 | carat | cut     | color | clarity | depth | table | price | x    | y    | z    |
+-----+-------+---------+-------+---------+-------+-------+-------+------+------+------+
| 1   | 0.23  | Ideal   | E     | SI2     | 61.5  | 55    | 326   | 3.95 | 3.98 | 2.43 |
| 2   | 0.21  | Premium | E     | SI1     | 59.8  | 61    | 326   | 3.89 | 3.84 | 2.31 |
+-----+-------+---------+-------+---------+-------+-------+-------+------+------+------+

2 rows in set
Time: 0.703s

hostname:default> exit
```

## Logging

The Databricks SQL CLI logs its messages to the file `~/.dbsqlcli/app.log` by default. To change this file name or location, change the value of the `log_file` setting in the `dbsqlclirc` [settings file](#settings-file).

By default, messages are logged at the `INFO` log level and below. To change this log level, change the value of the `log_level` setting in the `dbsqlclirc` settings file. Available log level values include `CRITICAL`, `ERROR`, `WARNING`, `INFO`, and `DEBUG` and are evaluated in that order. `NONE` disables logging.

## Additional resources

- [Databricks SQL CLI README](https://github.com/databricks/databricks-sql-cli/blob/main/README.md)
- [Databricks SQL Statement Execution API tutorial](<../sql_execution_tutorial/_index.md>)
