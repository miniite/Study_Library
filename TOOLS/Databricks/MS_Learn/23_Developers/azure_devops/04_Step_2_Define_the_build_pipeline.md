---
id: "TOOLS/Databricks/MS_Learn/23_Developers/azure_devops/04_Step_2_Define_the_build_pipeline"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/azure-devops"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Continuous integration and delivery on Azure Databricks using Azure DevOps - Step 2: Define the build pipeline

[← Step 1: Add the example's files to your repository](<03_Step_1_Add_the_example_s_files_to.md>) · [Step 3: Define the release pipeline →](<05_Step_3_Define_the_release_pipeline.md>) · section 4/6 of [Continuous integration and delivery on Azure Databricks using Azure DevOps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to use Azure DevOps to enable CI/CD for Azure Databricks projects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/azure-devops](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/azure-devops); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure DevOps provides a cloud-hosted user interface for defining the stages of your CI/CD pipeline using YAML. For more information about Azure DevOps and pipelines, see the [Azure DevOps documentation](https://learn.microsoft.com/en-us/azure/devops/).

In this step, you use YAML markup to define the build pipeline, which builds a deployment artifact. To deploy the code to an Azure Databricks workspace, you specify this pipeline's build artifact as input into a release pipeline. You define this release pipeline later.

To run build pipelines, Azure DevOps provides cloud-hosted, on-demand execution agents that support deployments to Kubernetes, VMs, Azure Functions, Azure Web Apps, and many more targets. In this example, you use an on-demand agent to automate building the deployment artifact.

Define this article's example build pipeline as follows:

1. Sign in to [Azure DevOps](https://azure.microsoft.com/products/devops) and then click the **Sign in** link to open your Azure DevOps project.

   Note

   If the Azure Portal displays instead of your Azure DevOps project, click **More services > Azure DevOps organizations > My Azure DevOps organizations** and then open your Azure DevOps project.
2. Click **Pipelines** in the sidebar, and then click **Pipelines** on the **Pipelines** menu.

   ![Azure DevOps Pipeline menu](<../../_media/ci_cd_demo_pipelines_d8e6a1_c6629d.png>)
3. Click the **New Pipeline** button and follow the on-screen instructions. (If you already have pipelines, click **Create Pipeline** instead.) At the end of these instructions, the pipeline editor opens. Here you define your build pipeline script in the `azure-pipelines.yml` file that appears. If the pipeline editor is not visible at the end of the instructions, select the build pipeline's name and then click **Edit**.

   You can use the Git branch selector ![Git branch selector](<../../_media/git_selector_aa986a_79711f.png>) to customize the build process for each branch in your Git repository. It is a CI/CD best practice to not do production work directly in your repository's `main` branch. This example assumes a branch named `release` exists in the repository to be used instead of `main`.

   ![Azure DevOps Pipeline editor](<../../_media/script_in_ui_d78c91_5e71a4.png>)

   The `azure-pipelines.yml` build pipeline script is stored by default in the root of the remote Git repository that you associate with the pipeline.
4. Overwrite your pipeline's `azure-pipelines.yml` file's starter contents with the following definition, and then click **Save**.

   ```yaml
   # Specify the trigger event to start the build pipeline.
   # In this case, new code merged into the release branch initiates a new build.
   trigger:
     - release

   # Specify the operating system for the agent that runs on the Azure virtual
   # machine for the build pipeline (known as the build agent). The virtual
   # machine image in this example uses the Ubuntu 22.04 virtual machine
   # image in the Azure Pipeline agent pool. See
   # https://learn.microsoft.com/azure/devops/pipelines/agents/hosted#software
   pool:
     vmImage: ubuntu-22.04

   # Download the files from the designated branch in the remote Git repository
   # onto the build agent.
   steps:
     - checkout: self
       persistCredentials: true
       clean: true

     # Generate the deployment artifact. To do this, the build agent gathers
     # all the new or updated code to be given to the release pipeline,
     # including the sample Python code, the Python notebooks,
     # the Python wheel library component files, and the related Databricks asset
     # bundle settings.
     # Use git diff to flag files that were added in the most recent Git merge.
     # Then add the files to be used by the release pipeline.
     # The implementation in your pipeline will likely be different.
     # The objective here is to add all files intended for the current release.
     - script: |
         git diff --name-only --diff-filter=AMR HEAD^1 HEAD | xargs -I '{}' cp --parents -r '{}' $(Build.BinariesDirectory)
         mkdir -p $(Build.BinariesDirectory)/Libraries/python/dabdemo/dabdemo
         cp $(Build.Repository.LocalPath)/Libraries/python/dabdemo/dabdemo/*.* $(Build.BinariesDirectory)/Libraries/python/dabdemo/dabdemo
         cp $(Build.Repository.LocalPath)/Libraries/python/dabdemo/setup.py $(Build.BinariesDirectory)/Libraries/python/dabdemo
         cp $(Build.Repository.LocalPath)/*.* $(Build.BinariesDirectory)
       displayName: 'Get Changes'

     # Create the deployment artifact and then publish it to the
     # artifact repository.
     - task: ArchiveFiles@2
       inputs:
         rootFolderOrFile: '$(Build.BinariesDirectory)'
         includeRootFolder: false
         archiveType: 'zip'
         archiveFile: '$(Build.ArtifactStagingDirectory)/$(Build.BuildId).zip'
         replaceExistingArchive: true

     - task: PublishBuildArtifacts@1
       inputs:
         ArtifactName: 'DatabricksBuild'
   ```
