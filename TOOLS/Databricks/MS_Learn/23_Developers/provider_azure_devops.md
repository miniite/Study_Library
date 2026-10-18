---
id: "TOOLS/Databricks/MS_Learn/23_Developers/provider_azure_devops"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/provider-azure-devops"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable workload identity federation for Azure DevOps Pipelines

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/provider-azure-devops)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to enable OAuth token federation for your Databricks CI/CD flows that use Azure DevOps Pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/provider-azure-devops](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/provider-azure-devops); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks OAuth token federation, also known as OpenID Connect (OIDC), allows your automated workloads running outside of Databricks to securely access Databricks without the need for Databricks secrets. See [Authenticate access to Azure Databricks using OAuth token federation](<oauth_federation.md>).

To enable workload identity federation for Azure DevOps Pipelines:

1. [Create a federation policy](#policy)
2. [Configure Azure DevOps Pipeline YAML](#configure-idp)

After you enable workload identity federation, the Databricks SDKs and the Databricks CLI automatically fetch workload identity tokens from Azure DevOps Pipelines and exchange them for Databricks OAuth tokens.

## Create a federation policy

First, create a custom workload identity federation policy. For instructions, see [Configure a service principal federation policy](<oauth_federation_policy/_index.md>). For Azure DevOps, set the following values for the policy:

- **Issuer URL:** `https://vstoken.dev.azure.com/<org_id>`, where `<org-id>` is the GUID of your Azure DevOps organization
- **Audiences:** `api://AzureADTokenExchange`
- **Subject:** `p://<org-name>/<project-name>/<pipeline-name>` where `<org-name>` is your Azure DevOps organization name, `<project-name>` is your Azure DevOps project name and `<pipeline-name>` is the name of your Azure DevOps pipeline

For example, the following [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) command creates a federation policy for an organization ID `7f1078d6-b20d-4a20-9d88-05a2f0d645a3` and a Databricks service principal numeric ID of `5581763342009999`:

```bash
databricks account service-principal-federation-policy create 5581763342009999 --json '{
  "oidc_policy": {
	"issuer": "https://vstoken.dev.azure.com/7f1078d6-b20d-4a20-9d88-05a2f0d645a3",
	"audiences": [
  	    "api://AzureADTokenExchange"
	],
	"subject": "p://my-org/my-project/my-pipeline"
  }
}
'
```

## Configure Azure DevOps Pipeline YAML

Next, configure the Azure DevOps Pipeline YAML file. Set the following environment variables:

- `DATABRICKS_AUTH_TYPE`: `azure-devops-oidc`
- `DATABRICKS_HOST`: Your Databricks workspace URL
- `DATABRICKS_CLIENT_ID`: The service principal (application) ID
- `SYSTEM_ACCESSTOKEN`: Map the `$(System.AccessToken)` pipeline variable to this environment variable

```yaml
trigger: none
pool: test # my self-hosted pool name

variables:
  DATABRICKS_HOST: https://my-workspace.cloud.databricks.com/
  DATABRICKS_AUTH_TYPE: azure-devops-oidc
  DATABRICKS_CLIENT_ID: a1b2c3d4-ee42-1eet-1337-f00b44r

steps:
  - script: |
      databricks current-user me
    displayName: 'Display Databricks current user information'
    env:
      SYSTEM_ACCESSTOKEN: $(System.AccessToken)
```
