---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/architecture/02_Data_governance_controls"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/architecture"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data exfiltration protection architecture - Data governance controls

[← Identity and access controls](<01_Identity_and_access_controls.md>) · [Workspace restrictions →](<03_Workspace_restrictions.md>) · section 2/5 of [Data exfiltration protection architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - End-to-end AWS and Azure reference architectures that implement network-level data exfiltration protection for Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/architecture](https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/architecture); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Network controls prevent unauthorized egress paths, but data governance controls ensure that even authorized compute resources can only access approved data destinations. Apply these controls regardless of which [network security architecture](<../deployment_architecture.md>) you deploy.

![Key icon.](<../../_media/keyicon_765ce9_b2f6f9.svg>) **Standard access control**

Use Unity Catalog privileges to restrict who can read, write, or modify each catalog, schema, table, and volume. Grant the minimum privileges required for each role and group.

Privileges flow hierarchically: a grant on a catalog applies to all schemas and tables within it. Use this to enforce broad defaults, then narrow access at lower levels for sensitive data.

See [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>).

![Tag icon.](<../../_media/tagicon_6b099d_801450.svg>) **Attribute-based access control (ABAC)**

ABAC governs data access based on tags attached to data objects, not just object identity. Use ABAC to enforce policies like "users can only query tables tagged `pii=false`" or "users in the EU group cannot read tables tagged `region=US`."

ABAC scales better than per-object GRANTs in large environments where tagging conventions are already in place. It also pairs well with row filters and column masks (below).

See [Attribute-based access control in Unity Catalog](<../../27_Unity_Catalog/abac.md>).

![Filter icon.](<../../_media/filtericon_1da994_2884a6.svg>) **Row filters and column masks**

Restrict what users see within a table:

- **Row filters**: Apply a SQL function that determines which rows a user can query. For example, restrict a sales table so each regional manager only sees rows for their region.
- **Column masks**: Apply a SQL function that transforms a column's value before it returns to the user. For example, mask credit card numbers to `XXXX-XXXX-XXXX-1234` for non-finance users.

Row filters and column masks are evaluated at query time, so users can't bypass them with `SELECT *`.

See [Row filters and column masks](<../../27_Unity_Catalog/filters_and_masks/_index.md>).

![User shield icon.](<../../_media/usershieldicon_33a6d9_126c24.svg>) **Unity Catalog administrative restrictions**

Restrict the creation of data access securables to administrators only:

- **Storage credentials**: Only allow admins to create storage credentials. Apply least-privilege cloud access policies (IAM roles, managed identities) for each credential. See [Manage storage credentials](<../../06_Data_guides/manage_storage_credentials/_index.md>).
- **External locations**: Only allow admins to create external locations that map to cloud storage paths. See [Manage external locations](<../../06_Data_guides/manage_external_locations/_index.md>).
- **Database connections**: Only allow admins to create connections to external databases through Lakehouse Federation. See [Manage connections for Lakehouse Federation](<../../06_Data_guides/connections.md>).
- **Service credentials**: Only allow admins to create service credentials for external cloud services. See [Create service credentials](<../../06_Data_guides/service_credentials.md>).

Grant users permissions to use approved securables rather than create new ones. This prevents users from pointing compute at untrusted storage or endpoints.

![Catalog gear icon.](<../../_media/cataloggearicon_2669e6_5fbaf1.svg>) **Workspace bindings for catalogs**

Bind Unity Catalog catalogs to specific workspaces to prevent cross-environment data access. For example, prevent development workspaces from reading production data.

See [Workspace-catalog binding](<../../27_Unity_Catalog/workspace_catalog_binding.md>).

![Database icon.](<../../_media/databaseicon_1cc35a_512b91.svg>) **Storage account policies**

Implement firewalls or bucket policies on storage accounts to accept traffic only from approved source destinations:

- Configure Azure Storage firewalls to allow access only from approved VNets, private endpoints, or service endpoints.
- Use managed identities with least-privilege role assignments.
