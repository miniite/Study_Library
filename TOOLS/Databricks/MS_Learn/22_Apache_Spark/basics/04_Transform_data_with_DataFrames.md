---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/basics/04_Transform_data_with_DataFrames"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/pyspark/basics"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# PySpark basics - Transform data with DataFrames

[← Create a DataFrame](<03_Create_a_DataFrame.md>) · [Visualize your DataFrame →](<05_Visualize_your_DataFrame.md>) · section 4/6 of [PySpark basics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Discover everything you need to know to quickly start using PySpark.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/pyspark/basics](https://learn.microsoft.com/en-us/azure/databricks/pyspark/basics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

DataFrames make it easy to transform data using built-in methods to sort, filter and aggregate data. Many transformations are not specified as methods on DataFrames, but instead are provided in the `pyspark.sql.functions` package. See [Databricks PySpark SQL Functions](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/).

- [Column operations](#column-operations)
- [Row operations](#row-operations)
- [Join DataFrames](#join)
- [Aggregate data](#aggregate)
- [Chaining calls](#chain)

### Column operations

Spark provides many basic column operations:

- [Select columns](#select-columns)
- [Create columns](#create-columns)
- [Rename columns](#rename-columns)
- [Cast column types](#cast-column-types)
- [Remove columns](#remove-columns)

Tip

To output all of the columns in a DataFrame, use `columns`, for example `df_customer.columns`.

#### Select columns

You can select specific columns using `select` and `col`. The `col` function is in the `pyspark.sql.functions` submodule.

```python
from pyspark.sql.functions import col

df_customer.select(
  col("c_custkey"),
  col("c_acctbal")
)
```

You can also refer to a column using `expr` which takes an expression defined as a string:

```python
from pyspark.sql.functions import expr

df_customer.select(
  expr("c_custkey"),
  expr("c_acctbal")
)
```

You can also use `selectExpr`, which accepts SQL expressions:

```python
df_customer.selectExpr(
  "c_custkey as key",
  "round(c_acctbal) as account_rounded"
)
```

To select columns using a string literal, do the following:

```python
df_customer.select(
  "c_custkey",
  "c_acctbal"
)
```

To explicitly select a column from a specific DataFrame, you can use the `[]` operator or the `.` operator. (The `.` operator cannot be used to select columns starting with an integer, or ones that contain a space or special character.) This can be especially helpful when you are joining DataFrames where some columns have the same name.

```python
df_customer.select(
  df_customer["c_custkey"],
  df_customer["c_acctbal"]
)
```

```python
df_customer.select(
  df_customer.c_custkey,
  df_customer.c_acctbal
)
```

#### Create columns

To create a new column, use the `withColumn` method. The following example creates a new column that contains a boolean value based on whether the customer account balance `c_acctbal` exceeds `1000`:

```python
df_customer_flag = df_customer.withColumn("balance_flag", col("c_acctbal") > 1000)
```

#### Rename columns

To rename a column, use the `withColumnRenamed` method, which accepts the existing and new column names:

```python
df_customer_flag_renamed = df_customer_flag.withColumnRenamed("balance_flag", "balance_flag_renamed")
```

The `alias` method is especially helpful when you want to rename your columns as part of aggregations:

```python
from pyspark.sql.functions import avg

df_segment_balance = df_customer.groupBy("c_mktsegment").agg(
    avg(df_customer["c_acctbal"]).alias("avg_account_balance")
)

display(df_segment_balance)
```

#### Cast column types

In some cases you may want to change the data type for one or more of the columns in your DataFrame. To do this, use the `cast` method to convert between column data types. The following example shows how to convert a column from an integer to string type, using the `col` method to reference a column:

```python
from pyspark.sql.functions import col

df_casted = df_customer.withColumn("c_custkey", col("c_custkey").cast(StringType()))
print(type(df_casted))
```

#### Remove columns

To remove columns, you can omit columns during a select or `select(*) except` or you can use the `drop` method:

```python
df_customer_flag_renamed.drop("balance_flag_renamed")
```

You can also drop multiple columns at once:

```python
df_customer_flag_renamed.drop("c_phone", "balance_flag_renamed")
```

### Row operations

Spark provides many basic row operations:

- [Filter rows](#filter-rows)
- [Remove duplicate rows](#remove-dupes)
- [Handle null values](#handle-nulls)
- [Append rows](#append-rows)
- [Sort rows](#sort-rows)
- [Filter rows](#filter-rows)

#### Filter rows

To filter rows, use the `filter` or `where` method on a DataFrame to return only certain rows. To identify a column to filter on, use the `col` method or an expression that evaluates to a column.

```python
from pyspark.sql.functions import col

df_that_one_customer = df_customer.filter(col("c_custkey") == 412449)
```

To filter on multiple conditions, use logical operators. For example, `&` and `|` enable you to `AND` and `OR` conditions, respectively. The following example filters rows where the `c_nationkey` is equal to `20` and `c_acctbal` is greater than `1000`.

```python
df_customer.filter((col("c_nationkey") == 20) & (col("c_acctbal") > 1000))
```

```python
df_filtered_customer = df_customer.filter((col("c_custkey") == 412446) | (col("c_custkey") == 412447))
```

#### Remove duplicate rows

To de-duplicate rows, use `distinct`, which returns only the unique rows.

```python
df_unique = df_customer.distinct()
```

#### Handle null values

To handle null values, drop rows that contain null values using the `na.drop` method. This method lets you specify if you want to drop rows containing `any` null values or `all` null values.

To drop any null values use either of the following examples.

```python
df_customer_no_nulls = df_customer.na.drop()
df_customer_no_nulls = df_customer.na.drop("any")
```

If instead you want to only filter out rows that contain all null values use the following:

```python
df_customer_no_nulls = df_customer.na.drop("all")
```

You can apply this for a subset of columns by specifying this, as shown below:

```python
df_customer_no_nulls = df_customer.na.drop("all", subset=["c_acctbal", "c_custkey"])
```

To fill in missing values, use the `fill` method. You can choose to apply this to all columns or a subset of columns. In the example below account balances that have a null value for their account balance `c_acctbal` are filled with `0`.

```python
df_customer_filled = df_customer.na.fill("0", subset=["c_acctbal"])
```

To replace strings with other values, use the `replace` method. In the example below, any empty address strings are replaced with the word `UNKNOWN`:

```python
df_customer_phone_filled = df_customer.na.replace([""], ["UNKNOWN"], subset=["c_phone"])
```

#### Append rows

To append rows you need to use the `union` method to create a new DataFrame. In the following example, the DataFrame `df_that_one_customer` created previously and `df_filtered_customer` are combined, which returns a DataFrame with three customers:

```python
df_appended_rows = df_that_one_customer.union(df_filtered_customer)

display(df_appended_rows)
```

Note

You can also combine DataFrames by writing them to a table and then appending new rows. For production workloads, incremental processing of data sources to a target table can drastically reduce latency and compute costs as data grows in size. See [Ingest with SQL and Spark APIs](https://learn.microsoft.com/en-us/azure/databricks/ingestion/).

#### Sort rows

Important

Sorting can be expensive at scale, and if you store sorted data and reload the data with Spark, order is not guaranteed. Make sure you are intentional in your use of sorting.

To sort rows by one or more columns, use the `sort` or `orderBy` method. By default these methods sort in ascending order:

```python
df_customer.orderBy(col("c_acctbal"))
```

To filter in descending order, use `desc`:

```python
df_customer.sort(col("c_custkey").desc())
```

The following example shows how to sort on two columns:

```python
df_sorted = df_customer.orderBy(col("c_acctbal").desc(), col("c_custkey").asc())
df_sorted = df_customer.sort(col("c_acctbal").desc(), col("c_custkey").asc())
```

To limit the number of rows to return once the DataFrame is sorted, use the `limit` method. The following example displays only the top `10` results:

```python
display(df_sorted.limit(10))
```

### Join DataFrames

To join two or more DataFrames, use the `join` method. You can specify how you would like the DataFrames to be joined in the `how` (the join type) and `on` (on which columns to base the join) parameters. Common join types include:

- `inner`: This is the join type default, which returns a DataFrame that keeps only the rows where there is a match for the `on` parameter across the DataFrames.
- `left`: This keeps all rows of the first specified DataFrame and only rows from the second specified DataFrame that have a match with the first.
- `outer`: An outer join keeps all rows from both DataFrames regardless of match.

For detailed information on joins, see [Work with joins on Azure Databricks](<../../07_Data_Engineering/join.md>). For a list of joins supported in PySpark, see [DataFrame joins](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe/join).

The following example returns a single DataFrame where each row of the `orders` DataFrame is joined with the corresponding row from the `customers` DataFrame. An inner join is used, as the expectation is that every order corresponds to exactly one customer.

```python
df_customer = spark.table('samples.tpch.customer')
df_order = spark.table('samples.tpch.orders')

df_joined = df_order.join(
  df_customer,
  on = df_order["o_custkey"] == df_customer["c_custkey"],
  how = "inner"
)

display(df_joined)
```

To join on multiple conditions, use boolean operators such as `&` and `|` to specify `AND` and `OR`, respectively. The following example adds an additional condition, filtering to just the rows that have `o_totalprice` greater than `500,000`:

```python
df_customer = spark.table('samples.tpch.customer')
df_order = spark.table('samples.tpch.orders')

df_complex_joined = df_order.join(
  df_customer,
  on = ((df_order["o_custkey"] == df_customer["c_custkey"]) & (df_order["o_totalprice"] > 500000)),
  how = "inner"
)

display(df_complex_joined)
```

### Aggregate data

To aggregate data in a DataFrame, similar to a `GROUP BY` in SQL, use the `groupBy` method to specify columns to group by and the `agg` method to specify aggregations. Import common aggregations including `avg`, `sum`, `max`, and `min` from `pyspark.sql.functions`. The following example shows the average customer balance by market segment:

```python
from pyspark.sql.functions import avg

# group by one column
df_segment_balance = df_customer.groupBy("c_mktsegment").agg(
    avg(df_customer["c_acctbal"])
)

display(df_segment_balance)
```

```python
from pyspark.sql.functions import avg

# group by two columns
df_segment_nation_balance = df_customer.groupBy("c_mktsegment", "c_nationkey").agg(
    avg(df_customer["c_acctbal"])
)

display(df_segment_nation_balance)
```

Some aggregations are actions, which means that they trigger computations. In this case you do not need to use other actions to output results.

To count rows in a DataFrame, use the `count` method:

```python
df_customer.count()
```

### Chaining calls

Methods that transform DataFrames return DataFrames, and Spark does not act on transformations until actions are called. This [lazy evaluation](<../pyspark.md#data-processing>) means you can chain multiple methods for convenience and readability. The following example shows how to chain filtering, aggregation and ordering:

```python
from pyspark.sql.functions import count

df_chained = (
    df_order.filter(col("o_orderstatus") == "F")
    .groupBy(col("o_orderpriority"))
    .agg(count(col("o_orderkey")).alias("n_orders"))
    .sort(col("n_orders").desc())
)

display(df_chained)
```
