---
id: "TOOLS/Databricks/MS_Learn/23_Developers/azure_sp/04_Terraform"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authenticate with Microsoft Entra service principals - Terraform

[← Databricks Connect](<03_Databricks_Connect.md>) · [Databricks SDK for Python →](<05_Databricks_SDK_for_Python.md>) · section 4/7 of [Authenticate with Microsoft Entra service principals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how to set up authentication for Azure Databricks by using Microsoft Entra service principals.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For [account-level operations](https://docs.databricks.com/api/account), for [default authentication](<../unified_auth.md#order-of-eval>):

```
provider "databricks" {
  alias = "accounts"
}
```

For direct configuration, replace the placeholders with values from the console or some other configuration store, such as [HashiCorp Vault](https://developer.hashicorp.com/vault/docs/what-is-vault). See also [Vault Provider](https://registry.terraform.io/providers/hashicorp/vault/latest/docs). In this case, the Azure Databricks account console URL is `https://accounts.azuredatabricks.net`:

```
provider "databricks" {
  alias               = "accounts"
  host                = <your-account-console-url>
  account_id          = <your-account-id>
  azure_tenant_id     = <your-azure-tenant-id>
  azure_client_id     = <your-azure-client-id>
  azure_client_secret = <your-azure-client-secret>
}
```

For [workspace-level operations](https://docs.databricks.com/api/workspace), for [default authentication](<../unified_auth.md#order-of-eval>):

```
provider "databricks" {
  alias = "workspace"
}
```

For direct configuration, replace the placeholders with values from the console or some other configuration store, such as [HashiCorp Vault](https://developer.hashicorp.com/vault/docs/what-is-vault). See also [Vault Provider](https://registry.terraform.io/providers/hashicorp/vault/latest/docs). In this case, the host is the Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`:

```
provider "databricks" {
  alias               = "workspace"
  host                = <your-workspace-url>
  azure_tenant_id     = <your-azure-tenant-id>
  azure_client_id     = <your-azure-client-id>
  azure_client_secret = <your-azure-client-secret>
}
```

Databricks recommends using `host` and explicitly assigning the Microsoft Entra service principal to the workspace. Alternatively, use `azure_workspace_resource_id` with the Azure resource ID. This approach requires Contributor or Owner permissions on the Azure resource, or a custom role with specific Azure Databricks permissions.

For more information about authenticating with the Databricks Terraform provider, see [Authentication](https://registry.terraform.io/providers/databricks/databricks/latest/docs#authentication).
