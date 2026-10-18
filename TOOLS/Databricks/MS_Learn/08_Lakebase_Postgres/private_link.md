---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/private_link"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/private-link"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Private Link for Lakebase

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/private-link)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure Private Link for Lakebase: inbound Private Link for workspace traffic, and inbound Private Link for performance-intensive services for Postgres clients connecting from outside the Azure Databricks workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/private-link](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/private-link); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Configuring Private Link for Lakebase keeps all traffic off the public internet. The endpoints you need depend on how your applications connect to Lakebase:

- **Inbound Private Link** is required. It covers Azure Databricks REST API calls and workspace traffic.
- **Inbound Private Link for performance-intensive services** (Service Direct Private Link, port 5432) is required in one case: when your applications connect to Lakebase from outside the Azure Databricks workspace. This applies when they use a Postgres client (such as psql, a Postgres driver, or an ORM) and a regional connection string. Connection strings without a region don't require this endpoint and remain accessible over the standard inbound Private Link. Applications connecting from within the Azure Databricks workspace, such as Azure Databricks Apps or Feature Store connectors, don't require this endpoint. In-product UI pages (the SQL Editor, Tables editor, Query Stats, and Active queries) work over the existing front-end Private Link and don't require it either. If your applications connect only through the [Data API](<data_api/_index.md>), you don't need this endpoint.

Lakebase routes these two traffic types through separate network paths, each with its own endpoint. Postgres client connections use a dedicated high-performance regional ingress with a hostname in the following form:

`*.database.<region>.azuredatabricks.net`

## Private Link endpoints

| Endpoint | Traffic type | Port | Notes |
| --- | --- | --- | --- |
| [Inbound Private Link](<../26_Security_compliance/front_end_private_connect/_index.md>) | Azure Databricks REST API and workspace connectivity | 443 | Standard Azure Databricks workspace-level Private Link. |
| [Inbound Private Link for performance-intensive services](<../26_Security_compliance/service_direct_privatelink/_index.md>) | Postgres database connections | 5432 | Covers the high-performance regional ingress used by Lakebase. Required for Postgres clients, drivers, and tools connecting to the database from outside the Azure Databricks workspace using a regional connection string. |

## Troubleshoot Private Link connectivity

If the Tables editor or SQL Editor in the Lakebase App displays a "Failed to fetch" or "Unknown error" message and your workspace uses Private Link, confirm that the workspace-level inbound Private Link endpoint (port 443) is correctly configured. The in-product UI pages use this endpoint, not the performance-intensive services endpoint (port 5432).

If Postgres clients connecting from outside the workspace fail to connect, confirm that inbound Private Link for performance-intensive services (port 5432) is configured. See [Configure inbound Private Link for performance-intensive services](<../26_Security_compliance/service_direct_privatelink/_index.md>).

## Additional resources

- [Configure inbound Private Link](<../26_Security_compliance/front_end_private_connect/_index.md>)
- [Configure inbound Private Link for performance-intensive services](<../26_Security_compliance/service_direct_privatelink/_index.md>)
