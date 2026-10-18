---
id: "TOOLS/Databricks/MS_Learn/23_Developers/azure_devops/01_About_the_example"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/azure-devops"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Continuous integration and delivery on Azure Databricks using Azure DevOps - About the example

[← overview](<_index.md>) · [Prerequisites →](<02_Prerequisites.md>) · section 1/6 of [Continuous integration and delivery on Azure Databricks using Azure DevOps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to use Azure DevOps to enable CI/CD for Azure Databricks projects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/azure-devops](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/azure-devops); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article's example uses two pipelines to gather, deploy, and run example Python code and Python notebooks that are stored in a remote Git repository.

The first pipeline, known as the *build* pipeline, prepares build artifacts for the second pipeline, known as the *release* pipeline. Separating the build pipeline from the release pipeline allows you to create a build artifact without deploying it or to simultaneously deploy artifacts from multiple builds. To construct the build and release pipelines:

1. Create an Azure virtual machine for the build pipeline.
2. Copy the files from your Git repository to the virtual machine.
3. Create a gzip'ed tar file that contains the Python code, Python notebooks, and related build, deployment, and run settings files.
4. Copy the gzip'ed tar file as a zip file into a location for the release pipeline to access.
5. Create another Azure virtual machine for the release pipeline.
6. Get the zip file from the build pipeline's location and then unpackages the zip file to get the Python code, Python notebooks, and related build, deployment, and run settings files.
7. Deploy the Python code, Python notebooks, and related build, deployment, and run settings files to your remote Azure Databricks workspace.
8. Build the Python wheel library's component code files into a Python wheel file.
9. Run unit tests on the component code to check the logic in the Python wheel file.
10. Run the Python notebooks, one of which calls the Python wheel file's functionality.
