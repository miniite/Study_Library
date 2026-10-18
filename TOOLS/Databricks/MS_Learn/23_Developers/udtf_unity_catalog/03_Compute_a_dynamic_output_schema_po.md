---
id: "TOOLS/Databricks/MS_Learn/23_Developers/udtf_unity_catalog/03_Compute_a_dynamic_output_schema_po"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/udtf-unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Python user-defined table functions (UDTFs) in Unity Catalog - Compute a dynamic output schema (polymorphic UDTFs)

[← Table arguments](<02_Table_arguments.md>) · [Environment isolation →](<04_Environment_isolation.md>) · section 3/11 of [Python user-defined table functions (UDTFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/11)** - Learn how to register Python user-defined table functions (UDTFs) in Unity Catalog on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/udtf-unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/udf/udtf-unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Polymorphic UC UDTFs require Databricks Runtime 18.1 and above.

A polymorphic UDTF determines its output schema dynamically at query time using a static `analyze()` method, rather than declaring columns upfront. To create one, use `RETURNS TABLE` without column definitions and define an `analyze()` method on the handler class.

The following example extracts caller-specified fields from a JSON string, returning different columns depending on the `fields` argument:

```sql
CREATE OR REPLACE FUNCTION extract_fields(json_str STRING, fields STRING)
RETURNS TABLE
LANGUAGE PYTHON
HANDLER 'ExtractFields'
AS $$
class ExtractFields:
    @staticmethod
    def analyze(json_str, fields):

        # Build the output schema from the requested field names
        from pyspark.sql.types import StructType, StructField, StringType
        from pyspark.sql.udtf import AnalyzeResult
        col_names = [f.strip() for f in fields.value.split(",")]
        return AnalyzeResult(
            StructType([StructField(name, StringType()) for name in col_names])
        )

    def eval(self, json_str: str, fields: str):
        # Parse the JSON and yield only the requested fields
        import json
        data = json.loads(json_str)
        col_names = [f.strip() for f in fields.split(",")]
        yield tuple(data.get(name) for name in col_names)
$$;

-- Extract the name and city
SELECT * FROM extract_fields(
  '{"name": "Alice", "age": 30, "city": "Seattle"}',
  'name, city'
);
```

```output
+-------+---------+
| name  | city    |
+-------+---------+
| Alice | Seattle |
+-------+---------+
```

### Define the `analyze` method

The handler class must include a `@staticmethod` method named `analyze` that accepts the same arguments as the UDTF and returns an `AnalyzeResult` describing the output schema. Azure Databricks calls `analyze()` at query planning time to resolve the schema before executing the function.

Each parameter of `analyze` is an instance of the `AnalyzeArgument` class:

| Field | Description |
| --- | --- |
| `dataType` | The type of the input argument as a `DataType`. For input table arguments, this is a `StructType` representing the table's columns. |
| `value` | The value of the input argument as an `Optional[Any]`. This is `None` for table arguments or non-constant expressions. |
| `isTable` | Whether the input argument is a table argument as a `BooleanType`. |
| `isConstantExpression` | Whether the input argument is a constant-foldable expression as a `BooleanType`. |

The `analyze` method returns an instance of the `AnalyzeResult` class:

| Field | Description |
| --- | --- |
| `schema` | The schema of the result table as a `StructType`. |
| `withSinglePartition` | If `True`, sends all input rows to the same UDTF class instance. |
| `partitionBy` | If non-empty, partitions input rows by the specified expressions so that each unique combination is processed by a separate UDTF instance. |
| `orderBy` | If non-empty, specifies an ordering of rows within each partition. |
| `select` | If non-empty, specifies which columns from the input TABLE argument the UDTF receives. |

Warning

For Unity Catalog polymorphic UDTFs, you must place all imports inside the `analyze()` method body. Top-level imports are not available in the Unity Catalog sandbox environment.

### Forward state from `analyze` to `eval`

The `analyze` method runs once at query planning time, so you can use it to pre-process constant arguments, parse configurations, or build lookups. To forward those results to `eval`, create a `@dataclass` subclass of `AnalyzeResult` with custom fields, return it from `analyze`, and accept it in the `__init__` method. This avoids repeating expensive work for every row.

The following example resolves a language code to a full language name once in `analyze` and forwards it, so `eval` can tag each row without repeating the lookup:

```sql
CREATE OR REPLACE FUNCTION tag_language(t TABLE, lang_code STRING)
RETURNS TABLE
LANGUAGE PYTHON
HANDLER 'TagLanguage'
AS $$
class TagLanguage:
    @staticmethod
    def analyze(t, lang_code):
        from dataclasses import dataclass
        from pyspark.sql.types import StructType, StructField, StringType
        from pyspark.sql.udtf import AnalyzeResult

        @dataclass
        class LangResult(AnalyzeResult):
            language: str = ""

        # Resolve the language code to a full name once during planning
        languages = {"en": "English", "es": "Spanish", "fr": "French", "de": "German"}
        return LangResult(
            schema=StructType([
                StructField("text", StringType()),
                StructField("language", StringType())
            ]),
            language=languages.get(lang_code.value, "Unknown")
        )

    def __init__(self, result):
        self._language = result.language

    def eval(self, row, lang_code: str):
        # Tag each row with the pre-resolved language name
        yield (row['text'], self._language)
$$;

SELECT * FROM tag_language(
  TABLE(VALUES ('Hola mundo'), ('Buenos días') t(text)),
  'es'
);
```

```output
+-------------+----------+
| text        | language |
+-------------+----------+
| Hola mundo  | Spanish  |
| Buenos días | Spanish  |
+-------------+----------+
```

For more patterns and details on forwarding state, see [Forward state to future `eval` calls](<../python_udtf/03_Compute_a_dynamic_schema_at_functi.md#forward-state-to-future-eval-calls>).

### Specify partitioning from the `analyze` method

When a polymorphic UDTF accepts a table argument, the `analyze` method can control how input rows are distributed across UDTF instances by setting `partitionBy`, `orderBy`, `withSinglePartition`, and `select` on the `AnalyzeResult`. This eliminates the need for callers to specify `PARTITION BY` or `ORDER BY` in SQL.

For the full partitioning API and examples, see [Specify a partitioning of the input rows from the `analyze` method](<../python_udtf/05_Pass_table_arguments_to_a_UDTF.md#specify-a-partitioning-of-the-input-rows-from-the-analyze-method>).
