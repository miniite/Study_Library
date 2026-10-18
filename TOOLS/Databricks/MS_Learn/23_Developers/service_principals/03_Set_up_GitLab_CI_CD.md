---
id: "TOOLS/Databricks/MS_Learn/23_Developers/service_principals/03_Set_up_GitLab_CI_CD"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/service-principals"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Service principals for CI/CD - Set up GitLab CI/CD

[← Set up Azure Pipelines](<02_Set_up_Azure_Pipelines.md>) · [overview ↑](<_index.md>) · section 3/3 of [Service principals for CI/CD](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to use service principals with CI/CD for Azure Databricks projects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/service-principals](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/service-principals); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[GitLab CI/CD](https://docs.gitlab.com/ee/ci/) must be able to access your Azure Databricks workspace. If you also want to use Azure Databricks [Git folders](<../repos.md>), your workspace must be able to access GitLab CI/CD.

To access your Azure Databricks workspace, GitLab CI/CD `.gitlab-ci.yml` files, such as the one as part of the [Basic Python Template](https://dbx.readthedocs.io/en/latest/guides/general/custom_templates/#default-templates) in `dbx`, rely on custom CI/CD variables such as:

- `DATABRICKS_HOST`, which is the value `https://` followed by your [workspace instance name](<../../05_Workspace_UI/workspace_details.md#workspace-url>), for example `adb-1234567890123456.7.azuredatabricks.net`.
- `DATABRICKS_TOKEN`, which is the value of the `token_value` value that you copied after you created the Microsoft Entra ID token for the service principal.

To add these custom variables to your GitLab CI/CD project, see [Add a CI/CD variable to a project](https://docs.gitlab.com/ee/ci/variables/#add-a-cicd-variable-to-a-project) in the GitLab CI/CD documentation.

If your workspace uses Databricks [Git folders](<../repos.md>), and you want to enable your workspace to access GitLab CI/CD, gather:

- The Microsoft Entra ID token for your service principal
- Your GitLab CI/CD username

Then, see [Use a service principal with Databricks Git folders](<../automate_with_sp.md>).
