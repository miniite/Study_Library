---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/iac/01_Choose_Infrastructure_as_Code_tool"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/iac"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 7: Plan Infrastructure as Code approach - Choose Infrastructure as Code tools

[← overview](<_index.md>) · [Cloud-native Infrastructure as Code tools →](<02_Cloud_native_Infrastructure_as_Cod.md>) · section 1/6 of [Phase 7: Plan Infrastructure as Code approach](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Design Infrastructure as Code strategy using Terraform, Declarative Automation Bundles, and cloud-native tools to automate Azure Databricks deployments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/iac](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/iac); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Terraform (recommended for lakehouse infrastructure)

Terraform is a third-party IaC tool that has large support across industries. It is the most popular third-party IaC tool, with an officially supported Terraform provider from Azure Databricks. The Terraform provider documentation at terraform.io provides examples and guidance to help you get started quickly.

**Terraform capabilities**

- Manage Azure Databricks account resources (for example, workspaces, networks, storage configurations).
- Manage workspace resources (for example, clusters, jobs, notebooks, Unity Catalog resources).
- Cloud-agnostic: Works across AWS, Azure, and GCP with the same language.
- Large ecosystem with modules and best practices.
- Official support from Azure Databricks.

**Terraform deployment patterns**

- **Account-level infrastructure**: Workspaces, networks, storage credentials, metastores.
- **Workspace-level configuration**: Cluster policies, instance pools, workspace settings.
- **Unity Catalog resources**: Catalogs, schemas, external locations, storage credentials.
- **Notebooks and repos**: Deploy notebooks and Git repositories to workspaces.
- **Secrets**: Manage secrets in Azure Databricks secret scopes.

**Best practices for Terraform**

- Use Terraform modules to create reusable patterns for your organization.
- Store Terraform state in remote backends (for example, S3, Azure Blob Storage, GCS) with state locking.
- Use Terraform workspaces or separate state files to isolate environments (for example, dev, staging, prod).
- Use Terraform variables and `tfvars` files to parameterize configurations.
- Enable plan review in CI/CD pipelines before applying changes.
- Tag all resources consistently for cost attribution and governance.
- Document modules and maintain a module registry.
- Use the official Azure Databricks Terraform provider examples as starting points.

For Terraform provider documentation and examples, see the [Azure Databricks Terraform Registry](https://registry.terraform.io/providers/databricks/databricks/latest/docs).

### Declarative Automation Bundles (recommended for data and AI resources)

Declarative Automation Bundles is a first-party infrastructure-as-code tool from Azure Databricks that enables consistent packaging and deployment of data and AI resources. It offers official support and integration with Azure Databricks workspaces.

**Declarative Automation Bundles capabilities**

- Deploy jobs, pipelines, and notebooks.
- Deploy and manage ML models.
- Manage deployment across environments (for example, dev, staging, prod).
- Source control integration with Git.
- CI/CD integration with GitHub Actions, Azure DevOps, GitLab CI.
- Templating for common patterns.

**Declarative Automation Bundles use cases**

- Deploy data engineering workflows and Lakeflow pipelines.
- Deploy machine learning workflows and model serving endpoints.
- Deploy notebooks and SQL queries.
- Manage environment-specific configurations.
- Automate promotion from dev to staging to production.

**Best practices for Declarative Automation Bundles**

- Use Declarative Automation Bundles for data and AI workloads (for example, jobs, pipelines, models).
- Use Terraform for infrastructure resources (for example, workspaces, networks, Unity Catalog).
- Use Declarative Automation Bundles templates for common use cases.
- Integrate with CI/CD pipelines for automated deployments.
- Use environment-specific configurations for dev/staging/prod.
- Version control bundle definitions in Git.

For Declarative Automation Bundles documentation, see [What are Declarative Automation Bundles?](<../../23_Developers/bundles_ac2b9f.md>).
