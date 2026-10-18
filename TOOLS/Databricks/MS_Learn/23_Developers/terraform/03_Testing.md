---
id: "TOOLS/Databricks/MS_Learn/23_Developers/terraform/03_Testing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Terraform provider - Testing

[← Sample configuration](<02_Sample_configuration.md>) · [Additional resources →](<04_Additional_resources.md>) · section 3/4 of [Databricks Terraform provider](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to manage entire Databricks workspaces along with the rest of cloud infrastructure using a flexible, powerful tool.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Test your Terraform configurations before or after you deploy them. You can run tests analogous to unit testing before deploying resources. You can also run tests analogous to integration testing after resources are deployed. See [Tests](https://developer.hashicorp.com/terraform/language/tests) in the Terraform documentation.

Run tests analogous to integration tests against this article's sample configuration by following this process:

1. Create a file named `cluster.tftest.hcl`, and add the following code. This file tests whether the deployed cluster has the expected cluster name.

   ```
   # Filename: cluster.tftest.hcl

   run "cluster_name_test" {
     command = apply

     assert {
       condition     = databricks_cluster.this.cluster_name == var.cluster_name
       error_message = "Cluster name did not match expected name"
     }
   }
   ```
2. Create a file named `job.tftest.hcl`, and add the following code. This file tests whether the deployed job has the expected job name.

   ```
   run "job_name_test" {
     command = apply

     assert {
       condition     = databricks_job.this.name == var.job_name
       error_message = "Job name did not match expected name"
     }
   }
   ```
3. Create a file named `notebook.tftest.hcl`, and add the following code. This file tests whether the deployed notebook has the expected workspace path.

   ```
   run "notebook_path_test" {
     command = apply

     assert {
       condition     = databricks_notebook.this.path == "${data.databricks_current_user.me.home}/${var.notebook_subdirectory}/${var.notebook_filename}"
       error_message = "Notebook path did not match expected path"
     }
   }
   ```
4. Run `terraform test`. Terraform deploys each resource to the Azure Databricks workspace, runs each related test and reports its test result, and then tears down the deployed resource.

Run tests analogous to unit tests against this article's sample configuration with the following process:

- Change the line `command = apply` in each of the preceding tests to `command = plan`, and then run `terraform test`. Terraform runs each related test and reports its test result but does not deploy any resources.
- Mock the Databricks Terraform provider, which enables you to run `terraform test` without deploying resources and also without requiring any authentication credentials. See [Mocks](https://developer.hashicorp.com/terraform/language/tests/mocking) in the Terraform documentation. To run mock tests, one approach is to add the line `mock_provider "databricks" {}` to your tests and to remove the line `command = apply` or `command = plan`, for example:

```
# Filename: cluster.tftest.hcl

mock_provider "databricks" {}

run "cluster_mock_name_test" {
  assert {
    condition     = databricks_cluster.this.cluster_name == var.cluster_name
    error_message = "Cluster name did not match expected name"
  }
}
```

```
# Filename: job.tftest.hcl

mock_provider "databricks" {}

run "job_mock_name_test" {
  assert {
    condition     = databricks_job.this.name == var.job_name
    error_message = "Job name did not match expected name"
  }
}
```

```
# Filename: notebook.tftest.hcl

mock_provider "databricks" {}

run "notebook_mock_path_test" {
  assert {
    condition     = databricks_notebook.this.path == "${data.databricks_current_user.me.home}/${var.notebook_subdirectory}/${var.notebook_filename}"
    error_message = "Notebook path did not match expected path"
  }
}
```
