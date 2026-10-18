---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/create_ai_search/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/create-ai-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create AI Search endpoints and indexes - Requirements

[← overview](<_index.md>) · [Create an AI Search endpoint →](<02_Create_an_AI_Search_endpoint.md>) · section 1/5 of [Create AI Search endpoints and indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Create Databricks AI Search endpoints and indexes using the UI, Python SDK, or REST API, and configure an endpoint to serve the embedding model of your choice.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/create-ai-search](https://learn.microsoft.com/en-us/azure/databricks/ai-search/create-ai-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Unity Catalog enabled workspace.
- Serverless compute enabled. For instructions, see [Connect to serverless compute](<../../18_Compute/serverless.md>).
- For [standard endpoints](<../ai_search/03_Endpoint_options.md#endpoint-options>), the source table must use a change data feed. See [Use change data feed on Azure Databricks](<../../21_Tables/change_data_feed/_index.md>). Tables with [row tracking](<../../21_Tables/row_tracking.md>) enabled use a change data feed automatically, without requiring manual configuration. This applies to Delta Lake tables and managed tables using Iceberg v3 or above.
- To create an AI Search index, you must have CREATE TABLE privileges on the catalog schema where the index will be created.
- To query an index that is owned by another user, you must have additional privileges. See [How to query an AI Search index](<../query_ai_search/_index.md>).

Permission to create and manage AI Search endpoints is configured using access control lists. See [AI Search endpoint ACLs](<../../26_Security_compliance/access_control/_index.md>).

## Installation

To use the AI Search SDK, you must install it in your notebook. Use the following code to install the package:

```
%pip install databricks-ai-search
dbutils.library.restartPython()
```

Then use the following command to import `AISearchClient`:

```
from databricks.ai_search.client import AISearchClient
```

For information about authentication, see [Data protection and authentication](<../ai_search/_index.md>).
