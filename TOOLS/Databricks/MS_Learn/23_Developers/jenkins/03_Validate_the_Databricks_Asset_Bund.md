---
id: "TOOLS/Databricks/MS_Learn/23_Developers/jenkins/03_Validate_the_Databricks_Asset_Bund"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/jenkins"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CI/CD with Jenkins on Azure Databricks - Validate the Databricks Asset Bundle

[← Design the Jenkins Pipeline](<02_Design_the_Jenkins_Pipeline.md>) · [Deploy the bundle to your workspace →](<04_Deploy_the_bundle_to_your_workspac.md>) · section 3/8 of [CI/CD with Jenkins on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Learn how to set up a CI/CD pipeline on Azure Databricks using Jenkins, an open source automation server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/jenkins](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/jenkins); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The second stage in this Jenkins Pipeline, the `Validate Bundle` stage, is defined as follows:

```groovy
stage('Validate Bundle') {
  sh """#!/bin/bash
        ${DBCLIPATH}/databricks bundle validate -t ${BUNDLETARGET}
     """
}
```

This stage makes sure that the bundle, which defines the workflows for testing and running your artifacts, is syntactically correct. Declarative Automation Bundles make it possible to express complete data, analytics, and ML projects as a collection of source files. See [What are Declarative Automation Bundles?](<../bundles_ac2b9f.md>).

To define the bundle for this article, create a file named `databricks.yml` in the root of the cloned repository on your local machine. In this example `databricks.yml` file, replace the following placeholders:

- Replace `<bundle-name>` with a unique programmatic name for the bundle. For example, this could be `jenkins-demo`.
- Replace `<job-prefix-name>` with some string to help uniquely identify the jobs that are created in your workspace for this example. For example, this could be `jenkins-demo`. It should match the `JOBPREFIX` value in your Jenkinsfile.
- Replace `<spark-version-id>` with the Databricks Runtime version ID for your job clusters, for example `13.3.x-scala2.12`.
- Replace `<cluster-node-type-id>` with the node type ID for your job clusters, for example `Standard_DS3_v2`.
- Notice that `dev` in the `targets` mapping is the same as the `BUNDLETARGET` in your Jenkinsfile. A bundle target specifies the host and the related deployment behaviors.

Here is the `databricks.yml` file, which must be added to the root of your repository for this example to operate correctly:

```yaml
# Filename: databricks.yml
bundle:
  name: <bundle-name>

variables:
  job_prefix:
    description: A unifying prefix for this bundle's job and task names.
    default: <job-prefix-name>
  spark_version:
    description: The cluster's Spark version ID.
    default: <spark-version-id>
  node_type_id:
    description: The cluster's node type ID.
    default: <cluster-node-type-id>

artifacts:
  dabdemo-wheel:
    type: whl
    path: ./Libraries/python/dabdemo

resources:
  jobs:
    run-unit-tests:
      name: ${var.job_prefix}-run-unit-tests
      tasks:
        - task_key: ${var.job_prefix}-run-unit-tests-task
          new_cluster:
            spark_version: ${var.spark_version}
            node_type_id: ${var.node_type_id}
            num_workers: 1
            spark_env_vars:
              WORKSPACEBUNDLEPATH: ${workspace.root_path}
          notebook_task:
            notebook_path: ./run_unit_tests.py
            source: WORKSPACE
          libraries:
            - pypi:
                package: pytest
    run-dabdemo-notebook:
      name: ${var.job_prefix}-run-dabdemo-notebook
      tasks:
        - task_key: ${var.job_prefix}-run-dabdemo-notebook-task
          new_cluster:
            spark_version: ${var.spark_version}
            node_type_id: ${var.node_type_id}
            num_workers: 1
            data_security_mode: SINGLE_USER
            spark_env_vars:
              WORKSPACEBUNDLEPATH: ${workspace.root_path}
          notebook_task:
            notebook_path: ./dabdemo_notebook.py
            source: WORKSPACE
          libraries:
            - whl: '/Workspace${workspace.root_path}/files/Libraries/python/dabdemo/dist/dabdemo-0.0.1-py3-none-any.whl'
    evaluate-notebook-runs:
      name: ${var.job_prefix}-evaluate-notebook-runs
      tasks:
        - task_key: ${var.job_prefix}-evaluate-notebook-runs-task
          new_cluster:
            spark_version: ${var.spark_version}
            node_type_id: ${var.node_type_id}
            num_workers: 1
            spark_env_vars:
              WORKSPACEBUNDLEPATH: ${workspace.root_path}
          spark_python_task:
            python_file: ./evaluate_notebook_runs.py
            source: WORKSPACE
          libraries:
            - pypi:
                package: unittest-xml-reporting

targets:
  dev:
    mode: development
```

For more information about the `databricks.yml` file, see [Declarative Automation Bundles configuration](<../settings_e2ab5f/_index.md>).
