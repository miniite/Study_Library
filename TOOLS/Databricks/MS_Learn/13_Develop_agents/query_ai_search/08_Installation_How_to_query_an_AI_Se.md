---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/query_ai_search/08_Installation_How_to_query_an_AI_Se"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query an AI Search index - Installation + How to query an AI Search index - Use filters on queries

[← Installation + How to query an AI Search index - Pagination](<07_Installation_How_to_query_an_AI_Se.md>) · [Installation + How to query an AI Search index - Search selected text columns, sort results, and return aggregations (Beta) →](<09_Installation_How_to_query_an_AI_Se.md>) · section 8/12 of [Query an AI Search index](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/12)** - Query a Databricks AI Search index with the Python SDK, REST API, or SQL using ANN, hybrid, or full-text search, plus filters, pagination, and reranking.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search](https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A query can define filters based on any indexed column in the Delta table. `similarity_search` returns only rows that match the specified filters.

The following table lists the supported filters.

Note

For storage-optimized endpoints, results are overfetched. If you set `num_results` to `k`, more than `k` results are fetched, and the filter is applied to the fetched results. It is possible that no results will be returned even if there are results in the dataset that match the filter condition, if the score of these documents are not among the top.

| Filter operator | Behavior | Examples |
| --- | --- | --- |
| `NOT` | **Standard**: Negates the filter. The key must end with “NOT”. For example, “color NOT” with value “red” matches documents where the color is not red. **Storage-optimized**: See [`!=` (bangeq sign) operator](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/bangeqsign). | **Standard**: `{"id NOT": 2}` `{“color NOT”: “red”}` **Storage-optimized**: `"id != 2" "color != 'red'"` |
| `<` | **Standard**: Checks if the field value is less than the filter value. The key must end with  `<`. For example, `price <` with value 200 matches documents where the price is less than 200. **Storage-optimized**: See [`<` (lt sign) operator](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ltsign). | **Standard**: `{"id <": 200}` **Storage-optimized**: `"id < 200"` |
| `<=` | **Standard**: Checks if the field value is less than or equal to the filter value. The key must end with  `<=`. For example, `price <=` with value 200 matches documents where the price is less than or equal to 200. **Storage-optimized**: See [`<=` (lt eq sign) operator](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/lteqsign). | **Standard**: `{"id <=": 200}` **Storage-optimized**: `"id <= 200"` |
| `>` | **Standard**: Checks if the field value is greater than the filter value. The key must end with  `\>`. For example, `price \>` with value 200 matches documents where the price is greater than 200. **Storage-optimized**: See [`>` (gt sign) operator](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/gtsign). | **Standard**: `{"id >": 200}` **Storage-optimized**: `"id > 200"` |
| `>=` | **Standard**: Checks if the field value is greater than or equal to the filter value. The key must end with  `\>=`. For example, `price \>=` with value 200 matches documents where the price is greater than or equal to 200. **Storage-optimized**: See [`>=` (gt eq sign) operator](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/gteqsign). | **Standard**: `{"id >=": 200}` **Storage-optimized**: `"id >= 200"` |
| `OR` | **Standard**: Checks if the field value matches any of the filter values. The key must contain `OR` to separate multiple subkeys. For example, `color1 OR color2` with value `["red", "blue"]` matches documents where either `color1` is `red` or `color2` is `blue`. **Storage-optimized**: See [`or` operator](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/or). | **Standard**: `{"color1 OR color2": ["red", "blue"]}` **Storage-optimized**: `"color1 = 'red' OR color2 = 'blue'"` |
| `LIKE` | **Standard**: Matches whitespace-separated tokens in a string. **Storage-optimized**: See [`like` operator](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/like). | See [Notes on usage of `LIKE`](#like). |
| No filter operator specified | **Standard**: Filter checks for an exact match. If multiple values are specified, it matches any of the values. **Storage-optimized**: See [`=` (eq sign) operator](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/eqsign) and [`in` predicate](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/in). | **Standard**: `{"id": 200}` `{"id": [200, 300]}` **Storage-optimized**: `"id = 200"` `"id IN (200, 300)"` |
| `to_timestamp` (storage-optimized endpoints only) | **Storage-optimized**: Filter on a timestamp. See [`to_timestamp` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/to_timestamp) | **Storage-optimized**: `"date > TO_TIMESTAMP('1995-01-01')"` |

#### Notes on usage of `LIKE`

**`LIKE` examples for standard endpoints**

`{"column LIKE": "apple"}`: matches the strings "apple" and "apple pear" but does not match "pineapple". Note that it does not match "pineapple" even though it contains a substring "apple" – it looks for an exact match over whitespace separated tokens like in "apple pear".

`{"column NOT LIKE": "apple"}` does the opposite. It matches "pineapple" and "pear" but does not match "apple" or "apple pear".

**`LIKE` examples for storage-optimized endpoints**

| Format | Matches |
| --- | --- |
| `"column LIKE 'apple'"` | Equivalent to [`=`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/eqsign) operator. Returns only exact matches. |
| `"column LIKE 'apple%'"` | Returns rows where a prefix matches `apple`, such as `applepie`. |
| `"column LIKE '%apple'"` | Returns rows where a suffix matches `apple`, such as `pineapple`. |
| `"column LIKE '%apple%'"` | Returns rows that have a substring that matches `apple`, such as `pineapplecake`. |

#### Code examples

##### Python SDK standard endpoint

```python
# Match rows where `title` exactly matches `Athena` or `Ares`
results = index.similarity_search(
    query_text="Greek myths",
    columns=["id", "text"],
    filters={"title": ["Ares", "Athena"]},
    num_results=2
    )

# Match rows where `title` or `id` exactly matches `Athena` or `Ares`
results = index.similarity_search(
    query_text="Greek myths",
    columns=["id", "text"],
    filters={"title OR id": ["Ares", "Athena"]},
    num_results=2
    )

# Match only rows where `title` is not `Hercules`
results = index.similarity_search(
    query_text="Greek myths",
    columns=["id", "text"],
    filters={"title NOT": "Hercules"},
    num_results=2
    )
```

##### Python SDK storage-optimized endpoint

```python
# Match rows where `title` exactly matches `Athena` or `Ares`
results = index.similarity_search(
    query_text="Greek myths",
    columns=["id", "text"],
    filters='title IN ("Ares", "Athena")',
    num_results=2
    )

# Match rows where `title` or `id` exactly matches `Athena` or `Ares`
results = index.similarity_search(
    query_text="Greek myths",
    columns=["id", "text"],
    filters='title = "Ares" OR id = "Athena"',
    num_results=2
    )

# Match only rows where `title` is not `Hercules`
results = index.similarity_search(
    query_text="Greek myths",
    columns=["id", "text"],
    filters='title != "Hercules"',
    num_results=2
    )
```

##### REST API

See [POST /api/2.0/vector-search/indexes/{index\_name}/query](https://docs.databricks.com/api/workspace/vectorsearchindexes/queryindex).

#### Filter struct fields and map values

Filter a primitive struct field by using a dot-separated path. Filter a primitive map value by using bracket notation for the map key.

The following examples filter the `age` field in the `profile` struct and the `voltage` key in the `attrs` map:

##### Standard endpoint

```python
results = index.similarity_search(
    query_text="Greek myths",
    columns=["id", "text"],
    filters={"profile.age": 18, "attrs['voltage']": 9},
    num_results=10
)
```

##### Storage-optimized endpoint

```python
results = index.similarity_search(
    query_text="Greek myths",
    columns=["id", "text"],
    filters="profile.age = 18 AND attrs['voltage'] = 9",
    num_results=10
)
```
