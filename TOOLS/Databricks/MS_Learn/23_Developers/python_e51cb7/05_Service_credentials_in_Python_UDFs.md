---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_e51cb7/05_Service_credentials_in_Python_UDFs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/python"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Python scalar user-defined functions (UDFs) - Service credentials in Python UDFs

[← Evaluation order and null checking](<04_Evaluation_order_and_null_checking.md>) · [Limitations →](<06_Limitations.md>) · section 5/6 of [Python scalar user-defined functions (UDFs)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Register and invoke Python scalar UDFs in Azure Databricks, including service credentials, secrets, named handlers, and custom dependencies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/python](https://learn.microsoft.com/en-us/azure/databricks/udf/python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Session-scoped scalar Python UDFs and scalar Unity Catalog Python UDFs can use Unity Catalog service credentials to securely access external cloud services. This is useful for integrating operations such as cloud-based tokenization, encryption, or secret management directly into your data transformations.

Requirements vary by UDF type and compute. See [Use a service credential in a Python UDF](<../../06_Data_guides/use_service_credentials.md#python-udf-requirements>).

To create a service credential, see [Create service credentials](<../../06_Data_guides/service_credentials.md>).

### Use a service credential in a session-scoped scalar Python UDF

To access the service credential, use the `databricks.service_credentials.getServiceCredentialsProvider()` utility in your UDF logic to initialize cloud SDKs with the appropriate credential. All code must be encapsulated in the UDF body.

```python
@udf
def use_service_credential():
    from azure.mgmt.web import WebSiteManagementClient

    # Assuming there is a service credential named 'testcred' set up in Unity Catalog
    web_client = WebSiteManagementClient(subscription_id, credential = getServiceCredentialsProvider('testcred'))
    # Use web_client to perform operations
```

### Service credentials permissions

Session-scoped UDFs use the caller's permissions. See [Use a service credential in a Python UDF](<../../06_Data_guides/use_service_credentials.md#python-udf-requirements>) for the required privileges.

### Compute-level default credentials for session-scoped UDFs

When used in scalar Python UDFs, Databricks automatically uses the default service credential from the compute environment variable. This behavior allows you to securely reference external services without explicitly managing credential aliases in your UDF code. See [Specify a default service credential for a compute resource](<../../06_Data_guides/use_service_credentials.md#default-service-credential>)

Default credential support is only available in Standard and Dedicated access mode clusters. It is not available on SQL warehouses.

You must install the `azure-identity` package to use the `DefaultAzureCredential` provider. To install the package, see [Notebook-scoped Python libraries](<../../18_Compute/notebooks_python_libraries/_index.md>) or [Compute-scoped libraries](<../../18_Compute/cluster_libraries.md>).

```python
@udf
def use_service_credential():
    from azure.identity import DefaultAzureCredential
    from azure.mgmt.web import WebSiteManagementClient

    # DefaultAzureCredential is automatically using the default service credential for the compute
    web_client_default = WebSiteManagementClient(DefaultAzureCredential(), subscription_id)

    # Use web_client to perform operations
```

### Use a service credential in a scalar Unity Catalog Python UDF

Specify the service credential in the `CREDENTIALS` clause of the UDF definition. You can mark one credential as `DEFAULT` so that patched cloud SDKs automatically use it. On classic compute, this feature requires Databricks Runtime 18.1 or above. On serverless compute and on pro and serverless SQL warehouses, explicitly set the UDF's `environment_version` to `6` or above. For complete compute, networking, and permission requirements, see [Use a service credential in a Python UDF](<../../06_Data_guides/use_service_credentials.md#python-udf-requirements>).

## Get task execution context

Use the TaskContext PySpark API to get context information such as user's identity, cluster tags, spark job ID and more. See [Get task context in a UDF](<../udf_task_context.md>).
