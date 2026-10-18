---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_batch_udf/04_Service_credentials_in_Batch_Unity"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/python-batch-udf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Batch Python user-defined functions (UDFs) in Unity Catalog - Service credentials in Batch Unity Catalog Python UDFs

[← Environment isolation](<03_Environment_isolation.md>) · [Get task execution context →](<05_Get_task_execution_context.md>) · section 4/5 of [Batch Python user-defined functions (UDFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Create Batch Python UDFs in Unity Catalog to process data in pandas batches.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/python-batch-udf](https://learn.microsoft.com/en-us/azure/databricks/udf/python-batch-udf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Batch Unity Catalog Python UDFs can use Unity Catalog service credentials to access external cloud services. This is particularly useful for integrating cloud functions like security tokenizers into data processing workflows.

Note

**UDF-specific API for service credentials:**  
In UDFs, use `databricks.service_credentials.getServiceCredentialsProvider()` to access service credentials.

This differs from the `dbutils.credentials.getServiceCredentialsProvider()` function used in notebooks, which isn’t available in UDF execution contexts.

To create a service credential, see [Create service credentials](<../../06_Data_guides/service_credentials.md>).

Specify the service credential you want to use in the `CREDENTIALS` clause in the UDF definition:

```sql
CREATE OR REPLACE TEMPORARY FUNCTION example_udf(data STRING)
RETURNS STRING
LANGUAGE PYTHON
PARAMETER STYLE PANDAS
HANDLER 'handler_function'
CREDENTIALS (
  `credential-name` DEFAULT,
  `complicated-credential-name` AS short_name,
  `simple-cred`,
  cred_no_quotes
)
AS $$
# Python code here
$$;
```

### Service credentials permissions

For creation and caller permission requirements across compute types, see [Use a service credential in a Python UDF](<../../06_Data_guides/use_service_credentials.md#python-udf-requirements>).

### Default credentials and aliases

You can include multiple credentials in the `CREDENTIALS` clause, but only one can be marked as `DEFAULT`. You can alias non-default credentials using the `AS` keyword. Each credential must have a unique alias.

Patched cloud SDKs automatically pick up default credentials. The default credential takes precedence over any default specified in the compute's Spark configuration, and persists in the Unity Catalog UDF definition.

You must install the `azure-identity` package to use the `DefaultAzureCredential` provider. Use the `ENVIRONMENT` clause to install external libraries. To learn more about installing external libraries, see [Extend UDFs using custom dependencies](<../unity_catalog/_index.md>).

### Service credential example - Azure Blob Storage

The following example uses a service credential to access Azure Blob Storage from a Batch Unity Catalog Python UDF:

```python
%sql
CREATE OR REPLACE FUNCTION main.test.read_azure_blob(blob_name STRING) RETURNS STRING LANGUAGE PYTHON
PARAMETER STYLE PANDAS
HANDLER 'batchhandler'
CREDENTIALS (
  `batch-udf-service-creds-example-cred` DEFAULT
)
ENVIRONMENT (
  dependencies = '["azure-identity", "azure-storage-blob"]', environment_version = 'None'
)
AS $$
import pandas as pd
from azure.identity import DefaultAzureCredential
from azure.storage.blob import BlobServiceClient

def batchhandler(it):
  # DefaultAzureCredential automatically uses the DEFAULT service credential
  credential = DefaultAzureCredential()
  blob_service = BlobServiceClient(
    account_url="https://your-storage-account.blob.core.windows.net",
    credential=credential
  )
  container = blob_service.get_container_client("your-container")

  for blob_names in it:
    results = []
    for name in blob_names:
      blob_client = container.get_blob_client(name)
      try:
        content = blob_client.download_blob().readall().decode("utf-8")
        results.append(content)
      except Exception as e:
        results.append(f"Error: {e}")
    yield pd.Series(results)
$$;
```

Call the UDF after it is registered:

```sql
SELECT main.test.read_azure_blob(blob_name)
FROM VALUES
('config/settings.json'),
('data/input.txt')
AS t(blob_name)
```
