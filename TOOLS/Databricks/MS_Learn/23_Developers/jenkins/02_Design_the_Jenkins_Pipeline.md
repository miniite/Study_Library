---
id: "TOOLS/Databricks/MS_Learn/23_Developers/jenkins/02_Design_the_Jenkins_Pipeline"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/jenkins"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CI/CD with Jenkins on Azure Databricks - Design the Jenkins Pipeline

[← Local development machine setup](<01_Local_development_machine_setup.md>) · [Validate the Databricks Asset Bundle →](<03_Validate_the_Databricks_Asset_Bund.md>) · section 2/8 of [CI/CD with Jenkins on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how to set up a CI/CD pipeline on Azure Databricks using Jenkins, an open source automation server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/jenkins](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/jenkins); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Jenkins provides a few different project types to create CI/CD pipelines. This example implements a Jenkins Pipeline. Jenkins Pipelines provide an interface to define stages in a Jenkins Pipeline by using [Groovy](http://groovy-lang.org/) code to call and configure Jenkins plugins.

You write a Jenkins Pipeline definition in a text file called a *Jenkinsfile*, which in turn is checked into a project's source control repository. For more information, see [Jenkins Pipeline](https://jenkins.io/doc/book/pipeline/). Here is the Jenkins Pipeline for this article's example. In this example `Jenkinsfile`, replace the following placeholders:

- Replace `<user-name>` and `<repo-name>` with the username and repository name for your hosted by your third-part Git provider. This article uses a GitHub URL as an example.
- Replace `<release-branch-name>` with the name of the release branch in your repository. For example, this could be `main`.
- Replace `<databricks-cli-installation-path>` with the path on your local development machine where the Databricks CLI is installed. For example, on macOS this could be `/usr/local/bin`.
- Replace `<jq-installation-path>` with the path on your local development machine where `jq` is installed. For example, on macOS this could be `/usr/local/bin`.
- Replace `<job-prefix-name>` with some string to help uniquely identify the jobs that are created in your workspace for this example. For example, this could be `jenkins-demo`.
- Notice that `BUNDLETARGET` is set to `dev`, which is the name of the Declarative Automation Bundles target that is defined later in this article. In real-world implementations change this to the name of your own bundle target. More details about bundle targets are provided later in this article.

Here is the `Jenkinsfile`, which must be added to the root of your repository:

```groovy
// Filename: Jenkinsfile
node {
  def GITREPOREMOTE = "https://github.com/<user-name>/<repo-name>.git"
  def GITBRANCH     = "<release-branch-name>"
  def DBCLIPATH     = "<databricks-cli-installation-path>"
  def JQPATH        = "<jq-installation-path>"
  def JOBPREFIX     = "<job-prefix-name>"
  def BUNDLETARGET  = "dev"

  stage('Checkout') {
    git branch: GITBRANCH, url: GITREPOREMOTE
  }
  stage('Validate Bundle') {
    sh """#!/bin/bash
          ${DBCLIPATH}/databricks bundle validate -t ${BUNDLETARGET}
       """
  }
  stage('Deploy Bundle') {
    sh """#!/bin/bash
          ${DBCLIPATH}/databricks bundle deploy -t ${BUNDLETARGET}
       """
  }
  stage('Run Unit Tests') {
    sh """#!/bin/bash
          ${DBCLIPATH}/databricks bundle run -t ${BUNDLETARGET} run-unit-tests
       """
  }
  stage('Run Notebook') {
    sh """#!/bin/bash
          ${DBCLIPATH}/databricks bundle run -t ${BUNDLETARGET} run-dabdemo-notebook
       """
  }
  stage('Evaluate Notebook Runs') {
    sh """#!/bin/bash
          ${DBCLIPATH}/databricks bundle run -t ${BUNDLETARGET} evaluate-notebook-runs
       """
  }
  stage('Import Test Results') {
    def DATABRICKS_BUNDLE_WORKSPACE_ROOT_PATH
    def getPath = "${DBCLIPATH}/databricks bundle validate -t ${BUNDLETARGET} | ${JQPATH}/jq -r .workspace.file_path"
    def output = sh(script: getPath, returnStdout: true).trim()

    if (output) {
      DATABRICKS_BUNDLE_WORKSPACE_ROOT_PATH = "${output}"
    } else {
      error "Failed to capture output or command execution failed: ${getPath}"
    }

    sh """#!/bin/bash
          ${DBCLIPATH}/databricks workspace export-dir \
          ${DATABRICKS_BUNDLE_WORKSPACE_ROOT_PATH}/Validation/Output/test-results \
          ${WORKSPACE}/Validation/Output/test-results \
          -t ${BUNDLETARGET} \
          --overwrite
       """
  }
  stage('Publish Test Results') {
    junit allowEmptyResults: true, testResults: '**/test-results/*.xml', skipPublishingChecks: true
  }
}
```

The remainder of this article describes each stage in this Jenkins Pipeline and how to set up the artifacts and commands for Jenkins to run at that stage.

## Pull the latest artifacts from the third-party repository

The first stage in this Jenkins Pipeline, the `Checkout` stage, is defined as follows:

```groovy
stage('Checkout') {
  git branch: GITBRANCH, url: GITREPOREMOTE
}
```

This stage makes sure that the working directory that Jenkins uses on your local development machine has the latest artifacts from your third-party Git repository. Typically, Jenkins sets this working directory to `<your-user-home-directory>/.jenkins/workspace/<pipeline-name>`. This enables you on the same local development machine to keep your own copy of artifacts in development separate from the artifacts that Jenkins uses from your third-party Git repository.
