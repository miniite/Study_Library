---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/api_usage/01_Authentication"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/api-usage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase API guide - Authentication

[← overview](<_index.md>) · [Available endpoints →](<02_Available_endpoints.md>) · section 1/3 of [Lakebase API guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Overview of the Lakebase API for managing projects programmatically using the REST API, Databricks CLI, and Databricks SDKs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/api-usage](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/api-usage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Lakebase API uses **workspace-level OAuth authentication** for managing project infrastructure (creating projects, configuring settings, etc.).

Note

**Two types of connectivity**: This API is for **platform management** (creating projects, branches, computes). For **database access** (connecting to query data):

- **SQL clients** (psql, pgAdmin, DBeaver): Use Lakebase OAuth tokens or Postgres passwords. See [Authentication](<../authentication/_index.md>).
- **Data API** (RESTful HTTP): Use Lakebase OAuth tokens. See [Data API](<../data_api/_index.md>).
- **Programming language drivers** (psycopg, SQLAlchemy, JDBC): Use Lakebase OAuth tokens or Postgres passwords. See [Quickstart](<../connect_overview.md>).

For a complete explanation of these two authentication layers, see [Authentication architecture](<../manage_project_permissions/01_Authentication_architecture.md#authentication-architecture>).

### Set up authentication

Authenticate using the Databricks CLI:

```bash
databricks auth login --host https://your-workspace.cloud.databricks.com
```

Follow the browser prompts to log in. The CLI caches your OAuth token at `~/.databricks/token-cache.json`.

Then choose your access method:

#### Python SDK

The SDK uses unified authentication and automatically handles OAuth tokens:

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()
```

#### Java SDK

The SDK uses unified authentication and automatically handles OAuth tokens:

```java
import com.databricks.sdk.WorkspaceClient;

WorkspaceClient w = new WorkspaceClient();
```

#### CLI

Commands automatically use the cached token:

```bash
databricks postgres list-projects
```

#### curl

Generate a token and set your workspace URL for direct API calls. The curl examples throughout the Lakebase docs assume these two environment variables:

```bash
export WORKSPACE="https://your-workspace.cloud.databricks.com"
export DATABRICKS_TOKEN=$(databricks auth token | jq -r .access_token)

curl -X GET "$WORKSPACE/api/2.0/postgres/projects" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}"
```

OAuth tokens expire after one hour. Regenerate as needed.

For more details, see [Authorize user access to Databricks with OAuth](<../../23_Developers/oauth_u2m/_index.md>).
