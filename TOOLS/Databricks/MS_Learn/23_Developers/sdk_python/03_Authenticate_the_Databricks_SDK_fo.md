---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sdk_python/03_Authenticate_the_Databricks_SDK_fo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-python"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SDK for Python - Authenticate the Databricks SDK for Python with your Azure Databricks account or workspace

[← Get started with the Databricks SDK for Python](<02_Get_started_with_the_Databricks_SD.md>) · [Use the Databricks SDK for Python from an Azure Databricks notebook →](<04_Use_the_Databricks_SDK_for_Python.md>) · section 3/8 of [Databricks SDK for Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Learn how to use the Databricks SDK for Python to automate Databricks operations using Python.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-python](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes how to authenticate the Databricks SDK for Python from your local development machine over to your Azure Databricks account or workspace. To authenticate the Databricks SDK for Python from within an Azure Databricks notebook, skip ahead to [Use the Databricks SDK for Python from an Azure Databricks notebook](#notebook).

The Databricks SDK for Python implements the *Databricks unified authentication* standard, a consolidated and consistent architectural and programmatic approach to authentication. This approach helps make setting up and automating authentication with Azure Databricks more centralized and predictable. It enables you to configure Databricks authentication once and then use that configuration across multiple Databricks tools and SDKs without further authentication configuration changes. For more information, including more complete code examples in Python, see [Databricks unified authentication](<../unified_auth.md>).

Note

The Databricks SDK for Python has not yet implemented [Authenticate with Azure managed identities](<../azure_mi/_index.md>).

Some of the available coding patterns to initialize Databricks authentication with the Databricks SDK for Python include:

- Use Databricks default authentication by doing one of the following:

  - Create or identify a custom [Databricks configuration profile](<../config_profiles.md>) with the required fields for the target Databricks authentication type. Then set the `DATABRICKS_CONFIG_PROFILE` environment variable to the name of the custom configuration profile.
  - Set the required environment variables for the target Databricks authentication type.

  Then instantiate for example a `WorkspaceClient` object with Databricks default authentication as follows:

  ```python
  from databricks.sdk import WorkspaceClient

  w = WorkspaceClient()
  # ...
  ```
- Hard-coding the required fields is supported but not recommended, as it risks exposing sensitive information in your code, such as Azure Databricks personal access tokens. The following example hard-codes Azure Databricks host and access token values for Databricks token authentication:

  ```python
  from databricks.sdk import WorkspaceClient

  w = WorkspaceClient(
    host = 'https://...',
    token = '...'
  )
  # ...
  ```

See also [Authentication](https://databricks-sdk-py.readthedocs.io/en/latest/authentication.html) in the Databricks SDK for Python documentation.
