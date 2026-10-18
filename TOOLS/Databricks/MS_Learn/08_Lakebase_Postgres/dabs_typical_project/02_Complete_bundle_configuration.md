---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/dabs_typical_project/02_Complete_bundle_configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/dabs-typical-project"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Typical Lakebase project setup with Declarative Automation Bundles - Complete bundle configuration

[← Prerequisites](<01_Prerequisites.md>) · [Additional resources →](<03_Additional_resources.md>) · section 2/3 of [Typical Lakebase project setup with Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - A complete Databricks Asset Bundles example showing a typical Lakebase project with high availability, a continuous synced table, a Unity Catalog binding, and a Databricks App.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/dabs-typical-project](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/dabs-typical-project); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The bundle uses variables for all workspace-specific values. Set them in a `.databricks/bundle/<target>/variables.json` file, or pass them at deploy time with `--var`.

When you create a project, Azure Databricks automatically creates a `production` branch, a `primary` read-write endpoint, an owner Postgres role tied to your identity, and a `databricks_postgres` database. To configure these implicitly created resources, declare them with `replace_existing: true`.

```yaml
bundle:
  name: lakebase-typical-project

variables:
  project_id:
    description: 'Lakebase project ID (lowercase, hyphen-delimited)'
    default: 'my-lakebase-project'
  display_name:
    description: 'Human-readable project name shown in the UI'
    default: 'My Lakebase project'
  pg_version:
    description: 'Postgres major version'
    default: 17
  min_cu:
    description: 'Minimum compute units on the default endpoint'
    default: 0.5
  max_cu:
    description: 'Maximum compute units on the default endpoint'
    default: 4.0
  suspend_timeout:
    description: 'Idle time before the default endpoint suspends. Ignored when no_suspension is true.'
    default: '300s'
  admin_sp_app_id:
    description: 'Application ID of the service principal to grant CAN_MANAGE on the project'
    default: '<your-sp-application-id>'
  source_table:
    description: 'Unity Catalog three-part name of the Delta table to sync (catalog.schema.table)'
    default: '<catalog>.<schema>.<table>'
  primary_key_column:
    description: 'Primary key column of the source Delta table'
    default: '<pk>'
  storage_catalog:
    description: 'Unity Catalog catalog where the sync pipeline stores its metadata'
    default: '<catalog>'
  storage_schema:
    description: 'Unity Catalog schema where the sync pipeline stores its metadata'
    default: '<schema>'
  app_name:
    description: 'Databricks App name (must be unique in the workspace)'
    default: 'my-lakebase-app'
  uc_catalog_id:
    description: 'Name to register the Lakebase database in Unity Catalog'
    default: 'my_lakebase_uc_catalog'
  database_name:
    description: 'Postgres-internal name for the app database'
    default: 'app_database'

targets:
  prod:
    default: true
    workspace:
      host: https://<your-workspace>.cloud.databricks.com

    resources:
      # Project — top-level container for branches, endpoints, and databases.
      # The permissions block grants workspace-level CAN_MANAGE to the service principal.
      postgres_projects:
        lakebase_project:
          project_id: ${var.project_id}
          # purge_on_delete: true  # Uncomment to permanently delete on destroy (default: soft delete, 7-day retention).
          pg_version: ${var.pg_version}
          display_name: ${var.display_name}
          default_endpoint_settings:
            autoscaling_limit_min_cu: ${var.min_cu}
            autoscaling_limit_max_cu: ${var.max_cu}
            suspend_timeout_duration: ${var.suspend_timeout}
          permissions:
            - service_principal_name: ${var.admin_sp_app_id}
              level: CAN_MANAGE

      # Configure the implicitly created production branch as protected.
      postgres_branches:
        production:
          branch_id: production
          parent: ${resources.postgres_projects.lakebase_project.name}
          no_expiry: true
          is_protected: true
          replace_existing: true

      # Configure the implicitly created primary endpoint with HA.
      # HA requires no_suspension: true. group.min: 2 adds a standby for automatic failover.
      postgres_endpoints:
        primary:
          endpoint_id: primary
          parent: ${resources.postgres_branches.production.name}
          endpoint_type: ENDPOINT_TYPE_READ_WRITE
          autoscaling_limit_min_cu: ${var.min_cu}
          autoscaling_limit_max_cu: ${var.max_cu}
          no_suspension: true
          group:
            min: 2
            max: 2
            enable_readable_secondaries: true
          replace_existing: true

      # Postgres role that owns the app database.
      postgres_roles:
        app_role:
          role_id: app-role # Resource ID: lowercase letters, digits, and hyphens.
          parent: ${resources.postgres_branches.production.name}
          postgres_role: app_role # Postgres identifier: lowercase letters, digits, and underscores.

      # Named Postgres database for the app.
      postgres_databases:
        app_db:
          database_id: app-database
          parent: ${resources.postgres_branches.production.name}
          postgres_database: ${var.database_name}
          role: ${resources.postgres_roles.app_role.id}

      # Sync a Unity Catalog Delta table into the project continuously.
      postgres_synced_tables:
        orders_sync:
          synced_table_id: '${var.storage_catalog}.${var.storage_schema}.orders_synced'
          branch: ${resources.postgres_branches.production.name}
          postgres_database: ${var.database_name}
          source_table_full_name: ${var.source_table}
          primary_key_columns:
            - ${var.primary_key_column}
          scheduling_policy: CONTINUOUS
          create_database_objects_if_missing: true
          new_pipeline_spec:
            storage_catalog: ${var.storage_catalog}
            storage_schema: ${var.storage_schema}

      # Bind the Lakebase database into Unity Catalog so it is queryable as UC data.
      postgres_catalogs:
        lakebase_uc_catalog:
          catalog_id: ${var.uc_catalog_id}
          postgres_database: ${var.database_name}
          branch: ${resources.postgres_branches.production.name}
          create_database_if_missing: true

      # Databricks App connected to the project.
      # Update source_code_path to point to your app source directory.
      apps:
        lakebase_app:
          name: ${var.app_name}
          description: 'App backed by Lakebase autoscaling'
          source_code_path: ./app_src
          config:
            command:
              - flask
              - run
              - --host=0.0.0.0
              - --port=8000
          resources:
            - name: lakebase-db
              postgres:
                branch: ${resources.postgres_branches.production.name}
                database: ${resources.postgres_databases.app_db.name}
                permission: CAN_CONNECT_AND_CREATE
```

Note

Every Lakebase project automatically creates a `databricks_postgres` database owned by a Postgres role tied to your identity. This bundle creates a separate named database (`${var.database_name}`) owned by a dedicated app role to isolate app data instead. To use the implicit database and role directly, remove the `postgres_roles` and `postgres_databases` resource blocks, set `postgres_database: databricks_postgres` directly on `postgres_synced_tables` and `postgres_catalogs`, and update the app resource to `database: ${resources.postgres_branches.production.name}/databases/databricks-postgres`.

To bring the implicit owner role and `databricks_postgres` database under bundle management instead, declare them with `replace_existing: true` using their existing IDs. The database ID is always `databricks-postgres`. The role ID is derived from your Databricks identity rather than being a fixed name, so look it up first:

```bash
databricks postgres list-roles projects/<project-id>/branches/production
```

Then declare both resources, matching every field already set on the role. Omitting `membership_roles` removes `DATABRICKS_SUPERUSER` membership from the role when it's adopted, so declare it explicitly:

```yaml
postgres_roles:
  owner:
    role_id: <role-id-from-list-roles>
    parent: ${resources.postgres_branches.production.name}
    postgres_role: user@databricks.com # Or the service principal application ID.
    identity_type: USER # Or SERVICE_PRINCIPAL.
    membership_roles:
      - DATABRICKS_SUPERUSER
    replace_existing: true

postgres_databases:
  databricks_postgres:
    database_id: databricks-postgres
    parent: ${resources.postgres_branches.production.name}
    postgres_database: databricks_postgres
    role: ${resources.postgres_roles.owner.id}
    replace_existing: true
```

Note

To tear down the resources this bundle creates, run `databricks bundle destroy -t prod`. By default, the project is soft-deleted and retained for 7 days before permanent deletion, so you can recover it during the retention period. To delete only the project immediately, use the Databricks CLI with `--purge`, or uncomment `purge_on_delete: true` in the project resource above to hard-delete it on every destroy:

```bash
databricks postgres delete-project projects/<project-id> --purge
```

## Apply the bundle

Validate and deploy:

```bash
databricks bundle validate -t prod
databricks bundle deploy -t prod
```

If `databricks bundle deploy` does not complete on the first run, re-run it.

## What gets deployed

The bundle creates the following resources:

- A Lakebase project with the compute defaults you specified.
- A protected `production` branch.
- A primary read-write endpoint with HA and readable secondaries.
- A continuous sync pipeline that streams a Unity Catalog Delta table into the project database.
- A Unity Catalog catalog backed by the Lakebase database, queryable as Unity Catalog data.
- A Databricks App connected to the project database.
- Workspace `CAN_MANAGE` permission for the service principal you specified.
