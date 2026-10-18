---
id: "TOOLS/Databricks/MS_Learn/18_Compute/get_started/02_Grant_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/get-started"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with Artifact Registry - Grant permissions

[← Requirements + Set up Docker authentication](<01_Requirements_Set_up_Docker_authent.md>) · [Push an image →](<03_Push_an_image.md>) · section 2/4 of [Get started with Artifact Registry](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Configure Docker authentication for Artifact Registry, grant access, push images, and check image acceleration status.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/get-started](https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/get-started); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Artifact Registry does not create the catalog or schema. Both must already exist in Unity Catalog and be accessible from the workspace.

Artifact Registry uses Unity Catalog privileges to control image access. The following table shows the least-privilege grants for each operation. Broader management privileges can also authorize some operations.

| Operation | Least-privilege grants |
| --- | --- |
| Push a new artifact | `USE CATALOG`, `USE SCHEMA`, and `CREATE VOLUME` |
| Push a new version or move a tag | `USE CATALOG`, `USE SCHEMA`, and `WRITE VOLUME` |
| Discover artifacts and versions | `USE CATALOG`, `USE SCHEMA`, and `READ METADATA` |
| Use an image in a supported workload | `USE CATALOG`, `USE SCHEMA`, and `READ VOLUME` |

For a schema dedicated to Artifact Registry, an administrator can grant the privileges at the schema level. Schema-level privileges apply to every matching object in the schema, including objects created later. Use separate schemas for publishers that should not be able to modify each other's artifacts. Grant each principal only the privileges required for its operations. Replace the example values and remove unneeded privilege statements before you run the following statements:

```sql
GRANT USE CATALOG ON CATALOG <catalog> TO `<principal>`;
GRANT USE SCHEMA ON SCHEMA <catalog>.<schema> TO `<principal>`;
GRANT CREATE VOLUME ON SCHEMA <catalog>.<schema> TO `<principal>`;
GRANT WRITE VOLUME ON SCHEMA <catalog>.<schema> TO `<principal>`;
GRANT READ METADATA ON SCHEMA <catalog>.<schema> TO `<principal>`;
GRANT READ VOLUME ON SCHEMA <catalog>.<schema> TO `<principal>`;
```

For details about `CREATE VOLUME`, `WRITE VOLUME`, `READ METADATA`, and `READ VOLUME`, see [Unity Catalog privileges reference](<../../27_Unity_Catalog/privileges_reference/_index.md>). For other grant methods, see [Show, grant, and revoke privileges](<../../27_Unity_Catalog/manage_privileges/_index.md>).
