---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/async/01_Implement_an_AsyncStatefulProcesso"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/async"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Asynchronous processing with transformWithState (Beta) - Implement an `AsyncStatefulProcessor`

[← overview](<_index.md>) · [Run a query with an async processor →](<02_Run_a_query_with_an_async_processo.md>) · section 1/4 of [Asynchronous processing with transformWithState (Beta)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Use asynchronous processing with the Python transformWithState API to run state operations concurrently for higher throughput on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/async](https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/async); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To convert a synchronous `StatefulProcessor` to an `AsyncStatefulProcessor`, make the following changes:

- Define the API methods (`init`, `close`, `handleInputRows`, `handleExpiredTimer`, and `handleInitialState`) with the `async def` keyword.
- Read and update state and timer values with `await`, or run them using Python's `asyncio` library. This applies to state operations such as `valueState.get()` and to timer operations such as `registerTimer`. Creating state objects, such as `handle.getValueState`, remains synchronous.

The following considerations apply to asynchronous processing:

- If your application stores data in member variables or in external systems, Databricks recommends that you rewrite logic to be safe for concurrent execution. Because `handleInputRows` and `handleExpiredTimer` can run concurrently across grouping keys, interleaved runs must not corrupt shared data. Most applications already meet this requirement.
- Databricks recommends that you don't catch or suppress errors from state operations. Apache Spark handles these errors for you. If a state operation fails, Apache Spark fails the task and retries it.
  - In an `AsyncStatefulProcessor`, state operation errors are managed for you and never surfaced to your code.
  - In a synchronous `StatefulProcessor`, state operation errors are raised in your code, but suppressing them can compromise data correctness.

### Example: count rows for each grouping key

The following example defines an `AsyncCountProcessor` that counts the number of rows for each grouping key. The `value_schema` variable defines the schema of the `ValueState` that stores the running count. Compared to a synchronous `StatefulProcessor`, the changes are the `async def` keyword on each method and `await` on the state read and update operations. The call to `getValueState` in `init` remains synchronous. Define the processor as in the following code:

```python
from pyspark.sql import Row
from pyspark.sql.streaming import AsyncStatefulProcessor, AsyncStatefulProcessorHandle
from pyspark.sql.types import StructType, StructField, LongType

value_schema = StructType([StructField("count", LongType(), True)])

class AsyncCountProcessor(AsyncStatefulProcessor):
  async def init(self, handle: AsyncStatefulProcessorHandle) -> None:
    self.count = handle.getValueState("count", value_schema)

  async def handleInputRows(self, key, rows, timerValues):
    total = (await self.count.get() or (0,))[0]
    for _ in rows:
      total += 1
    await self.count.update((total,))
    yield Row(action=key[0], count=total)

  async def close(self) -> None:
    pass
```
