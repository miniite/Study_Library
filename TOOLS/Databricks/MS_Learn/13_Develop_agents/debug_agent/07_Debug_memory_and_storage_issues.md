---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/debug_agent/07_Debug_memory_and_storage_issues"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/debug-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Debug a custom code agent - Debug memory and storage issues

[← Debug authentication errors](<06_Debug_authentication_errors.md>) · [overview ↑](<_index.md>) · section 7/7 of [Debug a custom code agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn how to debug common issues when deploying agents on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/debug-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/debug-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For agents using Lakebase for memory storage, the following issues are common:

| **Error** | **Cause** | **Solution** |
| --- | --- | --- |
| `relation 'store' does not exist` | Memory tables not initialized | Run `await store.setup()` locally before deploying to create required tables |
| `Unable to resolve :re[LKB] instance` | Wrong instance name or incorrect configuration | Verify `LAKEBASE_INSTANCE_NAME` uses `value` (not `valueFrom`) in `app.yaml` and matches the `instance_name` in `databricks.yml` |
| `permission denied for table store` | Missing Lakebase permissions | Add a `database` resource in `databricks.yml` with `permission: 'CAN_CONNECT_AND_CREATE'` |
| Memory not persisting across conversations | Different `user_id` per request | Ensure you pass a consistent `user_id` in `custom_inputs` for each user |

Example Lakebase resource configuration:

```yaml
resources:
  apps:
    my_agent:
      resources:
        - name: 'memory_database'
          database:
            instance_name: '<lakebase-instance-name>'
            database_name: 'postgres'
            permission: 'CAN_CONNECT_AND_CREATE'
```

Before deploying an agent with memory, initialize the tables locally:

```python
import asyncio
from databricks_langchain import AsyncDatabricksStore

async def setup_memory():
    async with AsyncDatabricksStore(
        instance_name='your-lakebase-instance',
        embedding_endpoint='databricks-gte-large-en',
        embedding_dims=1024,
    ) as store:
        await store.setup()

asyncio.run(setup_memory())
```
