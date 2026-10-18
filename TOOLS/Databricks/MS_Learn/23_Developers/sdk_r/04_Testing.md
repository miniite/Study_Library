---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sdk_r/04_Testing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-r"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SDK for R - Testing

[← Logging](<03_Logging.md>) · [overview ↑](<_index.md>) · section 4/4 of [Databricks SDK for R](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to use the Databricks SDK for R to automate Databricks operations using R.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-r](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-r); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To test your code, you can use R test frameworks such as [testthat](https://testthat.r-lib.org/). To test your code under simulated conditions without calling Azure Databricks REST API endpoints or changing the state of your Azure Databricks accounts or workspaces, you can use R mocking libraries such as [mockery](https://CRAN.R-project.org/package=mockery).

For example, given the following file named `helpers.r` containing a `createCluster` function that returns information about the new cluster:

```r
library(databricks)

createCluster <- function(
  databricks_client,
  cluster_name,
  spark_version,
  node_type_id,
  autotermination_minutes,
  num_workers
) {
  response <- create_cluster(
    client = databricks_client,
    cluster_name = cluster_name,
    spark_version = spark_version,
    node_type_id = node_type_id,
    autotermination_minutes = autotermination_minutes,
    num_workers = num_workers
  )
  return(response)
}
```

And given the following file named `main.R` that calls the `createCluster` function:

```r
library(databricks)
source("helpers.R")

client <- DatabricksClient()

# Replace <spark-version> with the target Spark version string.
# Replace <node-type-id> with the target node type string.
response = createCluster(
  databricks_client = client,
  cluster_name = "my-cluster",
  spark_version = "<spark-version>",
  node_type_id = "<node-type-id>",
  autotermination_minutes = 15,
  num_workers = 1
)

print(response$cluster_id)
```

The following file named `test-helpers.py` tests whether the `createCluster` function returns the expected response. Rather than creating a cluster in the target workspace, this test mocks a `DatabricksClient` object, defines the mocked object's settings, and then passes the mocked object to the `createCluster` function. The test then checks whether the function returns the new mocked cluster's expected ID.

```r
# install.packages("testthat")
# install.pacakges("mockery")
# testthat::test_file("test-helpers.R")
lapply(c("databricks", "testthat", "mockery"), library, character.only = TRUE)
source("helpers.R")

test_that("createCluster mock returns expected results", {
  # Create a mock response.
  mock_response <- list(cluster_id = "abc123")

  # Create a mock function for create_cluster().
  mock_create_cluster <- mock(return_value = mock_response)

  # Run the test with the mock function.
  with_mock(
    create_cluster = mock_create_cluster,
    {
      # Create a mock Databricks client.
      mock_client <- mock()

      # Call the function with the mock client.
      # Replace <spark-version> with the target Spark version string.
      # Replace <node-type-id> with the target node type string.
      response <- createCluster(
        databricks_client = mock_client,
        cluster_name = "my-cluster",
        spark_version = "<spark-version>",
        node_type_id = "<node-type-id>",
        autotermination_minutes = 15,
        num_workers = 1
      )

      # Check that the function returned the correct mock response.
      expect_equal(response$cluster_id, "abc123")
    }
  )
})
```

## Additional resources

For more information, see:

- [Databricks SDK for R documentation](https://databrickslabs.github.io/databricks-sdk-r/)
- [Long-running operations](https://github.com/databrickslabs/databricks-sdk-r#long-running-operations)
- [Paginated responses](https://github.com/databrickslabs/databricks-sdk-r#pagination)
