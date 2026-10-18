---
id: "TOOLS/Databricks/MS_Learn/23_Developers/nodejs_sql_driver/08_Fetch_chunks_of_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL Driver for Node.js - Fetch chunks of data

[← Operations](<07_Operations.md>) · [Manage files in Unity Catalog volumes →](<09_Manage_files_in_Unity_Catalog_volu.md>) · section 8/13 of [Databricks SQL Driver for Node.js](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/13)** - Demonstrates how to use the Databricks SQL Driver for Node.js, a Node.js library that allows you to run SQL commands on Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Fetching data chunks uses the following code pattern:

```javascript
do {
  const chunk = await operation.fetchChunk();
  // Process the data chunk.
} while (await operation.hasMoreRows());
```

The `fetchChunk` method in the [API Reference](#api-reference) processes data in small portions to reduce memory consumption. `fetchChunk` first waits for operations to complete if they have not already completed, then calls a callback during the wait cycle, and then fetches the next data chunk.

You can use the `maxRows` option to specify the desired chunk size. However, the returned chunk might have a different size, smaller or even sometimes larger. `fetchChunk` does not attempt to prefetch data internally, in order to slice it into the requested portions. It sends the `maxRows` option to then server and returns whatever the server returns. Do not confuse this `maxRows` option with the one in `IDBSQLSession`. `maxRows` passed to `fetchChunk` defines the size of each chunk and does not do anything else.
