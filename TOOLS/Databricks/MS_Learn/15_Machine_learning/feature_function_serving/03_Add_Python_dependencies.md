---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_function_serving/03_Add_Python_dependencies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve feature tables - Add Python dependencies

[← Create a `FeatureSpec`](<02_Create_a_FeatureSpec.md>) · [Create an endpoint →](<04_Create_an_endpoint.md>) · section 3/8 of [Serve feature tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Serve feature tables from Unity Catalog for real-time access using Feature Serving endpoints backed by a FeatureSpec, for models and applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If a user-defined function (UDF) imports Python packages, declare them when you create the `FeatureSpec`. The `extra_pip_requirements` parameter requires `databricks-feature-engineering` version 0.17.0 or above. Feature Serving installs the MLflow and `databricks-feature-lookup` packages automatically.

For example, if a UDF in your feature spec imports NumPy, add the requirement to the spec:

```python
fe.create_feature_spec(
    name="main.default.customer_features_with_dependencies",
    features=features,
    extra_pip_requirements=["numpy==1.26.4"],
)
```

Use `main.default.customer_features_with_dependencies` as the spec name when you [create the endpoint](#create-an-endpoint).

Each entry in `extra_pip_requirements` must be a PyPI requirement string, such as `numpy==1.26.4`, or a path to a `.whl` file in a Unity Catalog volume. For example, use `/Volumes/main/libraries/wheels/custom_features-1.0.0-py3-none-any.whl` for a wheel you have uploaded. The endpoint creator must have `READ VOLUME` on the volume and `USE CATALOG` and `USE SCHEMA` on its parent catalog and schema.

For packages from a private repository, configure the [workspace default package repository](<../../25_Administration/default_package_repositories.md>). Do not put pip command options, such as `--index-url`, in `extra_pip_requirements`.

Dependencies in a Unity Catalog UDF's `ENVIRONMENT` clause apply to offline SQL execution. Feature Serving does not copy them automatically. Declare every package needed by the UDFs, including UDFs in upstream features, in the feature spec's requirements.

If endpoint deployment fails, inspect the build logs for package installation errors, version conflicts, or wheel access failures. See [Monitor model quality and endpoint health](<../monitor_diagnose_endpoints.md>).

For an example with `CustomUDF` and `FeatureViewSource`, see [Serve CustomUDF features and their dependencies](<../serve_declarative_features/_index.md>). For model serving dependencies, see [Custom UDF dependencies](<../train_with_declarative_features/05_Custom_UDF_dependencies.md#custom-udf-dependencies>).
