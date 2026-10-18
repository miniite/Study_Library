---
id: "TOOLS/Databricks/MS_Learn/23_Developers/unity_catalog/06_Share_UDFs_in_Unity_Catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL and Python user-defined functions (UDFs) in Unity Catalog - Share UDFs in Unity Catalog

[← Extend UDFs using custom dependencies](<05_Extend_UDFs_using_custom_dependenc.md>) · [Environment isolation →](<07_Environment_isolation.md>) · section 6/10 of [SQL and Python user-defined functions (UDFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - Create, govern, and share scalar and Batch Python and SQL UDFs in Unity Catalog, with custom dependencies, secrets, and service credentials.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The access controls applied to the catalog, schema, or database where you register the UDF manage its permissions. See [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>) for more information.

Use the Azure Databricks SQL or the Azure Databricks workspace UI to give permissions to a user or group (recommended).

### Permissions in the workspace UI

1. Find the catalog and schema where your UDF is stored and select the UDF.
2. Look for a **Permissions** option in the UDF settings. Add users or groups and specify the type of access they must have, such as EXECUTE or MANAGE.



### Permissions using Azure Databricks SQL

The following example grants a user the EXECUTE permission on a function:

```sql
GRANT EXECUTE ON FUNCTION my_catalog.my_schema.calculate_bmi TO `user@example.com`;
```

To remove permissions, use the `REVOKE` command as in the following example:

```sql
REVOKE EXECUTE ON FUNCTION my_catalog.my_schema.calculate_bmi FROM `user@example.com`;
```
