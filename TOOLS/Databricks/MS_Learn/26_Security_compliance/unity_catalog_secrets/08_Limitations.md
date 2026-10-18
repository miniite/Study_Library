---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/unity_catalog_secrets/08_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secrets in Unity Catalog - Limitations

[← List, update, and delete secrets](<07_List_update_and_delete_secrets.md>) · [overview ↑](<_index.md>) · section 8/8 of [Secrets in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Store, govern, and access secrets such as credentials, tokens, and API keys as a securable object in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Catalog secrets have the following limitations:

- **Limited direct access from SQL warehouses.** You cannot retrieve Unity Catalog secrets directly from SQL warehouses. Scalar and Batch Unity Catalog Python UDFs can access secrets declared in their `SECRETS` clauses on pro and serverless SQL warehouses. Scalar Unity Catalog Scala UDFs can access declared secrets on serverless SQL warehouses only.
- **No direct `SECRETS` UDF invocation on dedicated compute.** You cannot directly invoke scalar or Batch Unity Catalog Python UDFs or scalar Unity Catalog Scala UDFs that use the `SECRETS` clause on dedicated access mode compute. For the column-mask exception, see [Use secret-enabled UDFs in column masks on dedicated compute](#secret-udfs-dedicated).
- **No global discovery.** Unity Catalog secrets do not appear in global search.
- **No BROWSE permission support.** `BROWSE` on a catalog doesn't apply to Unity Catalog secrets. To make a secret discoverable, grant `READ SECRET` or `REFERENCE SECRET` on the individual secret or its schema.
- **No init scripts.** You cannot use Unity Catalog secrets in global or cluster init scripts. Azure Databricks recommends using dedicated features instead of init scripts where possible.
- **No information schema.** Information schema tables for secrets are not yet available. Use Catalog Explorer or the REST API for discovery.
- **`dbutils` runtime scope.** `dbutils` retrieval is supported on Databricks Runtime-backed notebooks and jobs. Non-Databricks Runtime contexts, such as remote development or compiled JAR run modes, are not supported.
- **OAuth API scope.** The Unity Catalog secrets API is accessible only with the `unity-catalog` OAuth API scope. Use the `secrets` API scope only for workspace-level Azure Databricks secrets.
- **Quota limits.** Up to 100 secrets per schema and 1,000 per metastore.
