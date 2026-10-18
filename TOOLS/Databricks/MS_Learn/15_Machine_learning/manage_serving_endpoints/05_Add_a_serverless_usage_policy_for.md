---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/manage_serving_endpoints/05_Add_a_serverless_usage_policy_for"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/manage-serving-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model serving endpoints - Add a serverless usage policy for a model serving endpoint

[← Manage permissions on a model serving endpoint](<04_Manage_permissions_on_a_model_serv.md>) · [Get a model serving endpoint schema →](<06_Get_a_model_serving_endpoint_schem.md>) · section 5/6 of [Manage model serving endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to manage model serving endpoints with Model Serving for model deployment and model inference.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/manage-serving-endpoints](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/manage-serving-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) and is not available for serving endpoints that serve [External models](<../../12_Unity_Gateway/external_models/_index.md>).

Serverless usage policies allow your organization to apply custom tags on serverless usage for granular billing attribution. If your workspace uses serverless usage policies to attribute serverless usage, you can add a serverless usage policy to your model serving endpoints. See [Attribute usage with serverless usage policies](<../../25_Administration/budget_policies.md>).

During model serving endpoint creation, you can select your endpoint's serverless usage policy from the **Usage policy** menu in the Serving UI. If you have a serverless usage policy assigned to you, all endpoints that you create are assigned that serverless usage policy, even if you do not select a policy from the **Usage policy** menu.

![Add serverless usage policy during model serving endpoint creation using the Serving UI.](<../../_media/endpoint_budget_policy_d2feef_6963f0.png>)

If you have `MANAGE` permissions for an existing endpoint, you can edit and add a serverless usage policy to that endpoint from the **Endpoint details** page in the UI.

![Edit serverless usage policy on an existing model serving endpoint using the Serving UI.](<../../_media/edit_endpoint_budget_policy_f698d4_92ed13.png>)

Note

If you've been assigned a serverless usage policy, your existing endpoints are not automatically tagged with your policy. You must manually update existing endpoints if you want to attach a serverless usage policy to them.
