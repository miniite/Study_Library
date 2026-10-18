---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/http/01_Region_availability_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/http"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to external HTTP services - Region availability + Requirements

[← overview](<_index.md>) · [Authentication methods for external services →](<02_Authentication_methods_for_externa.md>) · section 1/6 of [Connect to external HTTP services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to create a Unity Catalog connection to an external HTTP service and send authenticated requests from Azure Databricks using the HTTP connection proxy.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/http](https://learn.microsoft.com/en-us/azure/databricks/query-federation/http); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Region availability

Unity Catalog HTTP connections are only available in regions where Model Serving is supported. See [Model serving features availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#azure-model-serving).

Workspace requirements:

- Workspace enabled for Unity Catalog. Workspaces created after November 9, 2023 are enabled for Unity Catalog automatically, including automatic metastore provisioning. You don't need to create a metastore manually unless your workspace predates automatic enablement and hasn't been enabled for Unity Catalog. See [Get started with Unity Catalog](<../../27_Unity_Catalog/get_started.md>).

Compute requirements:

- Azure Databricks compute must use Databricks Runtime 15.4 LTS or above and **Standard** or **Dedicated** access mode.
- SQL warehouses must be pro or serverless and must use 2023.40 or above.

Permissions required:

- To create a connection, you must be a metastore admin or a user with the `CREATE CONNECTION` privilege on the Unity Catalog metastore attached to the workspace. In workspaces that were enabled for Unity Catalog automatically, workspace admins have the `CREATE CONNECTION` privilege by default.

Additional permission requirements are specified in each task-based section that follows.

- Set up authentication to the external service using one of the following methods:
  - **Bearer token**: Obtain a bearer token for simple token-based authentication.
  - **Dynamic Client Registration (DCR)**: Automatically discover and register OAuth credentials using the [RFC 7591](https://datatracker.ietf.org/doc/html/rfc7591) protocol. Each user authenticates individually.
  - **OAuth 2.0 Machine-to-Machine**: Create and configure an app to enable machine-to-machine authentication.
  - **OAuth 2.0 User-to-Machine Shared**: Authenticate with user interaction to share access between service identity and machine.
  - **OAuth 2.0 User-to-Machine Per User**: Authenticate with per user interaction to access between user identity and machine.
