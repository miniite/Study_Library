---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/dataframes_tables/05_Run_SQL_queries_and_write_to_and_r"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/dataframes-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with DataFrames and tables in R - Run SQL queries, and write to and read from a table

[← Print the first few rows of a DataFrame](<04_Print_the_first_few_rows_of_a_Data.md>) · [Add columns and compute column values in a DataFrame →](<06_Add_columns_and_compute_column_val.md>) · section 5/8 of [Work with DataFrames and tables in R](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to use R, SparkR, sparklyr, and dplyr to work with R data.frames, Spark DataFrames, and tables in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/dataframes-tables](https://learn.microsoft.com/en-us/azure/databricks/sparkr/dataframes-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use dplyr functions to run SQL queries on a DataFrame. For example, run the following code in a notebook cell to use `dplyr::group_by` and `dployr::count` to get counts by author from the DataFrame named `jsonDF`. Use `dplyr::arrange` and `dplyr::desc` to sort the result in descending order by counts. Then print the first 10 rows by default.

```r
group_by(jsonDF, author) %>%
  count() %>%
  arrange(desc(n))

# Source:     spark<?> [?? x 2]
# Ordered by: desc(n)
#    author                     n
#    <chr>                  <dbl>
#  1 Fyodor Dostoevsky          4
#  2 Unknown                    4
#  3 Leo Tolstoy                3
#  4 Franz Kafka                3
#  5 William Shakespeare        3
#  6 William Faulkner           2
#  7 Gustave Flaubert           2
#  8 Homer                      2
#  9 Gabriel García Márquez     2
# 10 Thomas Mann                2
# … with more rows
# ℹ Use `print(n = ...)` to see more rows
```

You could then use `sparklyr::spark_write_table` to write the result to a table in Azure Databricks. For example, run the following code in a notebook cell to rerun the query and then write the result to a table named `json_books_agg`:

```r
group_by(jsonDF, author) %>%
  count() %>%
  arrange(desc(n)) %>%
  spark_write_table(
    name = "json_books_agg",
    mode = "overwrite"
  )
```

To verify that the table was created, you could then use `sparklyr::sdf_sql` along with `SparkR::showDF` to display the table's data. For example, run the following code in a notebook cell to query the table into a DataFrame and then use `sparklyr::collect` to print the first 10 rows of the DataFrame by default:

```r
collect(sdf_sql(sc, "SELECT * FROM json_books_agg"))

# A tibble: 82 × 2
#    author                     n
#    <chr>                  <dbl>
#  1 Fyodor Dostoevsky          4
#  2 Unknown                    4
#  3 Leo Tolstoy                3
#  4 Franz Kafka                3
#  5 William Shakespeare        3
#  6 William Faulkner           2
#  7 Homer                      2
#  8 Gustave Flaubert           2
#  9 Gabriel García Márquez     2
# 10 Thomas Mann                2
# … with 72 more rows
# ℹ Use `print(n = ...)` to see more rows
```

You could also use `sparklyr::spark_read_table` to do something similar. For example, run the following code in a notebook cell to query the preceding DataFrame named `jsonDF` into a DataFrame and then use `sparklyr::collect` to print the first 10 rows of the DataFrame by default:

```r
fromTable <- spark_read_table(
  sc   = sc,
  name = "json_books_agg"
)

collect(fromTable)

# A tibble: 82 × 2
#    author                     n
#    <chr>                  <dbl>
#  1 Fyodor Dostoevsky          4
#  2 Unknown                    4
#  3 Leo Tolstoy                3
#  4 Franz Kafka                3
#  5 William Shakespeare        3
#  6 William Faulkner           2
#  7 Homer                      2
#  8 Gustave Flaubert           2
#  9 Gabriel García Márquez     2
# 10 Thomas Mann                2
# … with 72 more rows
# ℹ Use `print(n = ...)` to see more rows
```
