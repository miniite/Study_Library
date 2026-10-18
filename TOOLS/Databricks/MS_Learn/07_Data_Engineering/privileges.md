---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/privileges"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage identities, permissions, and privileges for pipelines

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/privileges)

<!-- explainer:start -->
> **From Microsoft Learn** - Manage identities, permissions, and privileges for Lakeflow pipelines: set the run-as identity, control who can run updates, and grant pipeline ACL permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/privileges](https://learn.microsoft.com/en-us/azure/databricks/ldp/privileges); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Identities, permissions, and privileges control who can run, manage, and query pipelines and the data they produce.

Databricks recommends using Unity Catalog for all new pipelines. By default, materialized views and streaming tables created by pipelines configured with Unity Catalog can only be queried by the pipeline owner. See [Use Unity Catalog with pipelines](<unity_catalog/_index.md>).

If your pipelines publish datasets to legacy Hive metastore, see [Use Lakeflow pipelines with legacy Hive metastore](<hive_metastore.md>).

For general best practices on identity configurations, see [Identity best practices](<../25_Administration/best_practices/_index.md>).

## What identity is used for pipeline updates?

Pipelines process updates using the identity of the **run-as** user. By default, the run-as user is the pipeline creator, but you can change it to another user, a service principal, or an account group. See [Set the run-as user](<configure_pipeline/_index.md>).

To run a pipeline as a group, see [Set the run-as identity to a group](<configure_pipeline/_index.md>).

Databricks recommends setting the run-as user to a service principal, so that pipeline updates aren't tied to an individual user's account. See [Service principals](<../25_Administration/service_principals.md>).

Grant that service principal only the Unity Catalog privileges the pipeline needs, rather than broad account-level access. For example, grant `USE CATALOG` on the target catalog, `USE SCHEMA` and the appropriate `CREATE` privilege (`CREATE MATERIALIZED VIEW` or `CREATE TABLE`) on the output schema, and `SELECT` on its sources. For the complete set of privileges required to publish to Unity Catalog, see [Requirements](<unity_catalog/_index.md>).

## Who can run a pipeline update?

Pipeline updates can be run by any user or service principal with CAN RUN, CAN MANAGE, or IS OWNER permissions.

## Who can view a pipeline and its output?

To open a pipeline and view its details, a user needs at least the `CAN VIEW` permission on the pipeline. For the full list of pipeline permission levels and the abilities each one grants, see [Lakeflow pipelines ACLs](<../26_Security_compliance/access_control/_index.md>).

To view the pipeline that backs a streaming table or materialized view, a non-admin user also needs the `REFRESH` privilege on that streaming table or materialized view, in addition to their permissions on the pipeline. Without the `REFRESH` privilege, the pipeline URL shows **Pipeline not available**.

## Configure pipeline permissions

You must have the `CAN MANAGE` or `IS OWNER` permission on the pipeline to manage permissions. Pipelines use access control lists (ACLs) to control permissions. For a complete list of permissions and their abilities, see [Lakeflow pipelines ACLs](<../26_Security_compliance/access_control/_index.md>).

1. In the sidebar, click **Jobs & Pipelines**.
2. Select the **Name** of a pipeline.
3. Click **Share**. The **Permissions Settings** dialog appears.
4. Click **Select User, Group or Service Principal…** and select a user, group, or service principal.
5. Select a permission from the permission drop-down menu.
6. Click **Add**.
7. Click **Save**.

## Change the pipeline owner

By default, the pipeline owner is also the run-as user that pipeline updates run as. Changing the owner changes the identity used for future updates.

If you want to change the identity that pipeline updates run as without changing the owner, set the run-as user instead. See [Set the run-as user](<configure_pipeline/_index.md>).

To change a pipeline's owner, you must be both a metastore admin and a workspace admin. Change the owner using either the UI or the REST API.

### Use the UI

1. In the sidebar, click **Jobs & Pipelines**.
2. Select the **Name** of the pipeline.
3. Click **Share**. The **Permissions Settings** dialog appears.
4. Clear the current owner, then select the new owner. The owner can be a user or a service principal. Databricks recommends a service principal. See [Service principals](<../25_Administration/service_principals.md>).
5. Click **Save**.

### Use the REST API

If the owner control is unavailable in the UI, such as for some internally managed pipelines, change the owner with the [Set pipeline permissions](https://docs.databricks.com/api/workspace/pipelines/setpermissions) REST API operation. Specify the new owner's `user_name` (or `service_principal_name` for a service principal) with the `IS_OWNER` permission level:

```json
{
  "access_control_list": [
    {
      "user_name": "new.owner@example.com",
      "permission_level": "IS_OWNER"
    }
  ]
}
```

### If no user is both a metastore admin and a workspace admin

If no one in your organization is both a metastore admin and a workspace admin, contact your Databricks representative to change the pipeline owner.

## Allow non-admin users to view the driver logs from a Unity Catalog-enabled pipeline

By default, only the pipeline owner and workspace admins can view the driver logs from the cluster that runs a Unity Catalog-enabled pipeline. You can enable access to the driver logs for any user with [CAN MANAGE, CAN VIEW, or CAN RUN permissions](<../26_Security_compliance/access_control/_index.md>) by adding the following Spark configuration parameter to the `configuration` object in the pipeline settings:

```json
{
  "configuration": {
    "spark.databricks.acl.needAdminPermissionToViewLogs": "false"
  }
}
```

## Reference credentials from a secret scope

Never hardcode API keys, database passwords, or tokens in your pipeline source code. Store them in a secret scope and reference them at runtime:

```python
api_token = dbutils.secrets.get(scope="orders-pipeline-secrets", key="external_api_token")
```

Azure Databricks automatically redacts secret values (`[REDACTED]`) anywhere they would otherwise be printed to notebook or log output, and you can restrict who can read a scope with a secret ACL. See [Secret management](<../26_Security_compliance/secrets/_index.md>).

## Protect sensitive data in pipeline output

For columns that contain personally identifiable information (PII), apply Unity Catalog governance to the tables your pipeline produces rather than writing custom masking logic in your pipeline code:

- **Column masks** redact or hash a column's value based on the querying user's group membership.
- **Row filters** restrict which rows a user can see.

Applying these controls on the Unity Catalog table protects personally identifiable information consistently for every consumer of the table, including dashboards, ad hoc queries, and downstream jobs, not just within the pipeline. See [Row filters and column masks](<../27_Unity_Catalog/filters_and_masks/_index.md>). As a further step, keep PII isolated to specific columns or tables in a clearly named schema so access grants and audits are simpler to reason about.
