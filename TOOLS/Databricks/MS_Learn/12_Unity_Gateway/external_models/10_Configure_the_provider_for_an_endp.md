---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/external_models/10_Configure_the_provider_for_an_endp"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# External models - Configure the provider for an endpoint - Google Cloud Vertex AI

[← Configure the provider for an endpoint - Azure OpenAI](<09_Configure_the_provider_for_an_endp.md>) · [Configure the provider for an endpoint - Amazon Bedrock →](<11_Configure_the_provider_for_an_endp.md>) · section 10/15 of [External models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/15)** - This article provides an overview of external models in Model Serving, its supported models and providers, and its limitations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Configuration Parameter | Description | Required | Default |
| --- | --- | --- | --- |
| `private_key` | The Azure Databricks secret key reference for the full service account key JSON file for the service account that has access to the Google Cloud Vertex AI Service. This is the entire contents of the JSON key file downloaded from Google Cloud, not just the `private_key` field. See [Best practices for managing service account keys](https://cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys). If you prefer to paste your key directly, see `private_key_plaintext`. | You must provide a key using one of the following fields: `private_key` or `private_key_plaintext`. |  |
| `private_key_plaintext` | The full service account key JSON for the service account that has access to the Google Cloud Vertex AI Service, provided as a plaintext secret. This is the entire contents of the JSON key file downloaded from Google Cloud, not just the `private_key` field. See [Best practices for managing service account keys](https://cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys). If you prefer to reference your key using Azure Databricks Secrets, see `private_key`. | You must provide a key using one of the following fields: `private_key` or `private_key_plaintext`. |  |
| `region` | This is the region for the Google Cloud Vertex AI Service. See [supported regions](https://cloud.google.com/vertex-ai/docs/general/locations) for more details. Some models are only available in specific regions. | Yes |  |
| `project_id` | This is the Google Cloud project id that the service account is associated with. | Yes |  |
