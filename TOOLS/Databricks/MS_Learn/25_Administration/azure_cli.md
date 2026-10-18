---
id: "TOOLS/Databricks/MS_Learn/25_Administration/azure_cli"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/azure-cli"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy a workspace with the Azure CLI

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/azure-cli)

<!-- explainer:start -->
> **From Microsoft Learn** - Create an Azure Databricks workspace from the command line using the Azure CLI, including sign-in and deployment steps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/azure-cli](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/azure-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create an Azure Databricks workspace from the command line using the Azure CLI.

## Step 1: Sign in

Sign in using the [az login](https://learn.microsoft.com/en-us/cli/azure/reference-index) command if you're using a local install of the CLI.

```
az login
```

To sign in with a user account or service principal, see [Sign in with the Azure CLI](<../23_Developers/azure_cli_login.md>).

## Step 2: Install the Azure CLI extension

When working with extension references for the Azure CLI, you must first install the extension. Azure CLI extensions give you access to experimental and pre-release commands that have not yet shipped as part of the core CLI. To learn more about extensions including updating and uninstalling, see [Use extensions with Azure CLI](https://learn.microsoft.com/en-us/cli/azure/azure-cli-extensions-overview).

Install the [extension for databricks](https://learn.microsoft.com/en-us/cli/azure/ext/databricks/databricks) by running the following command:

```
az extension add --name databricks
```

## Step 3: Create a resource group

Azure Databricks, like all Azure resources, must be deployed into a resource group. Resource groups allow you to organize and manage related Azure resources.

For this quickstart, create a resource group named `databricks-quickstart` in the `westus2` location with the following [az group create](https://learn.microsoft.com/en-us/cli/azure/group) command:

```
az group create --name databricks-quickstart --location westus2
```

## Step 4: Create an Azure Databricks workspace

Use the [az databricks workspace create](https://learn.microsoft.com/en-us/cli/azure/ext/databricks/databricks/workspace) create an Azure Databricks workspace.

```
az databricks workspace create
    --resource-group databricks-quickstart \
    --name mydatabricksws  \
    --location westus  \
    --sku standard
```
