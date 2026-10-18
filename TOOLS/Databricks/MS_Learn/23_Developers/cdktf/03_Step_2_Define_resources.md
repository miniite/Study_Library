---
id: "TOOLS/Databricks/MS_Learn/23_Developers/cdktf/03_Step_2_Define_resources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cdktf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Terraform CDK Databricks Provider - Step 2: Define resources

[← Step 1: Create a CDKTF project](<02_Step_1_Create_a_CDKTF_project.md>) · [(Optional) Step 5: Make changes to a resource →](<04_Optional_Step_5_Make_changes_to_a.md>) · section 3/5 of [Terraform CDK Databricks Provider](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to use the Cloud Development Kit for Terraform (CDKTF) to build, deploy, and manage Databricks resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cdktf](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cdktf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you use the Terraform CDK Databricks provider to define a notebook and a job to run that notebook.

1. Install the project dependencies: using `pipenv`, install into your CDKTF project the [Terraform CDK Databricks Provider](https://www.npmjs.com/package/@cdktf/provider-databricks) to generate Azure Databricks resources. To do this, run the following:

   ```bash
   pipenv install cdktf-cdktf-provider-databricks
   ```
2. Replace the contents of the `main.py` file with the following code. This code authenticates the CDKTF with your Azure Databricks workspace, then generates a notebook along with a job to run the notebook. To view syntax documentation for this code, see the [Terraform CDK Databricks provider construct reference](https://constructs.dev/packages/@cdktf/provider-databricks) for [Python](https://constructs.dev/packages/@cdktf/provider-databricks?lang=python).

   ```python
   #!/usr/bin/env python
   from constructs import Construct
   from cdktf import (
     App, TerraformStack, TerraformOutput
   )
   from cdktf_cdktf_provider_databricks import (
     data_databricks_current_user,
     job, notebook, provider
   )
   import vars
   from base64 import b64encode

   class MyStack(TerraformStack):
     def __init__(self, scope: Construct, ns: str):
       super().__init__(scope, ns)

       provider.DatabricksProvider(
         scope = self,
         id    = "databricksAuth"
       )

       current_user = data_databricks_current_user.DataDatabricksCurrentUser(
         scope     = self,
         id_       = "currentUser"
       )

       # Define the notebook.
       my_notebook = notebook.Notebook(
         scope          = self,
         id_            = "notebook",
         path           = f"{current_user.home}/CDKTF/{vars.resource_prefix}-notebook.py",
         language       = "PYTHON",
         content_base64 = b64encode(b"display(spark.range(10))").decode("UTF-8")
       )

       # Define the job to run the notebook.
       my_job = job.Job(
         scope = self,
         id_ = "job",
         name = f"{vars.resource_prefix}-job",
         task = [ 
           job.JobTask(
             task_key = f"{vars.resource_prefix}-task",
             new_cluster = job.JobTaskNewCluster(
               num_workers   = vars.num_workers,
               spark_version = vars.spark_version,
               node_type_id  = vars.node_type_id
             ),
             notebook_task = job.JobTaskNotebookTask(
               notebook_path = f"{current_user.home}/CDKTF/{vars.resource_prefix}-notebook.py"
             ),
             email_notifications = job.JobTaskEmailNotifications(
               on_success = [ current_user.user_name ],
               on_failure = [ current_user.user_name ]
             )
           )
         ]
       )

       # Output the notebook and job URLs.
       TerraformOutput(
         scope = self,
         id    = "Notebook URL",
         value = my_notebook.url
       )

       TerraformOutput(
         scope = self,
         id    = "Job URL",
         value = my_job.url
       )

   app = App()
   MyStack(app, "cdktf-demo")
   app.synth()
   ```
3. Create a file named `vars.py` in the same directory as `main.py`. Replace the following values with your own values to specify a resource prefix and cluster settings such as the [number of workers](<../../18_Compute/configure/_index.md>), [Spark runtime version string](https://docs.databricks.com/api/workspace/introduction), and [node type](<../../18_Compute/configure/_index.md>).

   ```python
   #!/usr/bin/env python
   resource_prefix = "cdktf-demo"
   num_workers     = 1
   spark_version   = "14.3.x-scala2.12"
   node_type_id    = "Standard_D3_v2"
   ```

## Step 3: Deploy the resources

In this step, you use the CDKTF CLI to deploy, into your existing Azure Databricks workspace, the defined notebook and the job to run that notebook.

1. Generate the Terraform code equivalent for your CDKTF project. To do this, run the `cdktf synth` command.

   ```bash
   cdktf synth
   ```
2. Before making changes, you can review the pending resource changes. Run the following:

   ```bash
   cdktf diff
   ```
3. Deploy the notebook and job by running the `cdktf deploy` command.

   ```bash
   cdktf deploy
   ```
4. When prompted to **Approve**, press **Enter**. Terraform creates and deploys the notebook and job into your workspace.

## Step 4: Interact with the resources

In this step, you run the job in your Azure Databricks workspace, which runs the specified notebook.

1. To view the notebook that the job will run in your workspace, copy the **Notebook URL** link that appears in the output of the `cdk deploy` command and paste it into your web browser's address bar.
2. To view the job that runs the notebook in your workspace, copy the **Job URL** link that appears in the output of the `cdk deploy` command and paste it into your web browser's address bar.
3. To run the job, click the **Run now** button on the job page.
