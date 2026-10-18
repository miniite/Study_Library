---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_registry_webhooks/03_Webhook_payload"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-webhooks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workspace Model Registry webhooks - Webhook payload

[← Types of webhooks](<02_Types_of_webhooks.md>) · [Security →](<04_Security.md>) · section 3/5 of [Workspace Model Registry webhooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about Workspace Model Registry webhooks in Azure Databricks. Listen for Model Registry events so your integrations can automatically trigger actions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-webhooks](https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-webhooks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each event trigger has minimal fields included in the payload for the outgoing request to the webhook endpoint.

- Sensitive information like artifact path location is excluded. Users and principals with appropriate ACLs can use client or REST APIs to query the Model Registry for this information.
- Payloads are not encrypted. See [Security](#security) for information on how to validate that Azure Databricks is the source of the webhook.
- The `text` field facilitates Slack integration. To send a Slack message, provide a Slack webhook endpoint as the webhook URL.

### Job registry webhook payload

The payload for a job registry webhook depends on the type of job and is sent to the `jobs/run-now` endpoint in the target workspace.

#### Single-task jobs

Single-task jobs have one of three payloads based on the task type.

##### Notebook and Python wheel jobs

Notebook and Python wheel jobs have a JSON payload with a parameter dictionary that contains a field `event_message`.

```json
{
  "job_id": 1234567890,
  "notebook_params": {
    "event_message": "<Webhook Payload>"
  }
}
```

##### Python, JAR, and Spark Submit jobs

Python, JAR, and Spark submit jobs have a JSON payload with a parameter list.

```json
{
  "job_id": 1234567890,
  "python_params": ["<Webhook Payload>"]
}
```

##### All other jobs

All other types of jobs have a JSON payload with no parameters.

```json
{
  "job_id": 1234567890
}
```

#### Multi-task jobs

Multi-task jobs have a JSON payload with all parameters populated to account for different task types.

```json
{
  "job_id": 1234567890,
  "notebook_params": {
    "event_message": "<Webhook Payload>"
  },
  "python_named_params": {
    "event_message": "<Webhook Payload>"
  },
  "jar_params": ["<Webhook Payload>"],
  "python_params": ["<Webhook Payload>"],
  "spark_submit_params": ["<Webhook Payload>"]
}
```

### Example payloads

#### event: `MODEL_VERSION_TRANSITIONED_STAGE`

**Response**

```
POST
/your/endpoint/for/event/model-versions/stage-transition
--data {
  "event": "MODEL_VERSION_TRANSITIONED_STAGE",
  "webhook_id": "c5596721253c4b429368cf6f4341b88a",
  "event_timestamp": 1589859029343,
  "model_name": "Airline_Delay_SparkML",
  "version": "8",
  "to_stage": "Production",
  "from_stage": "None",
  "text": "Registered model 'someModel' version 8 transitioned from None to Production."
}
```

#### event: `MODEL_VERSION_TAG_SET`

**Response**

```
POST
/your/endpoint/for/event/model-versions/tag-set
--data {
  "event": "MODEL_VERSION_TAG_SET",
  "webhook_id": "8d7fc634e624474f9bbfde960fdf354c",
  "event_timestamp": 1589859029343,
  "model_name": "Airline_Delay_SparkML",
  "version": "8",
  "tags": [{"key":"key1","value":"value1"},{"key":"key2","value":"value2"}],
  "text": "example@example.com set version tag(s) 'key1' => 'value1', 'key2' => 'value2' for registered model 'someModel' version 8."
}
```

#### event: `COMMENT_CREATED`

**Response**

```
POST
/your/endpoint/for/event/comments/create
--data {
  "event": "COMMENT_CREATED",
  "webhook_id": "8d7fc634e624474f9bbfde960fdf354c",
  "event_timestamp": 1589859029343,
  "model_name": "Airline_Delay_SparkML",
  "version": "8",
  "comment": "Raw text content of the comment",
  "text": "A user commented on registered model 'someModel' version 8."
}
```
