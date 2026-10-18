---
id: "TOOLS/Databricks/MS_Learn/23_Developers/oauth_federation_provider"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-provider"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable workload identity federation in CI/CD

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-provider)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to enable workload identity federation, also known as OpenID Connect (OIDC), in your CI/CD pipeline in Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-provider](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-provider); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks OAuth token federation, also known as OpenID Connect (OIDC), allows your automated workloads running outside of Databricks to securely access Databricks APIs without the need for Databricks secrets. See [Authenticate access to Azure Databricks using OAuth token federation](<oauth_federation.md>). With workload identity federation, your workload authenticates to Databricks as a service principal in your Databricks account using workload identity tokens issued by the automation environment.

Important

Databricks strongly recommends using workload identity federation to authenticate to Databricks from automated workloads whenever possible, as it eliminates the need for managing and rotating Databricks secrets. This makes it more secure than other authentication mechanisms.

This section provides steps and examples for configuring the following common CI/CD tools (identity providers) to enable the [Databricks SDKs](<sdks.md>) and the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) to use workload identity federation to authenticate to Databricks.

- [GitHub Actions](<provider_github.md>)
- [Azure DevOps Pipelines](<provider_azure_devops.md>)
- [GitLab CI/CD](<provider_gitlab.md>)
- [CircleCI](<provider_circleci.md>)
- [AWS IAM workloads](<provider_aws_iam.md>)
- [Jenkins](<provider_other.md#jenkins>)
- [Terraform Cloud](<provider_other.md#tf-cloud>)
- [Atlassian Bitbucket Pipelines](<provider_other.md#bitbucket>)
