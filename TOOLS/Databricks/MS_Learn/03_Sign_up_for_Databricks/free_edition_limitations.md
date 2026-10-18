---
id: "TOOLS/Databricks/MS_Learn/03_Sign_up_for_Databricks/free_edition_limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/03_Sign_up_for_Databricks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/free-edition-limitations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Free Edition limitations

**Learn page** · `get-started` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/getting-started/free-edition-limitations)

<!-- explainer:start -->
> **From Microsoft Learn** - Databricks Free Edition is serverless-only with per-account quotas on compute, jobs, pipelines, model serving, Lakebase projects, and apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/free-edition-limitations](https://learn.microsoft.com/en-us/azure/databricks/getting-started/free-edition-limitations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Databricks Free Edition is a no-cost offering and does not include guaranteed reliability, support, or service-level agreements. Free Edition accounts include many of the latest Databricks releases, but some features may be limited or unavailable. If you would like access to the full Databricks platform, you must create a new Databricks account by starting a [free trial](<free_trial.md>).

Databricks Free Edition is available at no cost to all qualified users. To keep it accessible to all, each account is subject to the Databricks fair usage policy.

If you exceed your quota, your workspace's compute resources will be shut down and unavailable for the rest of the day (and in extreme cases, the rest of the month). While your compute will be unavailable, your data and settings will not be deleted. You’ll be able to resume your work when the limit resets.

## Compute limitations

Free Edition users only have access to [serverless compute resources](<../18_Compute/serverless.md>). Custom compute configurations are not supported. Additionally, outbound internet access is restricted to a limited set of trusted domains.

| Resource | Limits |
| --- | --- |
| [Serverless compute for notebooks](<../18_Compute/notebooks.md>) | Limited compute size and usage. |
| [SQL warehouses](<../18_Compute/sql_warehouse.md>) | One SQL warehouse, limited to a `2X-Small` cluster size. |
| [Jobs](<../07_Data_Engineering/jobs.md>) | Max of 5 concurrent job tasks per account. |
| [Lakeflow pipelines](<../07_Data_Engineering/configure_pipeline/_index.md>) | One active pipeline per pipeline type. |
| [Model serving endpoints](<../15_Machine_learning/model_serving/_index.md>) | - Limits on the number of active endpoints - No GPU serving endpoints - No [provisioned throughput](<../12_Unity_Gateway/deploy_prov_throughput_foundation_model_apis.md>) - No custom models on GPU or batch inference - Certain models not available |
| [AI Search endpoints](<../13_Develop_agents/ai_search/_index.md>) | One AI Search endpoint, limited to one search unit. Additionally, Direct Vector Access in AI Search is not supported. |
| [Apps](<../19_Apps/databricks_apps.md>) | Up to 3 Databricks Apps per account. Apps run for up to 24 hours after being started, updated, or redeployed. After that, the app is automatically stopped to help manage resource usage. You can restart the app at any time. |
| [Lakebase](<../08_Lakebase_Postgres/projects.md>) | One Lakebase project per account, with scale-to-zero compute. |

For a full list of serverless compute limitations, see [Serverless compute limitations](<../18_Compute/limitations/_index.md>).

## Unsupported features

The following features are not supported in Databricks Free Edition:

- R and Scala
- Custom workspace storage locations
- Online tables
- Clean rooms
- All legacy Databricks features
- [Knowledge Assistant](<../13_Develop_agents/knowledge_assistant/_index.md>)

## Administrative limitations

Free Edition accounts are meant for non-commercial use. Because of this, they have the following enterprise admin-related limits:

- One workspace and one metastore per account.
- No access to the account console or account-level APIs.
- No compliance enforcement, security customization, or private networking configurations.
- Authentication is limited to email OTP, Sign in with Google, and Sign in with Microsoft. No SSO or SCIM support.

## Additional limitations

- Databricks may delete Free Edition accounts that are inactive for a prolonged period.
- Free Edition accounts are not covered by the Databricks support policy or Service Level Agreement (SLA).
- Free Edition accounts may not be used for commercial purposes.
- Free Edition accounts cannot become Databricks Marketplace providers.
