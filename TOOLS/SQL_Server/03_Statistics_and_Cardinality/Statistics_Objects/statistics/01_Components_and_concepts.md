---
id: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Statistics_Objects/statistics/01_Components_and_concepts"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Statistics_Objects"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Statistics - Components and concepts

[← overview](<_index.md>) · [Statistics options - AUTO_CREATE_STATISTICS option →](<02_Statistics_options_AUTO_CREATE_STA.md>) · section 1/11 of [Statistics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/11)** - The Query Optimizer uses statistics to create query plans that improve query performance. Learn about concepts and guidelines for using query optimization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics](https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Statistics

Statistics for query optimization are binary large objects (BLOBs) that contain statistical information about the distribution of values in one or more columns of a table or indexed view. The Query Optimizer uses these statistics to estimate the *cardinality*, or number of rows, in the query result. These *cardinality estimates* enable the Query Optimizer to create a high-quality query plan. For example, depending on your predicates, the Query Optimizer could use cardinality estimates to choose the index seek operator instead of the more resource-intensive index scan operator, if doing so improves query performance.

Each statistics object is created on a list of one or more table columns and includes a *histogram* displaying the distribution of values in the first column. Statistics objects on multiple columns also store statistical information about the correlation of values among the columns. These correlation statistics, or *densities*, are derived from the number of distinct rows of column values.

<a id="histogram"></a>

#### Histogram

A **histogram** measures the frequency of occurrence for each distinct value in a data set. The Query Optimizer computes a histogram on the column values in the first key column of the statistics object, selecting the column values by statistically sampling the rows or by performing a full scan of all rows in the table or view. If the histogram is created from a sampled set of rows, the stored totals for number of rows and number of distinct values are estimates and don't need to be whole integers.

<a id="frequency"></a>

> **Note**
> SQL Server builds histograms for only a single column - the first column in the set of key columns of the statistics object.

To create the histogram, the Query Optimizer sorts the column values, computes the number of values that match each distinct column value, and then aggregates the column values into a maximum of 200 contiguous histogram steps. Each histogram step includes a range of column values followed by an upper bound column value. The range includes all possible column values between boundary values, excluding the boundary values themselves. The lowest of the sorted column values is the upper boundary value for the first histogram step.

In more detail, SQL Server creates the **histogram** from the sorted set of column values in three steps:

- **Histogram initialization**: In the first step, a sequence of values starting at the beginning of the sorted set is processed, and up to 200 values of *range_high_key*, *equal_rows*, *range_rows*, and *distinct_range_rows* are collected (*range_rows* and *distinct_range_rows* are always zero during this step). The first step ends either when all input is exhausted, or when 200 values are found.
- **Scan with bucket merge**: Each additional value from the leading column of the statistics key is processed in the second step, in sorted order. Each successive value is either added to the last range or a new range at the end is created (this ordering is possible because the input values are sorted). If a new range is created, the process collapses one pair of existing, neighboring ranges into a single range. This pair of ranges is selected in order to minimize information loss. This method uses a *maximum difference* algorithm to minimize the number of steps in the histogram while maximizing the difference between the boundary values. The number of steps after collapsing ranges stays at 200 throughout this step.
- **Histogram consolidation**: In the third step, more ranges can be collapsed if a significant amount of information isn't lost. The number of histogram steps can be fewer than the number of distinct values, even for columns with fewer than 200 boundary points. Therefore, even if the column has more than 200 unique values, the histogram might have fewer than 200 steps. For a column consisting of only unique values, the consolidated histogram has a minimum of three steps.

> **Note**
> If the histogram is built using a sample rather than fullscan, the values of *equal_rows*, *range_rows*, *distinct_range_rows*, and *average_range_rows* are estimates, and therefore they don't need to be whole integers.

The following diagram shows a histogram with six steps. The area to the left of the first upper boundary value is the first step.

![Diagram of how a histogram is calculated from sampled column values.](<../../../_media/sample_histogram_1a2033.svg>)

For each histogram step in the previous example:

- The bold line represents the upper boundary value (*range_high_key*) and the number of times it occurs (*equal_rows*).

- The solid area to the left of *range_high_key* represents the range of column values and the average number of times each column value occurs (*average_range_rows*). The *average_range_rows* for the first histogram step is always 0.

- The dotted lines represent the sampled values used to estimate total number of distinct values in the range (*distinct_range_rows*) and total number of values in the range (*range_rows*). The Query Optimizer uses *range_rows* and *distinct_range_rows* to compute *average_range_rows* and doesn't store the sampled values.

<a id="density"></a>

#### Density vector

**Density** is information about the number of duplicates in a given column or combination of columns and it's calculated as 1/(number of distinct values). The Query Optimizer uses densities to enhance cardinality estimates for queries that return multiple columns from the same table or indexed view. As density decreases, selectivity of a value increases. For example, in a table representing cars, many cars have the same manufacturer, but each car has a unique vehicle identification number (VIN). An index on the VIN is more selective than an index on the manufacturer, because VIN has lower density than manufacturer.

> **Note**
> Frequency is information about the occurrence of each distinct value in the first key column of the statistics object, and is calculated as `row count * density`. A maximum frequency of 1 can be found in columns with unique values.

The density vector contains one density for each prefix of columns in the statistics object. For example, if a statistics object has the key columns `CustomerId`, `ItemId`, and `Price`, density is calculated on each of the following column prefixes.

| Column prefix | Density calculated on |
| --- | --- |
| (`CustomerId`) | Rows with matching values for `CustomerId` |
| (`CustomerId`, `ItemId`) | Rows with matching values for `CustomerId` and `ItemId` |
| (`CustomerId`, `ItemId`, `Price`) | Rows with matching values for `CustomerId`, `ItemId`, and `Price` |

### Filtered statistics

Filtered statistics can improve query performance for queries that select from well-defined subsets of data. Filtered statistics use a filter predicate to select the subset of data that is included in the statistics. Well-designed filtered statistics can improve the query execution plan compared with full-table statistics. For more information about the filter predicate, see [CREATE STATISTICS](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-statistics-transact-sql). For more information about when to create filtered statistics, see the [When to Create Statistics](#CreateStatistics) section in this article.
