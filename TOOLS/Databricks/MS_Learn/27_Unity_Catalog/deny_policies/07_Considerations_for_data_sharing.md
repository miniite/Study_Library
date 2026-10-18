---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/deny_policies/07_Considerations_for_data_sharing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ABAC DENY policies (Beta) - Considerations for data sharing

[← Show policies](<06_Show_policies.md>) · [Limitations →](<08_Limitations.md>) · section 7/8 of [ABAC DENY policies (Beta)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Azure Databricks Unity Catalog ABAC DENY policies (Beta) explicitly deny the MANAGE ACCESS CONTROL privilege on securable objects based on governed tags, always taking precedence over grants.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Denying `MANAGE ACCESS CONTROL` blocks only the capabilities that ownership and the `MANAGE` privilege control. It does not close every path through which a principal can share data. A DENY policy does not prevent the following:

- **Copying data with CTAS.** A principal with `SELECT` on a table and `CREATE TABLE` on a schema (along with `USE CATALOG` and `USE SCHEMA`) can copy the data into a new table with [`CREATE TABLE ... AS SELECT`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-table-using). To restrict this, avoid granting `CREATE TABLE`.
- **Exposing data through a view.** A principal with `SELECT` on a table and `CREATE TABLE` on a schema (along with `USE CATALOG` and `USE SCHEMA`) can create a [view](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-view) over the table. Because a view runs with the [privileges of its owner](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-authorized-user), principals granted `SELECT` on the view can read the underlying data without direct access to the source table. To restrict this, avoid granting `CREATE TABLE`, which also authorizes view creation.
- **Applying or removing governed tags.** A principal with `APPLY TAG` on an object and the `ASSIGN` privilege on a [governed tag](<../governed_tags/_index.md>) can still change that tag on the object, which can affect tag-based policies. To restrict this, limit who holds `ASSIGN` on the governed tag and `APPLY TAG` on the object. See [Manage permissions on governed tags](<../manage_permissions.md>).
- **OpenSharing.** A share owner with the required privilege on an object can add it to a [share](<../../10_Data_sharing/create_share/_index.md>). To restrict this, avoid granting `CREATE SHARE` on the metastore.
- **Credential vending.** A principal can share access to objects through [credential vending](<../../06_Data_guides/credential_vending.md>). To restrict this, avoid enabling external data access on the metastore and do not grant `EXTERNAL USE SCHEMA`.
- **Group management.** A principal with the **Manage** permission on a [Databricks group](<../../25_Administration/groups.md>) (including account and workspace admins, who have it automatically) can change group membership, which can change who inherits access through that group. To restrict this, limit who has the Manage permission on groups.
