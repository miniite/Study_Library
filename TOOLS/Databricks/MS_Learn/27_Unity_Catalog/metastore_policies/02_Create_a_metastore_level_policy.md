---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/metastore_policies/02_Create_a_metastore_level_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/metastore-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metastore-level ABAC policies (Beta) - Create a metastore-level policy

[← Requirements + How metastore-level policies work](<01_Requirements_How_metastore_level_p.md>) · [Show policies →](<03_Show_policies.md>) · section 2/5 of [Metastore-level ABAC policies (Beta)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Attach ABAC policies at the metastore level in Unity Catalog (Beta) so a single row filter, column mask, GRANT, or DENY policy applies across every catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/metastore-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/metastore-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create a metastore-level policy using the Catalog Explorer UI, the [`CREATE POLICY`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-policy) SQL statement, or the [REST API](https://docs.databricks.com/api/uc-abac-policies/v1/policy).

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **Metastore**.
3. Click the **Policies** tab.
4. Click **New policy**.
5. Fill in the policy fields required for your selected **Policy type**. The **Scope** field is set to the current metastore.
6. Click **Create policy**.

### SQL

Attach the policy with `ON METASTORE`. The policy targets the metastore you are currently operating in. Do not specify a metastore name. See [Limitations](#limitations).

The following column mask policy masks every column tagged `ssn` across all tables in the metastore, for all account users except the `HR admins` group:

```sql
CREATE POLICY ssn_mask
ON METASTORE
COLUMN MASK ssn_to_last_nr
TO `account users` EXCEPT `HR admins`
FOR TABLES
MATCH COLUMNS has_tag('ssn') AS ssn
ON COLUMN ssn
USING COLUMNS (4);
```

The following DENY policy prevents non-admins from managing access control on every table tagged `sensitive` across the metastore. It applies to all account users except the `data_admins` group:

```sql
CREATE POLICY managed_access
ON METASTORE
COMMENT 'Prevent non-admins from managing permissions on sensitive tables'
TO `account users` EXCEPT `data_admins`
DENY MANAGE ACCESS CONTROL
FOR TABLES
WHEN has_tag('sensitive');
```

For the full SQL syntax, see [CREATE POLICY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-policy).

### REST API

Set `on_securable_type` to `METASTORE` and `on_securable_fullname` to your current metastore's name. The rest of the payload is identical to a catalog-scoped policy.

The following example creates the DENY policy shown in the SQL tab:

```bash
curl -X POST "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/policies" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  --data-binary @- << 'EOF'
{
  "name": "managed_access",
  "comment": "Prevent non-admins from managing permissions on sensitive tables",
  "on_securable_type": "METASTORE",
  "on_securable_fullname": "my_metastore",
  "for_securable_type": "TABLE",
  "policy_type": "POLICY_TYPE_DENY",
  "to_principals": ["account users"],
  "except_principals": ["data_admins"],
  "deny": {
    "privileges": ["MANAGE_ACCESS_CONTROL"]
  },
  "when_condition": "has_tag('sensitive')"
}
EOF
```

`on_securable_fullname` accepts only the name of the metastore you are currently operating in. A metastore ID, or the name of a different metastore, is rejected. To find your metastore's name, click ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) the gear icon at the top of the **Catalog** pane in Catalog Explorer and select **Metastore**. For request and response details, see [Create policy](https://docs.databricks.com/api/uc-abac-policies/v1/create-policy) in the REST API reference.

## Delete a metastore-level policy

### Catalog Explorer

Manage metastore-level policies from the **Policies** tab of the metastore.

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **Metastore**.
3. Click the **Policies** tab.
4. Select the policy.
5. Click **Delete policy**.

### SQL

To delete a metastore-level policy with SQL, run `DROP POLICY`:

```sql
DROP POLICY ssn_mask ON METASTORE;
```

### REST API

```bash
curl -X DELETE "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/policies/METASTORE/my_metastore/ssn_mask" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}"
```
