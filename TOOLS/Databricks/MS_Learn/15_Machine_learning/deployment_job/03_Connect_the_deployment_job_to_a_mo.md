---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/deployment_job/03_Connect_the_deployment_job_to_a_mo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/deployment-job"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow 3 deployment jobs - Connect the deployment job to a model

[← Create a deployment job](<02_Create_a_deployment_job.md>) · [Trigger the deployment job →](<04_Trigger_the_deployment_job.md>) · section 3/6 of [MLflow 3 deployment jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - This article describes deployment jobs in MLflow.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/deployment-job](https://learn.microsoft.com/en-us/azure/databricks/mlflow/deployment-job); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After creating the Unity Catalog model and deployment job, you need to connect the job to the model as a deployment job. You can use the UI or do it programmatically in the deployment notebook.

After a deployment job has been connected to a model, it is linked on the model page.

![Connected deployment job.](<../../_media/connected_deployment_job_2e56a5_149918.png>)

### Connect the deployment job to a model using the UI

On the model's page, in the **Overview** tab, under **Deployment job**, click **Connect deployment job**.

![Click Connect deployment job on the model page.](<../../_media/model_connect_job_9dcc8a_42d2d6.png>)

Select your deployment job from the dropdown list. You can also use the search bar to search for jobs by their name or ID. Click **Save changes**.

![Select the deployment job to connect.](<../../_media/select_deployment_job_f2d3a8_96bca2.png>)

### Connect the deployment job to a model using the MLflow Client

The main way to connect the deployment job programmatically is using the MLflow client. You can do this either when you create a registered model by calling `client.create_registered_model(model_name, deployment_job_id=<your-created-job-id>)`, or when you update a registered model by calling `client.update_registered_model(model_name, deployment_job_id=<your-created-job-id>)`.

The main way to disconnect the deployment job programatically is also using the MLflow client. You can do this by specifying an empty string `""` and calling update with it (for example, `client.update_registered_model(model_name, deployment_job_id="")`).

Use code similar to the following in your [deployment notebook](#deployment-job-notebook):

```python
import mlflow
from mlflow.tracking.client import MlflowClient

client = MlflowClient(registry_uri="databricks-uc")
# model_name specifies the location of a model in Unity Catalog
# model_name should be in the format <catalog>.<schema>.<model>
try:
  if client.get_registered_model(model_name):
    client.update_registered_model(model_name, deployment_job_id=created_job.job_id)
except mlflow.exceptions.RestException:
  client.create_registered_model(model_name, deployment_job_id=created_job.job_id)
```

### Required permissions

The following permissions are required to connect and trigger deployment jobs:

- MANAGE or OWNER on the model to connect the deployment job
- The model owner will need to have CAN MANAGE RUN or higher permissions on the deployment job to connect it.
  - **NOTE**: This deployment job field can also be updated on the model by someone with MANAGE or higher permissions. In this case, both the updater **and** the model owner will need to have CAN MANAGE RUN or higher permissions on the deployment job to connect it.
