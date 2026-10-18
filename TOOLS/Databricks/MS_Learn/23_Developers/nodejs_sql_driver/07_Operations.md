---
id: "TOOLS/Databricks/MS_Learn/23_Developers/nodejs_sql_driver/07_Operations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL Driver for Node.js - Operations

[← Sessions](<06_Sessions.md>) · [Fetch chunks of data →](<08_Fetch_chunks_of_data.md>) · section 7/13 of [Databricks SQL Driver for Node.js](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/13)** - Demonstrates how to use the Databricks SQL Driver for Node.js, a Node.js library that allows you to run SQL commands on Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As described in [Sessions](#sessions), `IOperation` objects that are returned by `IDBSQLSession` session methods in the [API Reference](#api-reference) are not fully populated. The related server operation might still be in progress, such as waiting for the Databricks SQL warehouse to start, running the query, or fetching the data. The `IOperation` class hides these details from users. For example, methods such `fetchAll`, `fetchChunk`, and `getSchema` wait internally for operations to complete and then return results. You can use the `IOperation.finished()` method to explicitly wait for operations to complete. These methods take a callback that is periodically called while waiting for operations to complete. Setting the `progress` option to `true` attempts to request extra progress data from the server and pass it to that callback.

The `close` and `cancel` methods can be called at any time. When called, they immediately invalidate the `IOperation` object; all pending calls such as `fetchAll`, `fetchChunk`, and `getSchema` are immediately canceled and an error is returned. In some cases, the server operation might have already completed and the `cancel` method affects only the client.

The `fetchAll` method calls `fetchChunk` internally and collects all of the data into an array. While this is convenient, it might cause out of memory errors when used on large datasets. `fetchAll` options are typically passed to `fetchChunk`.
