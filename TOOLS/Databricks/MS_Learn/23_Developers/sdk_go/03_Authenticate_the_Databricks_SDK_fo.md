---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sdk_go/03_Authenticate_the_Databricks_SDK_fo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-go"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SDK for Go - Authenticate the Databricks SDK for Go with your Azure Databricks account or workspace

[← Update the Databricks SDK for Go](<02_Update_the_Databricks_SDK_for_Go.md>) · [Examples →](<04_Examples.md>) · section 3/5 of [Databricks SDK for Go](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to use the Databricks SDK for Go to automate Azure Databricks operations using Go.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-go](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-go); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Databricks SDK for Go implements the *Databricks unified authentication* standard, a consolidated and consistent architectural and programmatic approach to authentication. This approach helps make setting up and automating authentication with Azure Databricks more centralized and predictable. It enables you to configure Databricks authentication once and then use that configuration across multiple Databricks tools and SDKs without further authentication configuration changes. For more information, including more complete code examples in Go, see [Databricks unified authentication](<../unified_auth.md>).

Some of the available coding patterns to initialize Databricks authentication with the Databricks SDK for Go include:

- Use Databricks default authentication by doing one of the following:

  - Create or identify a custom [Databricks configuration profile](<../config_profiles.md>) with the required fields for the target Databricks authentication type. Then set the `DATABRICKS_CONFIG_PROFILE` environment variable to the name of the custom configuration profile.
  - Set the required environment variables for the target Databricks authentication type.

  Then instantiate for example a `WorkspaceClient` object with Databricks default authentication as follows:

  ```go
  import (
    "github.com/databricks/databricks-sdk-go"
  )
  // ...
  w := databricks.Must(databricks.NewWorkspaceClient())
  ```
- Hard-coding the required fields is supported but not recommended, as it risks exposing sensitive information in your code, such as Azure Databricks personal access tokens. The following example hard-codes Azure Databricks host and access token values for Databricks token authentication:

  ```go
  import (
    "github.com/databricks/databricks-sdk-go"
    "github.com/databricks/databricks-sdk-go/config"
  )
  // ...
  w := databricks.Must(databricks.NewWorkspaceClient(&databricks.Config{
    Host:  "https://...",
    Token: "...",
  }))
  ```

See also [Authentication](https://github.com/databricks/databricks-sdk-go#authentication) in the Databricks SDK for Go README.
