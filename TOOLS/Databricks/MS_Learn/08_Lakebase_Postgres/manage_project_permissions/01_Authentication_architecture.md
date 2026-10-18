---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_project_permissions/01_Authentication_architecture"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-project-permissions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage project permissions - Authentication architecture

[← overview](<_index.md>) · [Default permissions →](<02_Default_permissions.md>) · section 1/4 of [Manage project permissions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Grant and manage permissions for Lakebase Postgres projects to control who can access and manage project resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-project-permissions](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-project-permissions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase uses two separate authentication layers that serve different purposes:

### Workspace Layer (Platform Management)

Use workspace-level authentication to manage Lakebase infrastructure programmatically:

- **Purpose**: Create and manage projects, branches, and computes
- **Authentication**: Workspace OAuth tokens
- **Required permissions**: `CAN_MANAGE`, `CAN_USE`, or `CAN_CREATE` project ACLs (`CAN_CREATE` is inherited by all workspace users by default)
- **Interfaces**: REST API, Databricks CLI, Databricks SDKs ([Python](https://databricks-sdk-py.readthedocs.io/en/latest/workspace/postgres/postgres.html), [Java](https://javadoc.io/doc/com.databricks/databricks-sdk-java/latest/index.html), [Go](https://pkg.go.dev/github.com/databricks/databricks-sdk-go@v0.96.0/service/postgres#PostgresInterface)), [Terraform](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/postgres_project)
- **Documentation**: See [API](<../api_usage/_index.md>), [CLI](<../cli/_index.md>), and [Terraform](<../automate_with_terraform/_index.md>)

Workspace tokens can also generate database OAuth tokens using the `generate_database_credential` operation.

### Database Layer (Data Access)

Use database-level authentication to connect to your Postgres database and work with data:

- **Purpose**: Query tables, insert/update/delete data, manage schemas
- **Authentication**: OAuth database tokens OR Postgres passwords
- **Required permissions**: Postgres roles and GRANT permissions
- **Interfaces**: Postgres clients (psql, pgAdmin), drivers (psycopg, JDBC), Data API
- **Documentation**: See [About authentication](<../authentication/_index.md>)

**Key distinction**: Workspace tokens manage platform resources but are **not used directly** for database connections. Database connections require either an OAuth database token (generated from workspace token) or a Postgres password.

### When to use each layer

**Both layers together**: Developers who need to automate infrastructure provisioning AND access data (e.g., CI/CD pipelines that create test branches and run queries)

**Platform management only**: Platform engineers or automation scripts that provision infrastructure but don't need data access

**Database access only**: Data analysts, applications, or services that query/modify data using pre-provisioned infrastructure

## Permission types

Lakebase projects support three permission levels:

- **CAN CREATE**: View and create project resources
- **CAN USE**: View and use project resources (connect, list, view) without creating or managing them
- **CAN MANAGE**: Full control over project configuration and resources

For a detailed breakdown of what actions each permission allows, see [Project permission capabilities](#capabilities).
