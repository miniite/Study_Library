---
id: "TOOLS/Databricks/MS_Learn/23_Developers/udtf_unity_catalog/05_Practical_examples_Example_Re_impl"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/udtf-unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Python user-defined table functions (UDTFs) in Unity Catalog - Practical examples - Example: Re-implementing `explode`

[← Environment isolation](<04_Environment_isolation.md>) · [Practical examples - Example: IP address geolocation via REST API →](<06_Practical_examples_Example_IP_addr.md>) · section 5/11 of [Python user-defined table functions (UDTFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/11)** - Learn how to register Python user-defined table functions (UDTFs) in Unity Catalog on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/udtf-unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/udf/udtf-unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

While Spark provides a built-in `explode` function, creating your own version demonstrates the fundamental UDTF pattern of taking a single input and producing multiple output rows.

```sql
CREATE OR REPLACE FUNCTION my_explode(arr ARRAY<STRING>)
RETURNS TABLE (element STRING)
LANGUAGE PYTHON
HANDLER 'MyExplode'
DETERMINISTIC
AS $$
class MyExplode:
    def eval(self, arr):
        if arr is None:
            return
        for element in arr:
            yield (element,)
$$;
```

Use the function directly in a SQL query:

```sql
SELECT element FROM my_explode(array('apple', 'banana', 'cherry'));
```

```output
+---------+
| element |
+---------+
| apple   |
| banana  |
| cherry  |
+---------+
```

Or apply it to existing table data with a [`LATERAL` join](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-join):

```sql
SELECT s.*, e.element
FROM my_items AS s,
LATERAL my_explode(s.items) AS e;
```
