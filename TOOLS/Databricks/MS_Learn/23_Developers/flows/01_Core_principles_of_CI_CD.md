---
id: "TOOLS/Databricks/MS_Learn/23_Developers/flows/01_Core_principles_of_CI_CD"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/flows"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CI/CD workflows on Databricks - Core principles of CI/CD

[← overview](<_index.md>) · [Declarative Automation Bundles for CI/CD →](<02_Declarative_Automation_Bundles_for.md>) · section 1/5 of [CI/CD workflows on Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn about CI/CD workflows and CI/CD best practices on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/flows](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/flows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Effective CI/CD pipelines share foundational principles regardless of implementation specifics. The following universal best practices apply across organizational preferences, developer workflows, and cloud environments, and ensure consistency across diverse implementations, whether your team prioritizes notebook-first development or infrastructure-as-code workflows. Adopt these principles as guardrails while tailoring specifics to your organization's technology stack and processes.

- Version control everything
  - Store notebooks, scripts, infrastructure definitions (IaC), and job configurations in Git.
  - Use branching strategies, such as Gitflow, that are aligned with standard development, staging, and production deployment environments.
- Automate testing
  - Implement unit tests for business logic using libraries, such as [pytest](https://docs.pytest.org/) for Python and [ScalaTest](https://www.scalatest.org/) for Scala.
  - Validate notebook and workflow functionality with tools, such as Databricks CLI [bundle validate](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#validate).
  - Use integration tests for workflows and data pipelines, such as chispa for Spark DataFrames.
- Employ Infrastructure as Code (IaC)
  - Define clusters, jobs, and workspace configurations with [Declarative Automation Bundles](<../bundles_ac2b9f.md>) YAML or [Terraform](<../terraform/_index.md>).
  - Parameterize instead of hardcoding environment-specific settings, such as cluster size and secrets.
- Isolate environments
  - Maintain separate workspaces for development, staging, and production.
  - Use [MLflow Model Registry](<../../15_Machine_learning/models/_index.md>) for model versioning across environments.
- Choose tools that match your cloud ecosystem:
  - Azure: Azure DevOps and Declarative Automation Bundles or Terraform.
  - AWS: GitHub Actions and Declarative Automation Bundles or Terraform.
  - GCP: Cloud Build and Declarative Automation Bundles or Terraform.
- Monitor and automate rollbacks
  - Track deployment success rates, job performance, and test coverage.
  - Implement automated rollback mechanisms for failed deployments.
- Unify asset management
  - Use [Declarative Automation Bundles](<../bundles_ac2b9f.md>) to deploy code, jobs, and infrastructure as a single unit. Avoid siloed management of notebooks, libraries, and workflows.

Note

Databricks recommends workload identity federation for CI/CD authentication. Workload identity federation eliminates the need for Databricks secrets, which makes it the most secure way to authenticate your automated flows to Databricks. See [Enable workload identity federation in CI/CD](<../oauth_federation_provider.md>).
