---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/postgres_roles/08_Update_a_role"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create Postgres roles - Update a role

[← View Postgres roles](<07_View_Postgres_roles.md>) · [Drop a Postgres role →](<09_Drop_a_Postgres_role.md>) · section 8/11 of [Create Postgres roles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/11)** - Learn how to create and manage Postgres roles to allow users to access a Lakebase database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To update a role's attributes in the UI, select **Edit role** from the role menu in the **Roles and Databases** tab.

Use the API or CLI to update a role's system roles or attributes. Only the fields specified in the update mask change.

Note

To get a role's resource name for use in update and delete calls, use the [list roles](#view-roles) endpoint. Role resource names use a system-generated identifier (for example, `rol-xxxx-xxxxxxxxxx`), not the `postgres_role` value supplied at creation.

### CLI

Update a role using the update mask pattern. The update mask is the second positional argument after the resource name.

When updating `spec.attributes`, you must provide all three attribute fields (`createdb`, `createrole`, `bypassrls`) — the API replaces the entire attributes object:

```bash
databricks postgres update-role \
  projects/my-project/branches/production/roles/rol-xxxx-xxxxxxxxxx \
  "spec.attributes" \
  --json '{
    "spec": {
      "attributes": {"createdb": true, "createrole": false, "bypassrls": false}
    }
  }'
```

To also update membership roles, add `spec.membership_roles` to the update mask:

```bash
databricks postgres update-role \
  projects/my-project/branches/production/roles/rol-xxxx-xxxxxxxxxx \
  "spec.membership_roles" \
  --json '{"spec": {"membership_roles": ["DATABRICKS_SUPERUSER"]}}'
```

To remove `databricks_superuser`, pass an empty array: `"membership_roles": []`.

### curl

```bash
curl -X PATCH "$WORKSPACE/api/2.0/postgres/projects/my-project/branches/production/roles/rol-xxxx-xxxxxxxxxx?update_mask=spec.membership_roles%2Cspec.attributes.createdb" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "projects/my-project/branches/production/roles/rol-xxxx-xxxxxxxxxx",
    "spec": {
      "membership_roles": ["DATABRICKS_SUPERUSER"],
      "attributes": { "createdb": true }
    }
  }' | jq
```

To remove `databricks_superuser`, pass an empty array: `"membership_roles": []`.
