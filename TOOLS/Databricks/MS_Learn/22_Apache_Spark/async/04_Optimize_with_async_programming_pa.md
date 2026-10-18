---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/async/04_Optimize_with_async_programming_pa"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/async"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Asynchronous processing with transformWithState (Beta) - Optimize with async programming patterns

[← Async state and timer operations](<03_Async_state_and_timer_operations.md>) · [overview ↑](<_index.md>) · section 4/4 of [Asynchronous processing with transformWithState (Beta)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Use asynchronous processing with the Python transformWithState API to run state operations concurrently for higher throughput on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/async](https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/async); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Asynchronous processing is useful when your logic waits on external operations, such as network requests. Instead of waiting for each request in sequence, use `asyncio` to run the requests concurrently and reduce idle time.

### Example: run concurrent requests with `asyncio.gather`

The following example uses `asyncio.gather` to fire all per-row HTTP requests concurrently and wait for them to complete, then stores the maximum score in state. Define the processor as in the following code:

```python
import asyncio
import aiohttp
from pyspark.sql import Row
from pyspark.sql.streaming import AsyncStatefulProcessor

class HttpScoreRowGatherProcessor(AsyncStatefulProcessor):
  async def init(self, handle):
    self._score_state = handle.getValueState("last_score", "score double")
    self._session = aiohttp.ClientSession()

  async def _fetch_score(self, row) -> float:
    async with self._session.get(
      f"https://api.example.com/score/{row.event_id}"
    ) as resp:
      return (await resp.json())["score"]

  async def handleInputRows(self, key, rows, timerValues):
    user_id = key[0]
    scores = await asyncio.gather(*[self._fetch_score(row) for row in rows])

    max_score = max(scores)
    await self._score_state.update((max_score,))
    yield Row(user_id=user_id, score=max_score)

  async def close(self):
    await self._session.close()
```
