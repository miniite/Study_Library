---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_registry_webhooks/05_Examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-webhooks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workspace Model Registry webhooks - Examples

[← Security](<04_Security.md>) · [overview ↑](<_index.md>) · section 5/5 of [Workspace Model Registry webhooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn about Workspace Model Registry webhooks in Azure Databricks. Listen for Model Registry events so your integrations can automatically trigger actions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-webhooks](https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-webhooks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section includes:

- [HTTP registry webhook workflow example](#http-registry-webhook-example-workflow).
- [job registry webhook workflow example](#job-registry-webhook-example-workflow).
- [list webhooks example](#list-registry-webhooks-example).
- two [example notebooks](#notebooks): one illustrating the REST API, and one illustrating the Python client.

### HTTP registry webhook example workflow

#### 1. Create a webhook

When an HTTPS endpoint is ready to receive the webhook event request, you can create a webhook using the webhooks Databricks REST API. For example, the webhook's URL can point to Slack to post messages to a channel.

```bash
$ curl -X POST -H "Authorization: Bearer <access-token>" -d \
'{"model_name": "<model-name>",
  "events": ["MODEL_VERSION_CREATED"],
  "description": "Slack notifications",
  "status": "TEST_MODE",
  "http_url_spec": {
    "url": "https://hooks.slack.com/services/...",
    "secret": "anyRandomString",
    "authorization": "Bearer AbcdEfg1294"}}' https://<databricks-instance>/api/2.0/mlflow/registry-webhooks/create
```

```python
from databricks_registry_webhooks import RegistryWebhooksClient, HttpUrlSpec

http_url_spec = HttpUrlSpec(
  url="https://hooks.slack.com/services/...",
  secret="secret_string",
  authorization="Bearer AbcdEfg1294"
)
http_webhook = RegistryWebhooksClient().create_webhook(
  model_name="<model-name>",
  events=["MODEL_VERSION_CREATED"],
  http_url_spec=http_url_spec,
  description="Slack notifications",
  status="TEST_MODE"
)
```

**Response**

```
{"webhook": {
   "id":"1234567890",
   "creation_timestamp":1571440826026,
   "last_updated_timestamp":1582768296651,
   "status":"TEST_MODE",
   "events":["MODEL_VERSION_CREATED"],
   "http_url_spec": {
     "url": "https://hooks.slack.com/services/...",
     "enable_ssl_verification": True
}}}
```

You can also create an HTTP registry webhook with the [Databricks Terraform provider](<../../23_Developers/terraform/_index.md>) and [databricks\_mlflow\_webhook](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/mlflow_webhook).

#### 2. Test the webhook

The previous webhook was created in `TEST_MODE`, so a mock event can be triggered to send a request to the specified URL. However, the webhook does not trigger on a real event. The test endpoint returns the received status code and body from the specified URL.

```bash
$ curl -X POST -H "Authorization: Bearer <access-token>" -d \
'{"id": "1234567890"}' \
https://<databricks-instance>/api/2.0/mlflow/registry-webhooks/test
```

```python
from databricks_registry_webhooks import RegistryWebhooksClient

http_webhook = RegistryWebhooksClient().test_webhook(
  id="1234567890"
)
```

**Response**

```
{
 "status":200,
 "body":"OK"
}
```

#### 3. Update the webhook to active status

To enable the webhook for real events, set its status to `ACTIVE` through an update call, which can also be used to change any of its other properties.

```bash
$ curl -X PATCH -H "Authorization: Bearer <access-token>" -d \
'{"id": "1234567890", "status": "ACTIVE"}' \
https://<databricks-instance>/api/2.0/mlflow/registry-webhooks/update
```

```python
from databricks_registry_webhooks import RegistryWebhooksClient

http_webhook = RegistryWebhooksClient().update_webhook(
  id="1234567890",
  status="ACTIVE"
)
```

**Response**

```
{"webhook": {
   "id":"1234567890",
   "creation_timestamp":1571440826026,
   "last_updated_timestamp":1582768296651,
   "status": "ACTIVE",
   "events":["MODEL_VERSION_CREATED"],
   "http_url_spec": {
     "url": "https://hooks.slack.com/services/...",
     "enable_ssl_verification": True
}}}
```

#### 4. Delete the webhook

To disable the webhook, set its status to `DISABLED` (using a similar update command as above), or delete it.

```bash
$ curl -X DELETE -H "Authorization: Bearer <access-token>" -d \
'{"id": "1234567890"}' \
https://<databricks-instance>/api/2.0/mlflow/registry-webhooks/delete
```

```python
from databricks_registry_webhooks import RegistryWebhooksClient

http_webhook = RegistryWebhooksClient().delete_webhook(
  id="1234567890"
)
```

**Response**

```
{}
```

### Job registry webhook example workflow

The workflow for managing job registry webhooks is similar to HTTP registry webhooks, with the only difference being the `job_spec` field that replaces the `http_url_spec` field.

With webhooks, you can trigger jobs in the same workspace or in a different workspace. The workspace is specified using the optional parameter `workspace_url`. If no `workspace_url` is present, the default behavior is to trigger a job in the same workspace as the webhook.

#### Requirements

- An existing [job](<../../07_Data_Engineering/jobs.md>).
- A [personal access token](https://docs.databricks.com/api/workspace/tokenmanagement). Note that access tokens can only be read by the MLflow service and cannot be returned by Azure Databricks users in the Model Registry API.

Note

As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../../25_Administration/manage_service_principals/_index.md>).

#### Create a job registry webhook

```bash
$ curl -X POST -H "Authorization: Bearer <access-token>" -d \ '{"model_name": "<model-name>",
  "events": ["TRANSITION_REQUEST_CREATED"],
  "description": "Job webhook trigger",
  "status": "TEST_MODE",
  "job_spec": {
    "job_id": "1",
    "workspace_url": "https://my-databricks-workspace.com",
    "access_token": "dapi12345..."}}'
https://<databricks-instance>/api/2.0/mlflow/registry-webhooks/create
```

```python
from databricks_registry_webhooks import RegistryWebhooksClient, JobSpec

job_spec = JobSpec(
  job_id="1",
  workspace_url="https://my-databricks-workspace.com",
  access_token="dapi12345..."
)
job_webhook = RegistryWebhooksClient().create_webhook(
  model_name="<model-name>",
  events=["TRANSITION_REQUEST_CREATED"],
  job_spec=job_spec,
  description="Job webhook trigger",
  status="TEST_MODE"
)
```

**Response**

```
{"webhook": {
   "id":"1234567891",
   "creation_timestamp":1591440826026,
   "last_updated_timestamp":1591440826026,
   "status":"TEST_MODE",
   "events":["TRANSITION_REQUEST_CREATED"],
   "job_spec": {
     "job_id": "1",
     "workspace_url": "https://my-databricks-workspace.com"
}}}
```

You can also create a job registry webhook with the [Databricks Terraform provider](<../../23_Developers/terraform/_index.md>) and [databricks\_mlflow\_webhook](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/mlflow_webhook).

### List registry webhooks example

```bash
$ curl -X GET -H "Authorization: Bearer <access-token>" -d \ '{"model_name": "<model-name>"}'
https://<databricks-instance>/api/2.0/mlflow/registry-webhooks/list
```

```python
from databricks_registry_webhooks import RegistryWebhooksClient

webhooks_list = RegistryWebhooksClient().list_webhooks(model_name="<model-name>")
```

**Response**

```
{"webhooks": [{
   "id":"1234567890",
   "creation_timestamp":1571440826026,
   "last_updated_timestamp":1582768296651,
   "status": "ACTIVE",
   "events":["MODEL_VERSION_CREATED"],
   "http_url_spec": {
     "url": "https://hooks.slack.com/services/...",
     "enable_ssl_verification": True
}},
{
   "id":"1234567891",
   "creation_timestamp":1591440826026,
   "last_updated_timestamp":1591440826026,
   "status":"TEST_MODE",
   "events":["TRANSITION_REQUEST_CREATED"],
   "job_spec": {
     "job_id": "1",
     "workspace_url": "https://my-databricks-workspace.com"
}}]}
```

### Notebooks

#### MLflow Model Registry webhooks REST API example notebook

[Get notebook](https://docs.databricks.com/notebooks/source/mlflow/mlflow-model-registry-webhooks-rest-api-example.html)

#### MLflow Model Registry webhooks Python client example notebook

[Get notebook](https://docs.databricks.com/notebooks/source/mlflow/mlflow-model-registry-webhooks-python-client-example.html)
