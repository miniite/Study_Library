---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_with_bundles/02_1_Create_a_bundle_configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-with-bundles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Lakebase with Declarative Automation Bundles - 1. Create a bundle configuration

[← Prerequisites](<01_Prerequisites.md>) · [6. Clean up resources →](<03_6_Clean_up_resources.md>) · section 2/4 of [Manage Lakebase with Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Get started with Declarative Automation Bundles to create Lakebase projects, branches, and endpoints, and learn how to manage them using infrastructure as code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-with-bundles](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-with-bundles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Initialize a bundle using the default-minimal template. This creates a bundle folder with a `databricks.yml` and picks up your CLI configuration (including the workspace host).

```bash
databricks bundle init default-minimal
```

When prompted, enter a name for your bundle project (for example, `lakebase-bundle`). The CLI creates a directory with that name. Switch to the bundle directory:

```bash
cd lakebase-bundle
```

Modify your `databricks.yml` file to define a Lakebase project, branch, and endpoint. Add or update the `resources` section (and the bundle name if you like). For example:

```yaml
bundle:
  name: lakebase-app

resources:
  postgres_projects:
    my_app:
      project_id: 'my-app'
      display_name: 'My Application'
      pg_version: 17

  postgres_branches:
    dev_branch:
      parent: ${resources.postgres_projects.my_app.id}
      branch_id: 'dev'
      no_expiry: true

  postgres_endpoints:
    dev_endpoint:
      parent: ${resources.postgres_branches.dev_branch.id}
      endpoint_id: 'primary'
      endpoint_type: 'ENDPOINT_TYPE_READ_WRITE'
      autoscaling_limit_min_cu: 0.5
      autoscaling_limit_max_cu: 2
      replace_existing: true
```

Note

`enable_pg_native_login: false` is the default for new projects. To allow native Postgres roles to connect with static passwords, set it to `true`. See [Manage password connections](<../manage_roles/_index.md>).

By default, deleting a Lakebase project soft-deletes it. The project is retained for 7 days, after which Lakebase permanently deletes it. To permanently delete the project immediately, pass `--purge` to the `delete-project` CLI command (not `bundle destroy`, which has no `--purge` flag). See [Step 6](#6-clean-up-resources) for details.

**About endpoints**: When you create a Lakebase project, Azure Databricks automatically provisions a default production branch with a read-write endpoint. However, any additional branches you create (like the dev branch above) must have their endpoints explicitly defined in your bundle configuration.

The `project_id`, `branch_id`, and `endpoint_id` values must follow the [resource naming rules](<../api_usage/03_Common_patterns.md#resource-naming>) (for example, 1–63 characters, lowercase letters, numbers, and hyphens).

## 2. Validate the bundle

Check whether the bundle configuration is valid:

```bash
databricks bundle validate
```

If a summary of the bundle configuration is returned, the validation succeeded. If any errors are returned, fix the errors and repeat this step. See [databricks bundle validate](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#validate).

## 3. Deploy the bundle

Deploy the Lakebase project to your Azure Databricks workspace:

```bash
databricks bundle deploy
```

This creates:

- A Lakebase project named "my-app"
- A default production branch with a read-write endpoint (created automatically)
- A development branch named "dev"
- A primary endpoint for the dev branch with autoscaling from 0.5 to 2 CU

See [databricks bundle deploy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#deploy).

## 4. Verify the deployment

Confirm the resources were created:

1. In your Azure Databricks workspace, navigate to **Lakebase** → **Projects**.
2. Click **My Application**.
3. Verify that you see two branches:
   - **production** (Default) - Created automatically with 1 CU primary compute
   - **dev** - Created by your bundle with 0.5-2 CU autoscaling compute

## 5. Update the configuration

To modify your resources, update the `databricks.yml` file and redeploy:

```bash
databricks bundle validate
databricks bundle deploy
```

The bundle will update only the resources that changed.
