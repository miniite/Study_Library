---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/data_api/03_Manage_the_Data_API"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/data-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Data API - Manage the Data API

[← Set up the Data API](<02_Set_up_the_Data_API.md>) · [Advanced Data API settings →](<04_Advanced_Data_API_settings.md>) · section 3/6 of [Lakebase Data API](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Use the Lakebase Data API to interact with your Postgres database through a RESTful HTTP interface.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/data-api](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/data-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After enabling the Data API, you can manage schema changes and security settings through the Lakebase App.

### Refresh schema cache

When you make changes to your database schema (adding tables, columns, or other schema objects), you need to refresh the schema cache. This makes your changes immediately available through the Data API.

To refresh the schema cache:

1. Navigate to **Data API** in the **App Backend** section of your project.
2. Click **Refresh schema cache**.

The Data API now reflects your latest schema changes.

### Enable row-level security

The Lakebase App provides a quick way to enable row-level security (RLS) for tables in your database. When tables exist in your schema, the **API** tab displays a **Protect your data** section that shows:

- Tables with RLS enabled
- Tables with RLS disabled (with warnings)
- An **Enable RLS** button to enable RLS for all tables

Important

Enabling RLS through the Lakebase App turns on row-level security for your tables. When RLS is enabled, all rows become inaccessible to users by default (except for table owners, roles with the BYPASSRLS attribute, and superusers—though superusers aren’t supported on Lakebase). You must create RLS policies to grant access to specific rows based on your security requirements. See [Row-level security](<_index.md>) for information about creating policies.

To enable RLS for your tables:

1. Navigate to **Data API** in the **App Backend** section of your project.
2. In the **Protect your data** section, review the tables that don't have RLS enabled.
3. Click **Enable RLS** to enable row-level security for all tables.

You can also enable RLS for individual tables using SQL. See [Row-level security](<_index.md>) for details.

### Troubleshooting

#### permission denied to grant role (SQLSTATE 42501)

```
ERROR: permission denied to grant role "<identity>" (SQLSTATE 42501)
```

This occurs when you run `GRANT "<identity>" TO authenticator` and either:

- **The role was added through the Roles & Databases UI.** Create the role with `databricks_create_role` in the SQL Editor instead. See [Add Postgres roles](#add-postgres-roles).
- **The target is your database owner account.** Use a service principal or a different, non-owner Azure Databricks user.

#### The Data API is not enabled for this endpoint

If you add read replicas before enabling the Data API, endpoints can briefly return this error. Enable the Data API first, then add read replicas.
