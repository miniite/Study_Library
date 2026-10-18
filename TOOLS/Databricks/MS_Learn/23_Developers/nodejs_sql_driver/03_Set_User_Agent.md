---
id: "TOOLS/Databricks/MS_Learn/23_Developers/nodejs_sql_driver/03_Set_User_Agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL Driver for Node.js - Set User-Agent

[← Authentication](<02_Authentication.md>) · [Query data →](<04_Query_data.md>) · section 3/13 of [Databricks SQL Driver for Node.js](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/13)** - Demonstrates how to use the Databricks SQL Driver for Node.js, a Node.js library that allows you to run SQL commands on Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following code example demonstrates how to set the User-Agent application `product_name` for usage tracking.

### JavaScript

```javascript
const { DBSQLClient } = require('@databricks/sql');

const client = new DBSQLClient();
client.connect({
  host: process.env.DATABRICKS_SERVER_HOSTNAME,
  path: process.env.DATABRICKS_HTTP_PATH,
  token: process.env.DATABRICKS_TOKEN,
  userAgentEntry: 'product_name',
});
```
