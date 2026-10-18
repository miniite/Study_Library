---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/certify_deprecate_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/certify-deprecate-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Flag data as certified or deprecated

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/certify-deprecate-data)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to apply certification and deprecation system tags to Unity Catalog securable objects to signal which data your organization trusts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/certify-deprecate-data](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/certify-deprecate-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can certify a data asset to signal that it meets your organization's standards, or deprecate it to warn that it's outdated and shouldn't be used. These signals are part of [Unity Catalog semantics](<uc_semantics.md>). Domains, metric views, and Pages define what your data means, whereas certification adds a layer of trust and authority on top of those definitions. This helps Genie One improve its answers by prioritizing the assets your organization vouches for.

This page shows how to apply system tags to objects to mark them as certified or deprecated.

## Certification status system tag

The certified status system tag allows users to label objects, such as catalogs, schemas, tables, dashboards, Genie Agents, Databricks apps, and notebooks, with indicators of data quality or lifecycle status. It is a system-governed tag with two tag values: certified and deprecated. This helps organizations enforce governance, improve data discoverability, and increase trust in analytics and AI applications. The tag is displayed next to object names in the workspace, and influences how data appears in notebooks and the SQL editor.

The tag key is `system.certification_status` and there are two tag values:

- `certified`: Indicates that a data asset has met internal standards for accuracy, completeness, and trust. Certified assets display a check mark in the workspace.

  ![Certified system tag.](<../_media/certified_tag_cfff75_d1f052.png>)
- `deprecated`: Warns that a data asset is outdated, no longer reliable, or should not be used in new workflows. Deprecated assets display a restricted icon in the workspace.

  ![Deprecated system tag.](<../_media/deprecated_tag_01edf5_d5c754.png>)

## Supported object types

You can apply the certification status tag to the following objects:

- Catalogs
- Schemas
- Tables
- Views
- Volumes
- Functions
- Registered models
- Dashboards
- Genie Agents
- Databricks Apps
- Notebooks

## Permissions required

You must have the ASSIGN permission on the `system.certification_status` governed tag to apply it to objects. See [Manage permissions on governed tags](<manage_permissions.md>).

To add tags to Unity Catalog securable objects, you must own the object or have all of the following privileges:

- `APPLY TAG` on the object
- `USE SCHEMA` on the object's parent schema
- `USE CATALOG` on the object's parent catalog

## Assign certified or deprecated status to objects

You can assign certified or deprecated status to objects using either the workspace UI or SQL.

### Workspace UI

1. Navigate to a supported object.
2. Click the kebab menu ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) and select **Assign certification**.
3. Select **Certified**, **Deprecated**, or **None**.

   ![Edit certification and deprecation.](<../_media/edit_certification_deprecation_24c360_9f4f9d.png>)
4. Click **Save**.

You can update or remove the status at any time.

### SQL

```sql
-- Apply certified tag key
SET TAG ON TABLE main.sales.transactions `system.certification_status` = `certified`;

-- Apply deprecated tag key
SET TAG ON TABLE main.sales.old_summary `system.certification_status` = `deprecated`;
```

## Automate certification and deprecation at scale

The steps above apply the certification status tag to one object at a time. To certify or deprecate data across many objects, Azure Databricks recommends automating tag assignment. An automation assigns the `system.certification_status` tag to every Unity Catalog table or volume that matches conditions you define, such as query usage, asset age, owner, description, name, or existing tags.

For example, the following automation deprecates unused tables. It matches every table in the `temp` catalog with no read or write queries in the last 30 days, assigns `system.certification_status` with the value `deprecated`, and emails the asset owners:

![An automation scoped to a catalog's tables, matching tables with no read or write queries in the last 30 days and assigning the deprecated certification status tag.](<../_media/certify_deprecate_automation_b54f5e_b5b9c0.png>)

For more information, see [Automate tag assignment](<automate_tag_assignment/_index.md>) (beta).

## Search by certification status

You can filter for certified or deprecated assets directly from the search page. In the **Search** field, use the `certificationStatus` keyword to query objects by their certification status.

Note

Search using tags is not supported on dashboards, Genie Agents, or Databricks apps.

For example, the following snippet returns only certified tables:

```
type:table certificationStatus:certified
```

The following snippet returns only deprecated assets across supported object types:

```
certificationStatus:deprecated
```

- In the search filters, you can also select **Certified** or **Deprecated** from the **Certification status** filter menu.

  ![Search by certification status.](<../_media/search_certification_status_6fc2f9_f85d29.png>)

Note

It might take a few minutes for certification or deprecation updates to appear in search results.
