---
id: "TOOLS/Databricks/MS_Learn/23_Developers/oauth_m2m/04_Authorize_with_OAuth_M2M_using_a_c"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authorize service principal access to Azure Databricks with OAuth - Authorize with OAuth M2M using a client ID and secret - Step 2: Use OAuth authorization

[← Authorize with OAuth M2M using a client ID and secret - Step 1: Create an OAuth secret](<03_Authorize_with_OAuth_M2M_using_a_c.md>) · [Authorize with OAuth M2M using a client ID and secret - Manually generate OAuth M2M access tokens →](<05_Authorize_with_OAuth_M2M_using_a_c.md>) · section 4/6 of [Authorize service principal access to Azure Databricks with OAuth](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to set up OAuth authentication and authorization for Databricks on your cloud account with a Databricks service principal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use OAuth authorization with the unified authentication tool, you must set the following associated environment variables, `.databrickscfg` fields, Terraform fields, or `Config` fields:

- The Azure Databricks host, specified as `https://accounts.azuredatabricks.net` for account operations or the target [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net` for workspace operations.
- The Azure Databricks account ID, for Azure Databricks account operations.
- The service principal client ID.
- The service principal secret.

To perform OAuth service principal authentication, integrate the following within your code, based on the participating tool or SDK:

#### Environment

To use environment variables for a specific Azure Databricks authentication type with a tool or SDK, see [Authorize access to Azure Databricks resources](<../auth.md>) or the tool's or SDK's documentation. See also [Environment variables and fields for unified authentication](<../env_vars.md>) and the [Authentication method priority](<../unified_auth.md#order-of-eval>).

For [account-level operations](https://docs.databricks.com/api/account), set the following environment variables:

- `DATABRICKS_HOST`, set to the value of your Azure Databricks account console URL, `https://accounts.azuredatabricks.net`.
- `DATABRICKS_ACCOUNT_ID`
- `DATABRICKS_CLIENT_ID`
- `DATABRICKS_CLIENT_SECRET`

For [workspace-level operations](https://docs.databricks.com/api/workspace), set the following environment variables:

- `DATABRICKS_HOST`, set to the value of your Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`.
- `DATABRICKS_CLIENT_ID`
- `DATABRICKS_CLIENT_SECRET`

#### Profile

Create or identify an Azure Databricks [configuration profile](<../config_profiles.md>) with the following fields in your `.databrickscfg` file. If you create the profile, replace the placeholders with the appropriate values. To use the profile with a tool or SDK, see [Authorize access to Azure Databricks resources](<../auth.md>) or the tool's or SDK's documentation. See also [Environment variables and fields for unified authentication](<../env_vars.md>) and the [Authentication method priority](<../unified_auth.md#order-of-eval>).

For [account-level operations](https://docs.databricks.com/api/account), set the following values in your `.databrickscfg` file. In this case, the Azure Databricks account console URL is `https://accounts.azuredatabricks.net`:

```
[<some-unique-configuration-profile-name>]
host          = <account-console-url>
account_id    = <account-id>
client_id     = <service-principal-client-id>
client_secret = <service-principal-secret>
```

For [workspace-level operations](https://docs.databricks.com/api/workspace), set the following values in your `.databrickscfg` file. In this case, the host is the Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`:

```
[<some-unique-configuration-profile-name>]
host          = <workspace-url>
client_id     = <service-principal-client-id>
client_secret = <service-principal-secret>
```

#### CLI

For the Databricks CLI, do one of the following:

- Set the environment variables as specified on the **Environment** tab.
- Set the values in your `.databrickscfg` file as specified on the **Profile** tab.

Environment variables always take precedence over values in your `.databrickscfg` file.

See also [OAuth machine-to-machine (M2M) authentication](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication#m2m-auth).

#### Connect

Note

OAuth service principal authentication is supported on the following Databricks Connect versions:

- For Python, Databricks Connect for Databricks Runtime 14.0 and above.
- For Scala, Databricks Connect for Databricks Runtime 13.3 LTS and above. The Databricks SDK for Java that is included with Databricks Connect for Databricks Runtime 13.3 LTS and above must be upgraded to Databricks SDK for Java 0.17.0 or above.

For Databricks Connect, you can either:

- **Use a config profile:** Set workspace-level values in your `.databrickscfg` file as described on the **Profile** tab. Also set the `cluster_id` to your workspace instance URL.
- **Use environment variables:** Set the same values as shown on the **Environment** tab. Also set the `DATABRICKS_CLUSTER_ID` to your workspace instance URL.

Values in `.databrickscfg` take precedence over environment variables.

To initialize Databricks Connect with these settings, see [Compute configuration for Databricks Connect](<../cluster_config/_index.md>).

#### VS Code

For the Databricks IDE extension, do the following:

1. Set the values in your `.databrickscfg` file for Azure Databricks [workspace-level operations](https://docs.databricks.com/api/workspace) as specified on the **Profile** tab.
2. In the **Configuration** pane of the Databricks IDE extension, click **Configure Databricks**.
3. In the **Command Palette**, for **Databricks Host**, enter your [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`, and then press `Enter`.
4. In the **Command Palette**, select your target profile's name in the list for your URL.

For more details, see [Set up authorization for the Databricks IDE extension](<../authentication.md>).

#### Terraform

#### Account-level operations

For default authentication:

```
provider "databricks" {
  alias = "accounts"
}
```

For direct configuration:

```
provider "databricks" {
  alias         = "accounts"
  host          = <retrieve-account-console-url>
  account_id    = <retrieve-account-id>
  client_id     = <retrieve-client-id>
  client_secret = <retrieve-client-secret>
}
```

Replace the `retrieve` placeholders with your own implementation to retrieve the values from the console or some other configuration store, such as [HashiCorp Vault](https://developer.hashicorp.com/vault/docs/what-is-vault). See also [Vault Provider](https://registry.terraform.io/providers/hashicorp/vault/latest/docs). In this case, the Azure Databricks account console URL is `https://accounts.azuredatabricks.net`.

#### Workspace-level operations

For default configuration:

```
provider "databricks" {
  alias = "workspace"
}
```

For direct configuration:

```
provider "databricks" {
  alias         = "workspace"
  host          = <retrieve-workspace-url>
  client_id     = <retrieve-client-id>
  client_secret = <retrieve-client-secret>
}
```

Replace the `retrieve` placeholders with your own implementation to retrieve the values from the console or some other configuration store, such as [HashiCorp Vault](https://developer.hashicorp.com/vault/docs/what-is-vault). See also [Vault Provider](https://registry.terraform.io/providers/hashicorp/vault/latest/docs). In this case, the host is the Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`.

For more information about authenticating with the Databricks Terraform provider, see [Authentication](https://registry.terraform.io/providers/databricks/databricks/latest/docs#authentication).

#### Python

#### Account-level operations

For default configuration:

```python
from databricks.sdk import AccountClient

a = AccountClient()
# ...
```

For direct configuration:

```python
from databricks.sdk import AccountClient

a = AccountClient(
  host          = retrieve_account_console_url(),
  account_id    = retrieve_account_id(),
  client_id     = retrieve_client_id(),
  client_secret = retrieve_client_secret()
)
# ...
```

Replace the `retrieve` placeholders with your own implementation, to retrieve the values from the console or other configuration store, such as [Azure KeyVault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview). In this case, the Azure Databricks account console URL is `https://accounts.azuredatabricks.net`.

#### Workspace-level operations

For default configuration:

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()
# ...
```

For direct configuration:

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient(
  host          = retrieve_workspace_url(),
  client_id     = retrieve_client_id(),
  client_secret = retrieve_client_secret()
)
# ...
```

Replace the `retrieve` placeholders with your own implementation to retrieve the values from the console, or other configuration store, such as [Azure KeyVault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview). In this case, the host is the Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`.

For more information about authenticating with Databricks tools and SDKs that use Python and implement unified authentication, see:

- [Set up the Databricks Connect client for Python](<../install_44c0b6.md#set-up-the-client>)
- [Authenticate the Databricks SDK for Python with your Azure Databricks account or workspace](<../sdk_python/_index.md>)

Note

The Databricks IDE extension uses Python but has not yet implemented OAuth service principal authentication.

#### Java

#### Workspace-level operations

For default configuration:

```java
import com.databricks.sdk.WorkspaceClient;
// ...
WorkspaceClient w = new WorkspaceClient();
// ...
```

For direct configuration:

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.core.DatabricksConfig;
// ...
DatabricksConfig cfg = new DatabricksConfig()
  .setHost(retrieveWorkspaceUrl())
  .setClientId(retrieveClientId())
  .setClientSecret(retrieveClientSecret());
WorkspaceClient w = new WorkspaceClient(cfg);
// ...
```

Replace the `retrieve` placeholders with your own implementation to retrieve the values from the console, or other configuration store, such as [Azure KeyVault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview). In this case, the host is the Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`.

For more information about authenticating with Databricks tools and SDKs that use Java and implement unified authentication, see:

- [Set up the Databricks Connect client for Scala](<../install_be563c.md#set-up-the-client>) (the Databricks Connect client for Scala uses the included Databricks SDK for Java for authentication)
- [Authenticate the Databricks SDK for Java with your Azure Databricks account or workspace](<../sdk_java/_index.md>)

#### Go

#### Account-level operations

Default configuration:

```go
import "github.com/databricks/databricks-sdk-go"

// Uses environment configuration automatically
a := databricks.Must(databricks.NewAccountClient())
```

For direct configuration:

```go
import (
  "github.com/databricks/databricks-sdk-go"
)
// ...
a := databricks.Must(databricks.NewAccountClient(&databricks.Config{
  Host:         retrieveWorkspaceUrl(),
  ClientId:     retrieveClientId(),
  ClientSecret: retrieveClientSecret(),
}))
// ...
```

Replace the `retrieve` placeholders with your own implementation to retrieve the values from the console, or other configuration store, such as [Azure KeyVault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview). In this case, the Azure Databricks account console URL is `https://accounts.azuredatabricks.net`.

#### Workspace-level operations

For default configuration:

```go
import "github.com/databricks/databricks-sdk-go"

// Uses environment configuration automatically
w := databricks.Must(databricks.NewWorkspaceClient())
```

For direct configuration:

```go
import "github.com/databricks/databricks-sdk-go"
// ...
w := databricks.Must(databricks.NewWorkspaceClient(&databricks.Config{
    Host:         retrieveAccountConsoleUrl(),
    ClientId:     retrieveClientId(),
    ClientSecret: retrieveClientSecret(),
}))
// ...
```

Replace the `retrieve` placeholders with your own implementation to retrieve the values from the console, or other configuration store, such as [Azure KeyVault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview). In this case, the host is the Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`.

For more information about authenticating with Databricks tools and SDKs that use Go and that implement [Databricks client unified authentication](<../unified_auth.md>), see [Authenticate the Databricks SDK for Go with your Azure Databricks account or workspace](<../sdk_go/_index.md>).
