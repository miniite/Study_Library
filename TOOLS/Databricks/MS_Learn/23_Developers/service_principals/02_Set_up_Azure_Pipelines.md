---
id: "TOOLS/Databricks/MS_Learn/23_Developers/service_principals/02_Set_up_Azure_Pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/service-principals"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Service principals for CI/CD - Set up Azure Pipelines

[← Requirements + Set up GitHub Actions](<01_Requirements_Set_up_GitHub_Actions.md>) · [Set up GitLab CI/CD →](<03_Set_up_GitLab_CI_CD.md>) · section 2/3 of [Service principals for CI/CD](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to use service principals with CI/CD for Azure Databricks projects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/service-principals](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/service-principals); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Azure Pipelines](https://azure.microsoft.com/services/devops/pipelines/) must be able to access your Azure Databricks workspace. If you also want to use Azure Databricks [Git folders](<../repos.md>), your workspace must be able to access Azure Pipelines.

Azure Pipelines YAML pipeline files rely on environment variables to access your Azure Databricks workspace. These environment variables include ones such as:

- `DATABRICKS_HOST`, which is the value `https://` followed by your [workspace instance name](<../../05_Workspace_UI/workspace_details.md#workspace-url>), for example `adb-1234567890123456.7.azuredatabricks.net`.
- `DATABRICKS_TOKEN`, which is the value of the `token_value` value that you copied after you created the Microsoft Entra ID token for the Microsoft Entra ID managed service principal.

To add these environment variables to your Azure pipeline, see [Use Azure Key Value secrets in Azure Pipelines](https://learn.microsoft.com/en-us/azure/devops/pipelines/release/azure-key-vault) and [Set secret variables](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/variables#secret-variables) in the Azure documentation.

See also the following Databricks blog:

- [Implementing CI/CD on Databricks Using Databricks Notebooks and Azure DevOps](https://databricks.com/blog/2021/09/20/part-1-implementing-ci-cd-on-databricks-using-databricks-notebooks-and-azure-devops.html)

Optional for CI/CD scenarios: If your workspace uses Azure Databricks [Git folders](<../repos.md>), and you want to enable your workspace to access Azure Pipelines, gather:

- The Microsoft Entra ID token for your service principal
- Your Azure Pipelines username

Then, see [Use a service principal with Databricks Git folders](<../automate_with_sp.md>).
