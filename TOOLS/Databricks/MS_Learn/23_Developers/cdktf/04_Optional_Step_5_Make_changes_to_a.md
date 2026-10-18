---
id: "TOOLS/Databricks/MS_Learn/23_Developers/cdktf/04_Optional_Step_5_Make_changes_to_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cdktf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Terraform CDK Databricks Provider - (Optional) Step 5: Make changes to a resource

[← Step 2: Define resources](<03_Step_2_Define_resources.md>) · [Testing →](<05_Testing.md>) · section 4/5 of [Terraform CDK Databricks Provider](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to use the Cloud Development Kit for Terraform (CDKTF) to build, deploy, and manage Databricks resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cdktf](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cdktf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this optional step, you change the notebook's code, redeploy the changed notebook, and then use the job to rerun the changed notebook.

If you do not want to make any changes to the notebook, skip ahead to [Step 6: Clean up](#clean-up).

1. In the `main.py` file, change the `notebook` variable declaration from the following:

   ```python
   my_notebook = notebook.Notebook(
     scope          = self,
     id_            = "notebook",
     path           = f"{current_user.home}/CDKTF/{vars.resource_prefix}-notebook.py",
     language       = "PYTHON",
     content_base64 = b64encode(b"display(spark.range(10))").decode("UTF-8")
   )
   ```

   To the following:

   ```python
   my_notebook = notebook.Notebook(
     scope          = self,
     id_            = "notebook",
     path           = f"{current_user.home}/CDKTF/{vars.resource_prefix}-notebook.py",
     language       = "PYTHON",
     content_base64 = b64encode(b'''
   data = [
      { "Category": 'A', "ID": 1, "Value": 121.44 },
      { "Category": 'B', "ID": 2, "Value": 300.01 },
      { "Category": 'C', "ID": 3, "Value": 10.99 },
      { "Category": 'E', "ID": 4, "Value": 33.87}
   ]

   df = spark.createDataFrame(data)

   display(df)
   ''').decode("UTF-8")
   )
   ```

   Note

   Make sure that the lines of code between with triple quotes (`'''`) are aligned with the edge of your code editor, as shown. Otherwise, Terraform will insert additional whitespace into the notebook that may cause the new Python code to fail to run.
2. Regenerate the Terraform code equivalent for your CDKTF project. To do this, run the following:

   ```bash
   cdktf synth
   ```
3. Before making changes, you can review the pending resource changes. Run the following:

   ```bash
   cdktf diff
   ```
4. Deploy the notebook changes by running the `cdktf deploy` command.

   ```bash
   cdktf deploy
   ```
5. When prompted to **Approve**, press **Enter**. Terraform changes the notebook's contents.
6. To view the changed notebook that the job will run in your workspace, refresh the notebook that you opened earlier, or copy the **Notebook URL** link that appears in the output of the `cdk deploy` command and paste it into your web browser's address bar.
7. To view the job that runs the changed notebook in your workspace, refresh the job that you opened earlier, or copy the **Job URL** link that appears in the output of the `cdk deploy` command and paste it into your web browser's address bar.
8. To run the job, click the **Run now** button on the job page.

## Step 6: Clean up

In this step, you use the CDKTF CLI to remove the notebook and job from your Azure Databricks workspace.

1. Remove the resources from your workspace by running the `cdktf destroy` command:

   ```bash
   cdktf destroy
   ```
2. When prompted to **Approve**, press **Enter**. Terraform removes the resources from your workspace.
