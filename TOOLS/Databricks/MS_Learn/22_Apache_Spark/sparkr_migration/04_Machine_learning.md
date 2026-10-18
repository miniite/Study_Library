---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/sparkr_migration/04_Machine_learning"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/sparkr-migration"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate from SparkR to sparklyr - Machine learning

[← User defined functions (UDFs)](<03_User_defined_functions_UDFs.md>) · [Performance and optimization →](<05_Performance_and_optimization.md>) · section 4/5 of [Migrate from SparkR to sparklyr](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Migrate from SparkR to sparklyr in Azure Databricks following SparkR deprecation in Spark 4.0, with function mappings and code examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/sparkr-migration](https://learn.microsoft.com/en-us/azure/databricks/sparkr/sparkr-migration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Full SparkR and sparklyr examples for machine learning are in the [Spark ML Guide](https://spark.apache.org/docs/latest/ml-guide.html) and [sparklyr reference](https://spark.posit.co/packages/sparklyr/latest/reference/#ml-algorithms).

Note

If you are not using Spark MLlib, Databricks recommends using UDFs to train with the library of your choice (for example `xgboost`).

### Linear regression

#### SparkR

```r
# Select features
training_df <- select(mtcars_df, "mpg", "hp", "wt")

# Fit the model using Generalized Linear Model (GLM)
linear_model <- spark.glm(training_df, mpg ~ hp + wt, family = "gaussian")

# View model summary
summary(linear_model)
```

#### sparklyr

```r
# Select features
training_tbl <- mtcars_tbl |>
  select(mpg, hp, wt)

# Fit the model using Generalized Linear Model (GLM)
linear_model <- training_tbl |>
  ml_linear_regression(response = "mpg", features = c("hp", "wt"))

# View model summary
summary(linear_model)
```

### K-means clustering

#### SparkR

```r
# Apply KMeans clustering with 3 clusters using mpg and hp as features
kmeans_model <- spark.kmeans(mtcars_df, mpg ~ hp, k = 3)

# Get cluster predictions
predict(kmeans_model, mtcars_df)
```

#### sparklyr

```r
# Use mpg and hp as features
features_tbl <- mtcars_tbl |>
  select(mpg, hp)

# Assemble features into a vector column
features_vector_tbl <- features_tbl |>
  ft_vector_assembler(
    input_cols = c("mpg", "hp"),
    output_col = "features"
  )

# Apply K-Means clustering
kmeans_model <- features_vector_tbl |>
  ml_kmeans(features_col = "features", k = 3)

# Get cluster predictions
ml_predict(kmeans_model, features_vector_tbl)
```
