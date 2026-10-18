---
id: "TOOLS/Databricks/MS_Learn/23_Developers/templates/08_Custom_bundle_templates_Test_the_b"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles project templates - Custom bundle templates - Test the bundle template

[← Custom bundle templates - Template helpers and variables](<07_Custom_bundle_templates_Template_h.md>) · [Custom bundle templates - Share a custom template →](<09_Custom_bundle_templates_Share_a_cu.md>) · section 8/10 of [Declarative Automation Bundles project templates](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - Learn about the syntax and commands for creating and using bundle templates. Bundles enable programmatic management of Databricks workflows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Finally, make sure to test your template. For example, use the Databricks CLI to initialize a new bundle using the template defined in the previous sections:

```sh
databricks bundle init basic-bundle-template
```

For the prompt, `What is your bundle project name?`, type `my_test_bundle`.

Once the test bundle is created, the success message from the schema file is output. If you examine the contents of the `my_test_bundle` folder, you should see the following:

```
my_test_bundle
   ├── databricks.yml
   ├── resources
   │  └── my_test_bundle_job.yml
   └── src
      └── simple_notebook.ipynb
```

And the `databricks.yml` file and job is now customized:

```yaml
# databricks.yml
# This is the configuration for the bundle my-test-bundle.

bundle:
  name: my_test_bundle

include:
  - resources/*.yml

targets:
  # The 'dev' target, used for development purposes. See [_](https://docs.databricks.com/en/dev-tools/bundles/deployment-modes.html#development-mode)
  dev:
    mode: development
    default: true
    workspace:
      host: https://my-host.cloud.databricks.com

  # The 'prod' target, used for production deployment. See [_](https://docs.databricks.com/en/dev-tools/bundles/deployment-modes.html#production-mode)
  prod:
    mode: production
    workspace:
      host: https://my-host.cloud.databricks.com
      # Deploy to a folder whose write access is restricted to the deploying
      # identity. Avoid /Shared, which is writable by all workspace users.
      root_path: /Workspace/Production/.bundle/${bundle.name}
    run_as:
      # This runs as someone@example.com in production. Alternatively,
      # a service principal could be used here using service_principal_name
      user_name: someone@example.com
```

```yaml
# my_test_bundle_job.yml
# The main job for my_test_bundle

resources:
    jobs:
        my_test_bundle_job:
        name: my_test_bundle_job
        tasks:
            - task_key: notebook_task
                job_cluster_key: job_cluster
                notebook_task:
                    notebook_path: ../src/simple_notebook.ipynb
        job_clusters:
            - job_cluster_key: job_cluster
                new_cluster:
                    node_type_id: i3.xlarge
                    spark_version: 13.3.x-scala2.12
```
