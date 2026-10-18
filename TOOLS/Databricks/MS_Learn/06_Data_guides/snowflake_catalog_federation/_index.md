---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/snowflake_catalog_federation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-catalog-federation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable Snowflake catalog federation

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-catalog-federation)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to enable Snowflake federation to use catalog federation to directly access Snowflake Managed Iceberg tables in cloud storage. Enable Unity Catalog to govern tables registered in Snowflake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-catalog-federation](https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-catalog-federation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article shows how to enable Snowflake federation using catalog federation. Catalog federation allows Unity Catalog to read Snowflake Managed Iceberg tables directly from cloud storage, providing better performance and cost-effectiveness compared to [query federation](<../database_federation/_index.md>).

With catalog federation, Unity Catalog directly accesses the Snowflake Managed Iceberg table in object storage. The query is only executed using Databricks compute, which is more cost-effective and performance-optimized. Non-Iceberg Snowflake tables are not eligible for catalog federation and are always accessed using query federation.

Both catalog federation and query federation rely on the same authentication methods to set up the connection:

- [Snowflake built-in OAuth](<../snowflake.md>)
- [OAuth with Microsoft Entra ID](<../snowflake_entra/_index.md>)
- [OAuth with Okta](<../snowflake_okta/_index.md>)
- [OAuth access token](<../snowflake_oauth_access_token/_index.md>)
- [PEM private key](<../snowflake_pem/_index.md>)
- [Basic authentication (username/password)](<../snowflake_basic_auth/_index.md>)

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Set up catalog federation](<02_Set_up_catalog_federation.md>)
3. [Grant permissions to access federated tables](<03_Grant_permissions_to_access_federa.md>)
4. [Catalog federation limitations](<04_Catalog_federation_limitations.md>)
5. [Determine whether a foreign Snowflake table uses catalog or query federation](<05_Determine_whether_a_foreign_Snowfl.md>)
