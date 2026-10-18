---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/manage_network_policies/04_Verify_network_policy_enforcement"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-network-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage network policies for serverless egress control - Verify network policy enforcement

[← Restart or redeploy serverless workloads](<03_Restart_or_redeploy_serverless_wor.md>) · [Check denial logs →](<05_Check_denial_logs.md>) · section 4/7 of [Manage network policies for serverless egress control](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Configure and manage network policies to control outbound network connections from serverless workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-network-policies](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-network-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can validate that your network policy is correctly enforced by attempting to access restricted resources from different serverless workloads. The validation process varies depending on the serverless product.

### Lakeflow pipelines

1. Create a Python notebook. You can use the example notebook provided in the [Lakeflow pipelines Wikipedia Python tutorial](https://learn.microsoft.com/en-us/azure/databricks/_extras/notebooks/source/dlt-wikipedia-python.html).
2. Create a pipeline:
   1. In your workspace, click ![Workflows icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs & Pipelines** in the sidebar.
   2. Click **Create**, then **ETL Pipeline**.
   3. Configure the pipeline with the following settings:
      - **Pipeline Mode**: Serverless
      - **Source Code**: Select the notebook you created.
      - **Storage Options**: Unity Catalog. Select your desired catalog and schema.
   4. Click **Create**.
3. Run the pipeline.
4. In the pipeline page, click **Start**.
5. Wait for the pipeline to complete.
6. Verify the results
   - **Trusted destination**: The pipeline runs successfully and writes data to the destination.
   - **Untrusted destination**: The pipeline fails with errors, indicating that network access is blocked.

### Databricks SQL

### Validate with Databricks SQL

1. Create a SQL warehouse.
2. Run a test query in the SQL editor that attempts to access a resource controlled by your network policy.
3. Verify the results:

   - **Trusted destination**: The query succeeds.
   - **Untrusted Destination**: The query fails with a network access error.
4. To connect to a network from a UDF using a standard Python library, run the following UDF definition:

   ```sql
   CREATE OR REPLACE TEMPORARY FUNCTION ping_google(value DOUBLE)
   RETURNS STRING
   LANGUAGE python
   AS $$
   import requests

   url = "https://www.google.com"
   response = requests.get(url, timeout=5)

   if response.status_code == 200:
      return "UDF has network!"
   else:
    return "UDF has no network!"
   $$;
   ```

### Model serving

### Validate with model serving

When a model serving endpoint is created, a container image is built to serve your model. Network policies are enforced during this build stage. When using model serving with network policies, consider the following:

- **Dependency access:** Any external build dependencies like Python packages from PyPI and conda-forge, base container images, or files from external URLs specified in your model's environment or Docker context required by your model's environment must be permitted by your network policy.
  - For example, if your model requires a specific version of scikit-learn that needs to be downloaded during the build, the network policy must allow access to the repository hosting the package.
- **Build failures:** If your network policy blocks access to necessary dependencies, the model serving container build fails. This prevents the serving endpoint from deploying successfully and potentially cause it to fail to store or function correctly. See [Check denial logs](#denial).
- **Troubleshooting denials:** Network access denials during the build phase are logged. These logs feature a `network_source_type` field with the value `ML Build`. This information is crucial for identifying the specific blocked resources that must be added to your network policy to allow the build to complete successfully.

#### Validate runtime network access

The following steps demonstrate how to validate network policy for a deployed model at runtime, specifically for attempts to access external resources during inference. This assumes the model serving container has been built successfully, meaning any build-time dependencies were allowed in the network policy.

1. **Create a test model**

   1. In a Python notebook, create a model that attempts to access a public internet resource at inference time, like downloading a file or making an API request.
   2. Run this notebook to generate a model in the test workspace. For example:

      ```python
      import mlflow
      import mlflow.pyfunc
      import mlflow.sklearn
      import requests

      class DummyModel(mlflow.pyfunc.PythonModel):
          def load_context(self, context):
              # This method is called when the model is loaded by the serving environment.
              # No network access here in this example, but could be a place for it.
              pass

          def predict(self, _, model_input):
              # This method is called at inference time.
              first_row = model_input.iloc[0]
              try:
                  # Attempting network access during prediction
                  response = requests.get(first_row['host'])
              except requests.exceptions.RequestException as e:
                  # Return the error details as text
                  return f"Error: An error occurred - {e}"
              return [response.status_code]

      with mlflow.start_run(run_name='internet-access-model'):
          wrappedModel = DummyModel()

          # When this model is deployed to a serving endpoint,
          # the environment will be built. If this environment
          # itself (e.g., specified conda_env or python_env)
          # requires packages from the internet, the build-time serverless network policy applies.
          mlflow.pyfunc.log_model(
              artifact_path="internet_access_ml_model",
              python_model=wrappedModel,
              registered_model_name="internet-http-access"
          )
      ```
2. **Create a serving endpoint**

   1. In the workspace navigation, select **AI/ML**.
   2. Click the **Serving** tab.
   3. Click **Create Serving Endpoint**.
   4. Configure the endpoint with the following settings:
      - **Serving Endpoint Name**: Provide a descriptive name.
      - **Entity Details**: Select **Model registry model**.
      - **Model**: Choose the model you created in the previous step (`internet-http-access`).
   5. Click **Confirm**.
      At this stage, the model serving container build process begins. Network policies for `ML Build` will be enforced. If the build fails due to blocked network access for dependencies, the endpoint will not become ready.
   6. Wait for the serving endpoint to reach the **Ready** state. If it fails to become ready, check the denial logs for `network_source_type: ML Build` entries. See [Check denial logs](#denial).
3. **Query the endpoint.**

   1. Use the **Query Endpoint** option in the serving endpoint page to send a test request.

      ```json
      { "dataframe_records": [{ "host": "[https://www.google.com](https://www.google.com)" }] }
      ```
4. **Verify the result for run-time access:**

   - **Internet access enabled at runtime**: The query succeeds and returns a status code like `200`.
   - **Internet access restricted at runtime**: The query fails with a network access error, such as the error message from the `try-except` block in the model code, indicating a connection timeout or host resolution failure.

## Update a network policy

You can update a network policy any time after it is created. To update a network policy:

1. On the details page of the network policy in your accounts console, modify the policy:
   - Change the network access mode.
   - Enable or disable dry-run mode for specific services.
   - Add or remove FQDN or storage destinations.
2. Click **Update**.
3. Refer to **Apply network policy changes** to verify that the updates are applied to existing workloads.
