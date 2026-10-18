---
id: "TOOLS/Databricks/MS_Learn/23_Developers/flows/02_Declarative_Automation_Bundles_for"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/flows"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CI/CD workflows on Databricks - Declarative Automation Bundles for CI/CD

[← Core principles of CI/CD](<01_Core_principles_of_CI_CD.md>) · [CI/CD for machine learning →](<03_CI_CD_for_machine_learning.md>) · section 2/5 of [CI/CD workflows on Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about CI/CD workflows and CI/CD best practices on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/flows](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/flows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Declarative Automation Bundles (formerly known as Databricks Asset Bundles) offer a powerful, unified approach to managing code, workflows, and infrastructure within the Databricks ecosystem and are recommended for your CI/CD pipelines. By bundling these elements into a single YAML-defined unit, bundles simplify deployment and ensure consistency across environments. However, for users accustomed to traditional CI/CD workflows, adopting bundles may require a shift in mindset.

For example, Java developers are used to building JARs with Maven or Gradle, running unit tests with JUnit, and integrating these steps into CI/CD pipelines. Similarly, Python developers often package code into wheels and test with pytest, while SQL developers focus on query validation and notebook management. With bundles, these workflows converge into a more structured and prescriptive format, emphasizing bundling code and infrastructure for seamless deployment.

The following sections explore how developers can adapt their workflows to leverage bundles effectively.

To quickly get started with Declarative Automation Bundles, try a tutorial: [Develop a job with Declarative Automation Bundles](<../jobs_tutorial/_index.md>) or [Develop pipelines with Declarative Automation Bundles](<../pipelines_tutorial/_index.md>).

### Source control

Bundles enable you to easily contain everything - source code, build artifacts, and configuration files - and locate them in the same source code repository, but you can also separate bundle configuration files from code-related files. The choice depends on your team's workflow, project complexity, and CI/CD requirements, but to simplify workflows and best practices sharing, Databricks recommends that you use a single repository for both code and bundle configuration.

In addition, Databricks recommends a trunk-based branching strategy to minimize merge conflicts and ensure the main branch is always in a deployable state, and always use versioned artifacts, such as Git commit hashes, when uploading to Databricks or external storage to ensure traceability and rollback capabilities.

For more information about these best practices, see [Source control](<../best_practices/01_Source_control.md#source-control>).

### CI/CD workflow with bundles

A recommended simple workflow using Declarative Automation Bundles is the following:

1. Compile and test the code
   - Triggered on a pull request or a commit to the main branch.
   - Compile code and run unit tests.
   - Output a versioned file, for example, `my-app-1.0.jar`.
2. Upload and store the compiled file, such as a JAR, to a Databricks Unity Catalog volume.
   - Store the compiled file in a Databricks Unity Catalog volume or an artifact repository like AWS S3 or Azure Blob Storage.
   - Use a versioning scheme tied to Git commit hashes or semantic versioning, for example, `dbfs:/mnt/artifacts/my-app-${{ github.sha }}.jar`.
3. Validate the bundle
   - Run `databricks bundle validate` to ensure that the `databricks.yml` configuration is correct.
   - This step ensures that misconfigurations, for example, missing libraries, are caught early.
4. Deploy the bundle
   - Use `databricks bundle deploy` to deploy the bundle to a staging or production environment.
   - Reference the uploaded compiled library in `databricks.yml`. For information about referencing libraries, see [Declarative Automation Bundles library dependencies](<../library_dependencies/_index.md>).
