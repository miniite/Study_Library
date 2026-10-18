---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/opensharing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/opensharing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# OpenSharing and ABAC

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/opensharing)

<!-- explainer:start -->
> **From Microsoft Learn** - Share ABAC-protected tables through OpenSharing and enforce policies on the recipient side using recipient-local views in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/opensharing](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/opensharing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can share tables and views protected by ABAC policies through OpenSharing if the share owner is exempted from the policies on the provider side. This page covers how to share tables with row filters and column masks and how to handle views when you need to enforce policies on the recipient side.

## Prerequisites

- Databricks Runtime 16.4 or above, or serverless compute.
- Account admin or workspace admin permissions (to create governed tags).
- `MANAGE` permission on the target catalog or schema.
- `EXECUTE` on the UDFs.
- OpenSharing configured between the provider and recipient. See [What is OpenSharing?](<../10_Data_sharing/opensharing/_index.md>).

## Sharing tables protected by ABAC policies

Share owners can share tables secured by ABAC policies through OpenSharing if they meet both of these conditions:

1. They have the required OpenSharing permissions.
2. They are exempt from the ABAC policies (listed in the `EXCEPT` clause).

The following example shows a provider-side policy where the share owner is exempted:

```sql
-- Provider: row filter policy with the share owner exempted
CREATE POLICY hide_eu_customers
ON CATALOG provider_catalog
ROW FILTER hide_eu
TO `account users`
EXCEPT 'share_owner_group'
FOR TABLES
MATCH COLUMNS has_tag('geo_region') AS region
USING COLUMNS (region);

-- Add the table to the share
CREATE SHARE employees_share;
ALTER SHARE employees_share ADD TABLE provider_catalog.hr.employees;
GRANT SELECT ON SHARE employees_share TO RECIPIENT `recipient_org`;
```

The provider's ABAC policy doesn't govern the recipient's access. Because the share owner is exempt from the provider-side policy, the recipient sees unfiltered or unmasked data by default. Recipients can apply their own ABAC policies to shared tables to enforce access control on their side.

- For share providers, see [Add tables and schemas secured by ABAC policies to a share](<../10_Data_sharing/create_share/_index.md>).
- For share recipients, see [Read ABAC-secured data and apply ABAC policies](<../10_Data_sharing/read_data_databricks/_index.md>).

## Sharing views protected by ABAC policies

Share owners can also share views that reference ABAC-protected base tables. As with sharing tables directly, the share owner must be exempt from ABAC policies on the underlying tables.

Note

You can't apply ABAC policies to a shared view on the recipient side. Applying ABAC policies to views (Beta) isn't available for views consumed through OpenSharing. To enforce policies on the recipient side, use [recipient-local views over shared tables](#recipient-views) instead.

```sql
-- Provider: row filter policy with the share owner exempted
CREATE POLICY hide_eu_customers
ON CATALOG provider_catalog
ROW FILTER hide_eu
TO `account users`
EXCEPT 'share_owner_group'
FOR TABLES
MATCH COLUMNS has_tag('geo_region') AS region
USING COLUMNS (region);

-- Add the view to the share
ALTER SHARE employees_share ADD VIEW provider_catalog.hr.employees_view AS hr.employees_view;
GRANT SELECT ON SHARE employees_share TO RECIPIENT `recipient_org`;
```

Note

If you were sharing views before April 23, 2026, you might need to update your ABAC policies. Before this date, the **view owner** needed to be exempt from policies on the underlying tables. Starting April 23, 2026, the **share owner** must be exempt instead. If Databricks has contacted you as a potentially impacted customer, you have until July 22, 2026 to update your `EXCEPT` clauses.

## Recipient-local views over shared tables

If you need recipient-side users to consume data through views and sensitive data must be protected, share the base tables and set ABAC policies on them. The recipient creates views locally over the shared tables, and the policies on the base tables are respected when data is accessed through those views. You don't need to share provider-side views in this case.

This approach works as follows:

1. **Share only the base tables, not the views.** On the recipient side, the shared tables appear in a read-only delta share schema.
2. **Apply ABAC policies to the source tables on the provider side and to the shared tables on the recipient side.** The provider's policy controls access on the provider side. The recipient creates a policy to control access for users on the recipient side.
3. **Create views at the recipient on top of the shared base tables in a separate schema.** Because OpenSharing schemas are read-only, recipient-local views must be created in a different schema. If you set ABAC policies on the OpenSharing tables, these policies are respected when users access the data through the recipient-local views.

![OpenSharing recipient local views](<../_media/abac_opensharing_recipient_local_views_1_884caa.png>)

```sql
-- Recipient: apply an ABAC policy to the shared table
CREATE POLICY hide_eu_customers
ON CATALOG recipient_catalog
ROW FILTER hide_eu
TO `account users`
EXCEPT 'recipient_admins'
FOR TABLES
MATCH COLUMNS has_tag('geo_region') AS region
USING COLUMNS (region);

-- Create a view in a separate schema (delta share schema is read-only)
CREATE VIEW recipient_catalog.analytics.employees_view AS
  SELECT * FROM recipient_catalog.delta_share_schema.employees;
```
