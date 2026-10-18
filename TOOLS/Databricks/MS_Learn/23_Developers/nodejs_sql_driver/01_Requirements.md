---
id: "TOOLS/Databricks/MS_Learn/23_Developers/nodejs_sql_driver/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL Driver for Node.js - Requirements

[← overview](<_index.md>) · [Authentication →](<02_Authentication.md>) · section 1/13 of [Databricks SQL Driver for Node.js](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/13)** - Demonstrates how to use the Databricks SQL Driver for Node.js, a Node.js library that allows you to run SQL commands on Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- A development machine running Node.js, version 14 or higher. To print the installed version of Node.js, run the command `node -v`. To install and use different versions of Node.js, you can use tools such as [Node Version Manager (nvm)](https://github.com/nvm-sh/nvm).
- Node Package Manager (`npm`). Later versions of Node.js already include `npm`. To check whether `npm` is installed, run the command `npm -v`. To install `npm` if needed, you can follow instructions such as the ones at [Download and install npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm).
- The [@databricks/sql](https://www.npmjs.com/package/@databricks/sql) package from [npm](https://www.npmjs.com/). To install the `@databricks/sql` package in your Node.js project as a dependency, use `npm` to run the following command from within the same directory as your project:

  ```bash
  npm i @databricks/sql
  ```
- If you want to install and use [TypeScript](https://www.typescriptlang.org/) in your Node.js project as `devDependencies`, use `npm` to run the following commands from within the same directory as your project:

  ```bash
  npm i -D typescript
  npm i -D @types/node
  ```
- An existing [cluster](<../../18_Compute/configure/_index.md>) or [SQL warehouse](<../../18_Compute/sql_warehouse.md>).
- The **Server Hostname** and **HTTP Path** value for the existing cluster or SQL warehouse.

  - [Get these values for a cluster](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).
  - [Get these values for a SQL warehouse](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).
