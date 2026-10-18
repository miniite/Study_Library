---
id: "TOOLS/Databricks/MS_Learn/23_Developers/best_practices/01_Source_control"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/developers/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Developer best practices on Databricks - Source control

[← overview](<_index.md>) · [Workspace configuration →](<02_Workspace_configuration.md>) · section 1/6 of [Developer best practices on Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn about development and CI/CD best practices and workflows recommended by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/developers/best-practices](https://learn.microsoft.com/en-us/azure/databricks/developers/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Version control all files

Declarative automation is built on the idea that if something isn't in version control, it doesn't exist. Hence, Databricks recommends that you version control almost every file, including:

- All notebooks and source files (`.py`, `.sql`)
- Bundle configuration files (`databricks.yml` and environment-specific YAML overrides)

However, do not commit:

- Build artifacts, such as `.jar` or `.whl` files. Instead, upload compiled binaries to Unity Catalog volumes during CI. See [upload JAR](<../examples_aa3d9c/_index.md>).
- Tokens or credentials. Use workspace-level secret management backed by a cloud secret manager (such as AWS Secrets Manager or Azure Key Vault) and sync values into Databricks secret scopes. See [Secret management](<../../26_Security_compliance/secrets/_index.md>).
- Local data examples and files with PII. Use `.gitignore` to exclude them.

### Single repository

Databricks recommends that you use a single repository for all of your code (source code and configuration files), as it makes collaboration, and code and best practices sharing for both humans and AI easier. If you have multiple bundles for separate deployment lifecycles, keep them in a single repository.

The one exception to the single repository recommendation is in regulated industries where multiple repositories are necessary for confidentiality purposes.

### Trunk-based branching strategy

To minimize merge conflicts and ensure the main branch is always in a deployable state, use a trunk-based branching strategy.

A simple workflow would be:

1. Develop locally or in the workspace and deploy to a Databricks development workspace to test changes.
2. Create a short-lived feature branch to version control updates and regularly sync your local or workspace changes.
3. When testing is finished, merge the feature branch into the main branch.
4. CI/CD automatically deploys the main branch to a staging workspace and automated tests are triggered.
5. When the staging tests and checks pass, CI/CD deploys the main branch to a production workspace.

These steps are outlined in the following diagram:

![Declarative Automation Bundles CI/CD branching strategy](<../../_media/bundles_branching_a4d503_58ebe6.png>)
