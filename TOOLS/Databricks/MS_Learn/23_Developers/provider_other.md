---
id: "TOOLS/Databricks/MS_Learn/23_Developers/provider_other"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/provider-other"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable workload identity federation for Terraform Cloud, Bitbucket Pipelines, or Jenkins

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/provider-other)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to enable OAuth token federation, also known as OIDC, for your Databricks CI/CD flows that use Terraform Cloud, Bitbucket Pipelines, or Jenkins.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/provider-other](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/provider-other); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks OAuth token federation, also known as OpenID Connect (OIDC), allows your automated workloads running outside of Databricks to securely access Databricks without the need for Databricks secrets. See [Authenticate access to Azure Databricks using OAuth token federation](<oauth_federation.md>).

To enable workload identity federation for Terraform Cloud, Atlassian Bitbucket Pipelines, or Jenkins:

1. [Create a federation policy](#policy)
2. [Configure the identity provider](#configure-idp)

After you enable workload identity federation, the Databricks SDKs and the Databricks CLI automatically fetch workload identity tokens from the identity provider and exchange them for Databricks OAuth tokens.

## Create a federation policy

First, create a custom workload identity federation policy. For instructions, see [Configure a service principal federation policy](<oauth_federation_policy/_index.md>). You will need to set the following values:

- **Issuer URL:** Typically the provider's token URL
- **Audiences:** Typically an organization identifier
- **Subject:** Typically a value that specifies the job or project context

For example, the following [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) command creates a federation policy for a GitHub URL `https://gitlab.com/example-group` and a Databricks service principal numeric ID of `5581763342009999`:

```bash
databricks account service-principal-federation-policy create 5581763342009999 --json '{
  "oidc_policy": {
	"issuer": "https://gitlab.com/example-group",
	"audiences": [
  	  "https://gitlab.com/example-group"
	],
	"subject": "project_path:my-group/my-project:..."
  }
}'
```

## Configure the identity provider

Next, in the identity provider configuration, set the Databricks OIDC token environment variables to the provider's default identity OIDC token environment variables.

### Jenkins

To enable workload identity federation for Jenkins, set the token in `DATABRICKS_OIDC_TOKEN`. Alternatively, set the token in a file and set `DATABRICKS_OIDC_TOKEN_FILEPATH` to point to that file.

### Terraform Cloud

To enable workload identity federation for Terraform Cloud, set the `DATABRICKS_OIDC_TOKEN_ENV` environment variable to instruct Databricks SDK to search for the token in `TFC_WORKLOAD_IDENTITY_TOKEN`.

```
DATABRICKS_OIDC_TOKEN_ENV = TFC_WORKLOAD_IDENTITY_TOKEN
```

### Atlassian Bitbucket Pipelines

To enable workload identity federation for Bitbucket Pipelines, set the `DATABRICKS_OIDC_TOKEN_ENV` environment variable to instruct the Databricks SDK to search for the token in `BITBUCKET_STEP_OIDC_TOKEN`.

```yaml
image: atlassian/default-image

pipelines:
  default:
    - step:
        oidc: true
        script:
          - export DATABRICKS_CLIENT_ID=a1b2c3d4-ee42-1eet-1337-f00b44r
          - export DATABRICKS_HOST=https://my-workspace.cloud.databricks.com/
          - export DATABRICKS_OIDC_TOKEN_ENV=BITBUCKET_STEP_OIDC_TOKEN
          - export DATABRICKS_AUTH_TYPE=env-oidc
          - curl -fsSL https://raw.githubusercontent.com/databricks/setup-cli/main/install.sh | sh
          - databricks --version
          - databricks current-user me
```
