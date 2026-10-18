---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/async/03_Async_state_and_timer_operations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/async"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Asynchronous processing with transformWithState (Beta) - Async state and timer operations

[← Run a query with an async processor](<02_Run_a_query_with_an_async_processo.md>) · [Optimize with async programming patterns →](<04_Optimize_with_async_programming_pa.md>) · section 3/4 of [Asynchronous processing with transformWithState (Beta)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Use asynchronous processing with the Python transformWithState API to run state operations concurrently for higher throughput on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/async](https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/async); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In an `AsyncStatefulProcessor`, state variable and timer operations that read or write values are asynchronous. Most of these operations return a single result that you retrieve with `await`. Operations that return a collection instead return an async iterator that you consume with `async for`. For an introduction to `async`/`await` and asynchronous iterators in Python, see the [Python asyncio documentation](https://docs.python.org/3/library/asyncio-task.html).

The following table lists operations that return a single result which you can retrieve with `await`:

| Class | Operations that use `await` |
| --- | --- |
| `AsyncValueState` | `exists`, `get`, `update`, `clear` |
| `AsyncMapState` | `exists`, `getValue`, `containsKey`, `updateValue`, `removeKey`, `clear` |
| `AsyncListState` | `exists`, `put`, `appendValue`, `appendList`, `clear` |
| `AsyncStatefulProcessorHandle` | `registerTimer`, `deleteTimer` |

The following table lists operations that return an async iterator which you can retrieve with `async for`:

| Class | Operations that use `async for` |
| --- | --- |
| `AsyncMapState` | `iterator`, `keys`, `values` |
| `AsyncListState` | `get` |
| `AsyncStatefulProcessorHandle` | `listTimers` |

### Example: `async for`

For example, to read the values in an `AsyncListState`, iterate with `async for` as in the following code:

```python
total = 0
async for value in self.items.get():
  total += value[0]
```

The methods that create state objects and delete state variables remain synchronous: `getValueState`, `getMapState`, `getListState`, and `deleteIfExists`.

For a description of each state type, see [Custom state types](<../stateful_applications/_index.md>).
