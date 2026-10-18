---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_databricks/21_Use_shared_FeatureSpecs_and_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared using Databricks-to-Databricks OpenSharing (for recipients) - Use shared `FeatureSpecs` and models with automatic feature lookup

[← Read shared metric views](<20_Read_shared_metric_views.md>) · [Read shared notebooks →](<22_Read_shared_notebooks.md>) · section 21/22 of [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 21/22)** - Read tables, views, volumes, models, and notebooks shared with you over the Databricks-to-Databricks OpenSharing protocol, using Unity Catalog without a credential file.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you create a new catalog for the share or mount the share to an existing catalog, you can serve either of the following:

- Deploy a shared `FeatureSpec` to a Feature Serving endpoint. See [Serve feature tables](<../../15_Machine_learning/feature_function_serving/_index.md>).
- Deploy a shared model with automatic feature lookup to a Model Serving endpoint. See [Model Serving with automatic feature lookup](<../../15_Machine_learning/automatic_feature_lookup.md>).

For both serving scenarios, the recipient catalog can have a different name from the provider catalog. Azure Databricks automatically resolves shared feature dependencies through the recipient catalog.

For example, suppose a shared `FeatureSpec` or model with automatic feature lookup references the feature table `prod_features.customer_features.customer_profile`. If you name the recipient catalog `shared_features`, Azure Databricks resolves the dependency as `shared_features.customer_features.customer_profile`.

### Requirements and limitations for Feature and Model Serving

The following requirements and limitations apply to both a shared `FeatureSpec` and a shared model with automatic feature lookup:

- **A shared `FeatureSpec` or model and all of its dependencies must be in the same share.** If the dependencies change, the provider must add the complete updated dependency set to the existing share. If the provider uses a new share, it must include the `FeatureSpec` or model and all old and new dependencies.
- **A shared `FeatureSpec` or model can't use recipient-created dependencies.** This restriction applies to feature tables and Unity Catalog functions created by the recipient.
- **Create online stores and serving endpoints in each region.** Before you serve a shared `FeatureSpec` through Feature Serving or a shared model through Model Serving, create an online store and publish the dependent tables in your workspace. Create the corresponding serving endpoint in every region where you use the shared `FeatureSpec` or model. For information about how to create online stores and publish tables, see [Databricks Online Feature Stores](<../../15_Machine_learning/online_feature_store/_index.md>).
