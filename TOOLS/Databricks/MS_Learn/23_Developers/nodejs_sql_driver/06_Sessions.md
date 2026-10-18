---
id: "TOOLS/Databricks/MS_Learn/23_Developers/nodejs_sql_driver/06_Sessions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL Driver for Node.js - Sessions

[← Query tags example](<05_Query_tags_example.md>) · [Operations →](<07_Operations.md>) · section 6/13 of [Databricks SQL Driver for Node.js](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/13)** - Demonstrates how to use the Databricks SQL Driver for Node.js, a Node.js library that allows you to run SQL commands on Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

All `IDBSQLSession` methods that return `IOperation` objects in the [API Reference](#api-reference) have the following common parameters that affect their behavior:

- Setting `runAsync` to `true` starts asynchronous mode. `IDBSQLSession` methods put operations into the queue and return as quickly as possible. The current state of the returned `IOperation` object might vary, and the client is responsible for checking its status before using the returned `IOperation`. See [Operations](#operations). Setting `runAsync` to `false` means that `IDBSQLSession` methods wait for operations to complete. Databricks recommends always setting `runAsync` to `true`.
- Setting `maxRows` to a non-null value enables direct results. With direct results, the server tries to wait for operations to complete and then fetches a portion of the data. Depending on how much work the server was able to complete within the defined time, `IOperation` objects return in some intermediate state instead of in some pending state. Very often all the metadata and query results are returned within a single request to the server. The server uses `maxRows` to determine how many records it can return immediately. However, the actual chunk may be of a different size; see `IDBSQLSession.fetchChunk`. Direct results are enabled by default. Databricks recommends against disabling direct results.

## Session configuration

You can pass session configuration parameters when opening a session using the `configuration` object in the `openSession` method. These parameters affect the behavior of all operations within that session.

Common session configuration parameters include:

- `query_tags`: Attach key-value tags to SQL queries for tracking and analytics. For more information, see [Query tags example](#query-tags-example).
- `ansi_mode`: Controls ANSI SQL compliance mode (`'true'` or `'false'`)
- `timezone`: Sets the session timezone (e.g., `'UTC'`, `'America/New_York'`)
