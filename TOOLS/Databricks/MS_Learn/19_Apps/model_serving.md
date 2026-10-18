---
id: "TOOLS/Databricks/MS_Learn/19_Apps/model_serving"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/model-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Add a model serving endpoint resource to a Databricks app

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/model-serving)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to add model serving endpoints as Databricks Apps resources, including permission levels and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/model-serving](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/model-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Add [model serving endpoints](<../15_Machine_learning/manage_serving_endpoints/_index.md>) as Databricks Apps resources so your app can query machine learning models for inference. Model serving endpoints handle model predictions and provide a consistent interface to access deployed models.

## Add a model serving endpoint resource

Before you add a model serving endpoint as a resource, review the [app resource prerequisites](<resources.md#resources-prereqs>).

1. In the **App resources** section when you create or edit an app, click **+ Add resource** > **Model**.
2. In the resource picker, select a model serving endpoint from the **Serving Endpoints** section. The picker also lists [Unity Gateway model services](<unity_gateway.md>) under a **Unity Gateway** section.
3. Select the appropriate permission level for your app:
   - **Can view:** View endpoint metadata, including model names, versions, and workload configuration. Cannot send inference requests.
   - **Can query:** Send inference requests and view metadata. Use this for most apps that need model predictions.
   - **Can manage:** Full administrative control including view, edit, query, delete, and manage permissions.
4. (Optional) Specify a custom resource key, which is how you reference the model serving endpoint in your app configuration. The default key is `model`.

Note

The model serving endpoint must be in a `READY` state to process inference requests from your app.

Note

Azure Databricks-managed foundation model serving endpoints (names that begin with `databricks-`) are marked **Legacy** in the picker. To serve a foundation model, connect a [Unity Gateway model service](<unity_gateway.md>) instead.

## Environment variables

When you deploy an app with a model serving endpoint resource, Azure Databricks exposes the serving endpoint name through environment variables that you can reference using the `valueFrom` field.

For example:

```
SERVING_ENDPOINT=<your-serving-endpoint-name>
```

For more information, see [Use environment variables to access resources](<environment_variables.md#access-resources>).

## Remove a model serving endpoint resource

When you remove a model serving endpoint resource from an app, the app's service principal loses access to the endpoint. The model serving endpoint itself remains unchanged and continues to be available for other users and applications that have appropriate permissions.

## Best practices

Consider the following when you work with model serving endpoint resources:

- Grant minimal permissions. Use `Can view` for the least access or `Can query` for most apps that need to send inference requests, unless your app specifically needs to perform administrative tasks on the endpoint.
- Avoid long-running queries when possible, as inference requests can time out.
- Check the endpoint status before sending requests. Endpoints must be in `READY` state to process queries.
- Consider rate limiting your inference requests to avoid overwhelming the endpoint, especially during high-traffic periods.
