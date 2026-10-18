---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_function_serving/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve feature tables - Requirements

[← overview](<_index.md>) · [Create a `FeatureSpec` →](<02_Create_a_FeatureSpec.md>) · section 1/8 of [Serve feature tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Serve feature tables from Unity Catalog for real-time access using Feature Serving endpoints backed by a FeatureSpec, for models and applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Databricks Runtime 14.2 ML or above.
- To use the Python API, Feature Serving requires `databricks-feature-engineering` version 0.1.2 or above, which is built into Databricks Runtime 14.2 ML. For earlier Databricks Runtime ML versions, manually install the required version using `%pip install databricks-feature-engineering>=0.1.2`. If you are using a Databricks notebook, you must then restart the Python kernel by running this command in a new cell: `dbutils.library.restartPython()`.
- To use the Databricks SDK, Feature Serving requires `databricks-sdk` version 0.18.0 or above. To manually install the required version, use `%pip install databricks-sdk>=0.18.0`. If you are using a Databricks notebook, you must then restart the Python kernel by running this command in a new cell: `dbutils.library.restartPython()`.

Databricks Feature Serving provides a UI and several programmatic options for creating, updating, querying, and deleting endpoints. This article includes instructions for each of the following options:

- Databricks UI
- REST API
- Python API
- Databricks SDK

To use the REST API or MLflow Deployments SDK, you must have a Databricks API token.

Important

As a security best practice for production scenarios, Databricks recommends that you use [machine-to-machine OAuth tokens](<../../23_Developers/oauth_m2m/_index.md>) for authentication during production.

For testing and development, Databricks recommends using a personal access token belonging to [service principals](<../../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../../25_Administration/manage_service_principals/_index.md>).

## Authentication for Feature Serving

For information about authentication, see [Authorize access to Azure Databricks resources](<../../23_Developers/auth.md>).
