---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/basics/02_Import_data_types"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/pyspark/basics"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# PySpark basics - Import data types

[← Upload data](<01_Upload_data.md>) · [Create a DataFrame →](<03_Create_a_DataFrame.md>) · section 2/6 of [PySpark basics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Discover everything you need to know to quickly start using PySpark.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/pyspark/basics](https://learn.microsoft.com/en-us/azure/databricks/pyspark/basics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Many PySpark operations require that you use SQL functions or interact with native Spark types. Either directly import only the functions and types that you need, or to avoid overriding Python built-in functions, import these modules using a common alias.

```python
# import select functions and types
from pyspark.sql.types import IntegerType, StringType
from pyspark.sql.functions import floor, round

# import modules using an alias
import pyspark.sql.types as T
import pyspark.sql.functions as F
```

For a comprehensive list of data types, see [PySpark Data Types](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/datatypes).

For a comprehensive list of PySpark SQL functions, see [PySpark Functions](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/).
