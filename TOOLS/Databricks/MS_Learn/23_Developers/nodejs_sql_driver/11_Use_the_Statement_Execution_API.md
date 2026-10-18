---
id: "TOOLS/Databricks/MS_Learn/23_Developers/nodejs_sql_driver/11_Use_the_Statement_Execution_API"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL Driver for Node.js - Use the Statement Execution API

[← Configure logging](<10_Configure_logging.md>) · [Testing →](<12_Testing.md>) · section 11/13 of [Databricks SQL Driver for Node.js](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/13)** - Demonstrates how to use the Databricks SQL Driver for Node.js, a Node.js library that allows you to run SQL commands on Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Databricks SQL Driver for Node.js can connect using the [Statement Execution API](https://docs.databricks.com/api/statement-execution/v1/statement-execution), a REST-based execution path, instead of the default Thrift protocol. You must use this path to connect to [Lakehouse Real-Time](<../../18_Compute/real_time/_index.md>) compute.

The connector ships prebuilt native binaries for common platforms. `npm install` selects the right one for your platform automatically:

```shell
npm install @databricks/sql
```

When you connect, pass `useKernel: true`:

```javascript
const { DBSQLClient } = require('@databricks/sql');
const client = new DBSQLClient();
await client.connect({ host, path, token, useKernel: true });
const session = await client.openSession();
const operation = await session.executeStatement('SELECT 1');
console.log(await operation.fetchAll());
```

Note

This execution path is only used when you set `useKernel: true`. Otherwise, the driver behaves as in previous versions. Some operations are not yet supported on this path and raise a "not supported" error.
