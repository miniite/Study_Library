---
id: "TOOLS/Databricks/MS_Learn/19_Apps/configure_env"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/configure-env"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up your Databricks Apps workspace and development environment

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/configure-env)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure workspace and development environment requirements before you develop an app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/configure-env](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/configure-env); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To build, deploy, and run Databricks apps, your environment must meet specific prerequisites. These include requirements for both your Azure Databricks workspace and your local development environment.

### Set up your Azure Databricks workspace

To deploy and run apps in your Azure Databricks workspace, make sure it meets the following requirements:

- The workspace is located in a region that supports serverless compute, as Databricks Apps relies on this infrastructure. See [Serverless availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#serverless-azure).
- The network configuration (such as VPC firewall rules or egress controls) allows outbound access to the `*.databricksapps.com` domain.

### Set up your development environment

All apps require Databricks CLI version 0.229.0 or above, configured to access your workspace. To install or update the CLI, see [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install). Azure Databricks recommends using [OAuth user-to-machine (U2M) authentication](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication#u2m-auth).

You can develop apps using Python, Node.js, or a hybrid architecture that combines both. Install the following tools based on the languages your app uses.

#### Python

If you're creating your app using Python, your development environment must meet the following requirements.

- Python version 3.11 or above installed.
- [Databricks SDK for Python](<../23_Developers/sdk_python/_index.md>) installed. Install with:

  ```
  pip3 install databricks-sdk
  ```
- (Optional) [Databricks SQL Connector for Python](<../23_Developers/python_sql_connector/_index.md>) installed, if your app needs to access Databricks SQL. Install with:

  ```
  pip3 install databricks-sql-connector
  ```

#### Node.js

If you're creating your app using Node.js, your development environment must meet the following requirements.

- Node.js version 22.16 or above installed.
- (Optional) [Databricks SQL Driver for Node.js](<../23_Developers/nodejs_sql_driver/_index.md>) installed, if your app needs to access Databricks SQL. Install with:

  ```
  npm i @databricks/sql
  ```
