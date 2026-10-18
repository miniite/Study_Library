---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/automate_with_terraform/02_Quickstart_Manage_a_Lakebase_proje"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/automate-with-terraform"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with Terraform for Lakebase - Quickstart: Manage a Lakebase project with Terraform

[← Prerequisites](<01_Prerequisites.md>) · [Serialize sibling resources with `depends_on` →](<03_Serialize_sibling_resources_with_d.md>) · section 2/4 of [Get started with Terraform for Lakebase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Get started with Terraform to create Lakebase projects, branches, and endpoints, and learn how to delete them when finished.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/automate-with-terraform](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/automate-with-terraform); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Follow these steps to create a complete working project with a development branch and compute endpoint:

### 1. Set up authentication

Configure the Azure Databricks provider to authenticate using the service principal you configured in the prerequisites. Lakebase resources require OAuth authentication, so you set environment variables for your service principal's OAuth credentials:

```bash
export DATABRICKS_HOST="https://your-workspace.cloud.databricks.com"
export DATABRICKS_CLIENT_ID="your-service-principal-client-id"
export DATABRICKS_CLIENT_SECRET="your-service-principal-secret"
```

Then configure your provider to use these environment variables:

```terraform
terraform {
  required_version = ">= 1.0"

  required_providers {
    databricks = {
      source  = "databricks/databricks"
      version = "~> 1.0"
    }
  }
}

provider "databricks" {
  # Automatically uses DATABRICKS_HOST, DATABRICKS_CLIENT_ID,
  # and DATABRICKS_CLIENT_SECRET from environment variables
}
```

For more authentication options and details about OAuth configuration, see [Authorize service principal access to Azure Databricks with OAuth](<../../23_Developers/oauth_m2m/_index.md>) and [Databricks Terraform provider](<../../23_Developers/terraform/_index.md>).

### 2. Create a project

A project is the top-level resource that contains branches, endpoints, databases, and roles.

Note

When you create a project, Azure Databricks automatically provisions a default branch named `production` with a read-write compute endpoint named `primary`. To configure either resource (for example, to enable high availability on the endpoint), declare a matching `databricks_postgres_branch` or `databricks_postgres_endpoint` with `replace_existing = true`. Terraform takes ownership of the existing resource by matching on those known IDs.

Create a basic project:

```hcl
resource "databricks_postgres_project" "app" {
  project_id = "my-app"
  spec = {
    pg_version             = 17
    display_name           = "My Application"
    enable_pg_native_login = false
  }
}
```

Run these commands to format your configuration and create the project:

```bash
terraform fmt
terraform apply
```

`enable_pg_native_login = false` is the default for new projects. To allow native Postgres roles to connect with static passwords, set it to `true`. See [Manage password connections](<../manage_roles/_index.md>).

By default, removing a `databricks_postgres_project` from your configuration and running `terraform apply` soft-deletes the project. It is retained for 7 days. To permanently delete the project immediately, add `purge_on_delete = true` to the resource block before removing it. See [Step 9: Delete a project](#9-delete-a-project) for details.

### 3. Get a project

Get information about the project you just created using a data source:

```hcl
data "databricks_postgres_project" "this" {
  name = databricks_postgres_project.app.name
}

output "project_name" {
  value = data.databricks_postgres_project.this.name
}

output "project_pg_version" {
  value = try(data.databricks_postgres_project.this.status.pg_version, null)
}

output "project_display_name" {
  value = try(data.databricks_postgres_project.this.status.display_name, null)
}
```

Tip

Data sources return values in the `status` field. Use `try()` to safely access fields that might not be available in all provider versions.

Run these commands to apply the configuration and view the project details:

```bash
terraform apply
terraform output
```

### 4. Create a branch

Branches provide isolated database environments within a project.

Note

A default `production` branch is created automatically when you create a project, and includes an implicit read-write endpoint named `primary`. When you create additional branches like the dev branch below, each new branch also gets its own implicit `primary` read-write endpoint. Step 5 shows how to bring that endpoint under Terraform management.

In this example, you create a development branch:

```hcl
resource "databricks_postgres_branch" "dev" {
  branch_id = "dev"
  parent    = databricks_postgres_project.app.name
  spec = {
    no_expiry = true
  }
}

output "dev_branch_name" {
  value = databricks_postgres_branch.dev.name
}
```

Run these commands to create the branch and view its name:

```bash
terraform apply
terraform output dev_branch_name
```

### 5. Create an endpoint

Endpoints provide compute resources for executing queries against a branch.

Note

Every branch you create includes an implicitly created read-write endpoint named `primary`. To bring it under Terraform management and apply your own configuration to it, declare a `databricks_postgres_endpoint` resource with `endpoint_id = "primary"` and set `replace_existing = true`. This tells Terraform to take ownership of the existing endpoint instead of trying to create a new one. Without `replace_existing`, the apply fails with a conflicting-operations error.

Take ownership of the dev branch's primary endpoint and apply your configuration to it:

```hcl
resource "databricks_postgres_endpoint" "dev_primary" {
  endpoint_id = "primary"
  parent      = databricks_postgres_branch.dev.name
  spec = {
    endpoint_type = "ENDPOINT_TYPE_READ_WRITE"
  }
  replace_existing = true
}

output "dev_endpoint_name" {
  value = databricks_postgres_endpoint.dev_primary.name
}
```

Run these commands to apply the configuration and view the endpoint name:

```bash
terraform apply
terraform output dev_endpoint_name
```

For other endpoint patterns, including read-only replicas and custom autoscaling, see the [`databricks_postgres_endpoint`](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/postgres_endpoint) reference.

### 6. List endpoints

List the endpoints in your development branch to view details about the read-write endpoint you created:

```hcl
data "databricks_postgres_endpoints" "dev" {
  parent = databricks_postgres_branch.dev.name
}

output "dev_endpoint_names" {
  value = [for e in data.databricks_postgres_endpoints.dev.endpoints : e.name]
}

output "dev_endpoint_types" {
  value = [
    for e in data.databricks_postgres_endpoints.dev.endpoints :
    try(e.status.endpoint_type, null)
  ]
}
```

Run these commands to apply the configuration and view the endpoint details:

```bash
terraform apply
terraform output dev_endpoint_names
terraform output dev_endpoint_types
```

Tip

When you run `terraform apply` and only outputs change (no infrastructure changes), Terraform shows "Changes to Outputs" and updates the state without modifying resources.

### 7. List branches

List all branches in your project. This returns two branches: the production branch that was created automatically with your project, and the development branch you created in a preceding step:

```hcl
data "databricks_postgres_branches" "all" {
  parent = databricks_postgres_project.app.name
}

output "branch_names" {
  value = [for b in data.databricks_postgres_branches.all.branches : b.name]
}
```

Run these commands to apply the configuration and view the branch names:

```bash
terraform apply
terraform output branch_names
```

### 8. Delete a branch

Now delete the development branch you created earlier. This is a typical workflow: create a branch for development or testing, and delete it when you're finished.

You delete resources by removing their declarations from your configuration and running `terraform apply`. Terraform plans to destroy the resources that are no longer declared.

Remove the following from your configuration files:

- The `databricks_postgres_branch.dev` resource and its outputs.
- The `databricks_postgres_endpoint.dev_primary` resource and its outputs.
- Any data source that references the deleted branch. For example, the `data "databricks_postgres_endpoints" "dev"` block from step 6 (and its `dev_endpoint_names` and `dev_endpoint_types` outputs), because its `parent = databricks_postgres_branch.dev.name` fails once the branch is gone.

Then apply the change:

```bash
terraform apply
```

Review the destruction plan before you confirm.

Note

Terraform destroys the endpoint before the branch on its own. The endpoint's `parent = databricks_postgres_branch.dev.name` creates a dependency, so Terraform orders the operations correctly without any extra configuration.

### 9. Delete a project

When you remove a `databricks_postgres_project` from your configuration and run `terraform apply`, Terraform soft-deletes the project by default. The project is retained for 7 days, during which you can recover it, after which Lakebase permanently deletes it.

To delete the project and all child resources, remove them from your configuration and run:

```bash
terraform apply
```

Terraform uses the dependency graph to destroy resources in the correct order. Review the destruction plan before you confirm.

To permanently delete the project immediately, set `purge_on_delete = true` on the resource before removing it from your configuration:

```hcl
resource "databricks_postgres_project" "app" {
  project_id      = "my-app"
  purge_on_delete = true  # Permanently delete on apply. Omit to soft-delete (7-day retention).
  spec = {
    pg_version   = 17
    display_name = "My Application"
  }
}
```

Run `terraform apply` to push the flag into state, then remove the resource from your configuration and run `terraform apply` again.

Note

Creating a new project with the same `project_id` as a soft-deleted project during the 7-day retention period fails. To reuse the same project ID, recover the existing project first, force a hard deletion with `purge_on_delete = true`, or wait for the retention period to expire.

To recover a soft-deleted project before the 7-day retention period expires, use the CLI or API.

Tip

To prevent accidental deletion of a production project, add a `lifecycle` block:

```hcl
resource "databricks_postgres_project" "app" {
  project_id = "my-app"
  spec       = { ... }

  lifecycle {
    prevent_destroy = true
  }
}
```

This causes `terraform apply` to fail with an error instead of deleting the project. Remove `prevent_destroy = true` when you intentionally want to destroy the resource.
