---
id: "TOOLS/Databricks/MS_Learn/23_Developers/automate_with_terraform"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/automate-with-terraform"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Azure Databricks Git folders using Terraform

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/repos/automate-with-terraform)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure Terraform to use the Databricks provider for Git folder access with a service principal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/automate-with-terraform](https://learn.microsoft.com/en-us/azure/databricks/repos/automate-with-terraform); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Manage Azure Databricks Git folders in a fully automated environment using [Terraform](<terraform/_index.md>) and the [Databricks Terraform provider](https://registry.terraform.io/providers/databricks/databricks/latest/docs).

This topic covers two authentication approaches:

- **Personal Access Token (PAT) authentication:** Uses Git personal access tokens for repository access
- **Service principal with federated credentials:** Uses Azure service principals with OpenID Connect (OIDC) tokens for secure, token-less authentication to Azure DevOps repositories

## Authentication with personal access tokens

This approach uses Git personal access tokens for repository authentication with a service principal.

Terraform evaluates provider configurations before creating any resources, so you can't reference a resource value (such as an on-behalf-of (OBO) token) in a provider block within the same Terraform configuration. To work around this limitation, split the setup into two separate configurations:

- **Part 1: Create the service principal**: Creates the service principal and generates an OBO token.
- **Part 2: Configure Git credentials**: Uses the OBO token to authenticate as the service principal, then configures Git credentials and creates the Git folder.

### Part 1: Create the service principal

Create a `setup/` directory with a `main.tf` file.

#### Step 1: Declare the provider and variables

```
terraform {
  required_providers {
    databricks = {
      source = "databricks/databricks"
    }
  }
}

variable "databricks_host" {}

variable "databricks_admin_token" {
  sensitive = true
}

variable "service_principal_name" {}

provider "databricks" {
  host  = var.databricks_host
  token = var.databricks_admin_token
}
```

#### Step 2: Create the service principal

Choose a display name for the service principal. Terraform creates it using this name.

```
resource "databricks_service_principal" "sp" {
  display_name = var.service_principal_name
}
```

#### Step 3: Create and export the authorization token

Generate an OBO token for the service principal and export it for use in the next configuration.

```
resource "databricks_obo_token" "this" {
  application_id   = databricks_service_principal.sp.application_id
  comment          = "PAT on behalf of ${databricks_service_principal.sp.display_name}"
  lifetime_seconds = 3600
}

output "obo_token_value" {
  value     = databricks_obo_token.this.token_value
  sensitive = true
}
```

#### Step 4: Apply the configuration

From the `setup/` directory, initialize, apply, and retrieve the token:

```bash
terraform init
terraform apply
terraform output -raw obo_token_value
```

#### Step 5: Prepare variables for Part 2

Create a `terraform.tfvars` file in the `git-credentials/` directory with the OBO token and other required values:

```
databricks_host           = "https://<your-workspace>.cloud.databricks.com"
obo_token_value           = "<token from previous step>"
git_username              = "<your-git-username>"
git_provider              = "<gitHub|gitLab|azureDevOpsServices|...>"
git_personal_access_token = "<your-git-PAT>"
repo_url                  = "https://github.com/<your-org>/<your-repo>.git"
```

Note

Add `terraform.tfvars` to your `.gitignore` file to avoid committing sensitive values to version control. Terraform automatically reads this file when you run `terraform apply`.

### Part 2: Configure Git credentials

Create a separate `git-credentials/` directory with its own `main.tf` file.

#### Step 1: Declare the provider and variables

Pass the OBO token from the `setup/` configuration output as `obo_token_value` to authenticate as the service principal.

```
terraform {
  required_providers {
    databricks = {
      source = "databricks/databricks"
    }
  }
}

variable "databricks_host" {}

variable "obo_token_value" {
  sensitive = true
}

variable "git_username" {}
variable "git_provider" {}

variable "git_personal_access_token" {
  sensitive = true
}

variable "repo_url" {}

provider "databricks" {
  alias = "sp"
  host  = var.databricks_host
  token = var.obo_token_value
}
```

#### Step 2: Configure Git credentials

Set the Git credentials that the service principal will use to access your Git repository.

```
resource "databricks_git_credential" "sp" {
  provider              = databricks.sp
  git_username          = var.git_username
  git_provider          = var.git_provider
  personal_access_token = var.git_personal_access_token
}
```

#### Step 3: Create the Git folder

```
resource "databricks_repo" "this" {
  provider   = databricks.sp
  url        = var.repo_url
  depends_on = [databricks_git_credential.sp]
}
```

#### Step 4: Apply the Git credentials configuration

From the `git-credentials/` directory, initialize and apply:

```bash
terraform init
terraform apply
```

## Authentication with a service principal and federated credentials

For Azure DevOps repositories, federated identity credentials let you authenticate without storing long-lived secrets. This approach uses a service principal with an OIDC token issued by Azure DevOps pipelines, which eliminates the need for personal access tokens.

### Prerequisites

Before setting up federated identity authentication for Azure Databricks Git folders, configure the following components:

- An Azure service principal in your Azure Databricks workspace and your Azure DevOps organization. See [Use service principals & managed identities in Azure DevOps](https://learn.microsoft.com/en-us/azure/devops/integrate/get-started/authentication/service-principal-managed-identity).
- Permission to configure federated credentials for the service principal. See [Configure an app to trust an external identity provider](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation-create-trust).
- A Git repository in your Azure DevOps organization, with permissions granted for repository access.
- An Azure DevOps pipeline that can request an OIDC token.

### Step 1: Configure variables

Specify values for the following variables in a `terraform.tfvars` file:

- `databricks_host`: The URL of your Azure Databricks workspace, for example `https://adb-123417477717.17.azuredatabricks.net`
- `entra_client_id`: The client ID of the Azure service principal
- `entra_client_secret`: The client secret for the Azure service principal
- `entra_tenant_id`: The Microsoft Entra ID where the service principal is registered
- `ado_repo_url`: The HTTPS URL of the Git repository in Azure DevOps

### Step 2: Configure the Azure Databricks provider

In your Terraform configuration, use the official `databricks` provider. Authentication for the provider can use your organization’s standard method, such as environment variables in continuous integration (CI) or a service principal when running Terraform from a secure workstation.

```
terraform {
  required_providers {
    databricks = {
      source = "databricks/databricks"
    }
  }
}

provider "databricks" {
  host                = var.databricks_host
  azure_client_id     = var.entra_client_id
  azure_client_secret = var.entra_client_secret
  azure_tenant_id     = var.entra_tenant_id
}
```

### Step 3: Create a federated Git credential for Azure DevOps

This credential tells Azure Databricks to use Microsoft Entra ID-backed federation for Azure DevOps.

```
resource "databricks_git_credential" "sp_ado" {
  git_provider            = "azureDevOpsServicesAad"
  is_default_for_provider = true
}
```

### Step 4: Point a Git folder at your Azure DevOps repository

Create or update the Git folder to use your Azure DevOps repository URL.

```
resource "databricks_repo" "this" {
  url        = var.ado_repo_url
  depends_on = [databricks_git_credential.sp_ado]
}
```
