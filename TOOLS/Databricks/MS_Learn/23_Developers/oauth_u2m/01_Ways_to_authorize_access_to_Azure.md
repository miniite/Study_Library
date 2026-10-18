---
id: "TOOLS/Databricks/MS_Learn/23_Developers/oauth_u2m/01_Ways_to_authorize_access_to_Azure"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-u2m"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authorize user access to Azure Databricks with OAuth - Ways to authorize access to Azure Databricks resources + Automatic authorization with unified authentication

[← overview](<_index.md>) · [Manually generate OAuth U2M access tokens →](<02_Manually_generate_OAuth_U2M_access.md>) · section 1/3 of [Authorize user access to Azure Databricks with OAuth](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to set up OAuth user account authorization for Azure Databricks APIs, SDKs, and tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-u2m](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-u2m); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Ways to authorize access to Azure Databricks resources

Azure Databricks supports two ways to authorize user accounts with OAuth:

- **Automatic (recommended):** Use [unified authentication](<../unified_auth.md>) if you're working with supported tools and SDKs, such as the Azure Databricks Terraform SDK. This approach handles token generation and refresh automatically.
- **Manual:** Generate a code verifier and challenge, then exchange them for an OAuth token. Use this method if your tool doesn't support unified authentication. For details, see [Manually generate OAuth U2M access tokens](#oauth-u2m-manual).

Note

Before you configure authorization, review the ACL permissions for the type of workspace operations you plan to perform and confirm that your account has the required access level. For details, see [Access control lists](<../../26_Security_compliance/access_control/_index.md>).

To perform OAuth authorization with Databricks SDKs and tools that support unified authentication, integrate the following within your code:

### Environment

To use environment variables for a specific Azure Databricks authentication type with a tool or SDK, see [Authorize access to Azure Databricks resources](<../auth.md>) or the tool's or SDK's documentation. See also [Environment variables and fields for unified authentication](<../env_vars.md>) and the [Authentication method priority](<../unified_auth.md#order-of-eval>).

For [account-level operations](https://docs.databricks.com/api/account), set the following environment variables:

- `DATABRICKS_HOST`, set to the value of your Azure Databricks account console URL, `https://accounts.azuredatabricks.net`.
- `DATABRICKS_ACCOUNT_ID`

For [workspace-level operations](https://docs.databricks.com/api/workspace), set the following environment variables:

- `DATABRICKS_HOST`, set to the value of your Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`.

### Profile

Create or identify an Azure Databricks [configuration profile](<../config_profiles.md>) with the following fields in your `.databrickscfg` file. If you create the profile, replace the placeholders with the appropriate values. To use the profile with a tool or SDK, see [Authorize access to Azure Databricks resources](<../auth.md>) or the tool's or SDK's documentation. See also [Environment variables and fields for unified authentication](<../env_vars.md>) and the [Authentication method priority](<../unified_auth.md#order-of-eval>).

For [account-level operations](https://docs.databricks.com/api/account), set the following values in your `.databrickscfg` file. In this case, the Azure Databricks account console URL is `https://accounts.azuredatabricks.net`:

```
[<some-unique-configuration-profile-name>]
host       = <account-console-url>
account_id = <account-id>
```

For [workspace-level operations](https://docs.databricks.com/api/workspace), set the following values in your `.databrickscfg` file. In this case, the host is the Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`:

```
[<some-unique-configuration-profile-name>]
host = <workspace-url>
```

### CLI

For the Databricks CLI, run the `databricks auth login` command with the following options:

- For [account-level operations](https://docs.databricks.com/api/account), `--host https://accounts.cloud.databricks.com --account-id <account-id>`.
- For [workspace-level operations](https://docs.databricks.com/api/workspace), `--host <workspace-url>`.

Then follow the instructions in your web browser to log in to your Azure Databricks account or workspace.

For more details, see [OAuth authorization with the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication#u2m-auth).

### VS Code

For the Databricks IDE extension, follow the steps in [Set up authorization for the Databricks extension for Visual Studio Code](<../authentication.md#oauth-u2m>).

### Connect

OAuth U2M authentication is supported in Databricks Connect for Python starting with Databricks Runtime 13.1 and for Scala starting with Databricks Runtime 13.3 LTS.

For Databricks Connect, you can either:

- **Use a config profile:** Set workspace-level values in your `.databrickscfg` file as described on the **Profile** tab. Also set the `cluster_id` to your workspace instance URL.
- **Use environment variables:** Set the same values as shown on the **Environment** tab. Also set the `DATABRICKS_CLUSTER_ID` to your workspace instance URL.

Values in `.databrickscfg` take precedence over environment variables.

To initialize Databricks Connect with these settings, see [Compute configuration for Databricks Connect](<../cluster_config/_index.md>).

### Terraform

Before you apply your Terraform configuration, you must run one of the `databricks auth login` commands on the **CLI** tab depending on whether your configuration uses workspace or account operations. These commands generate and cache the required OAuth token at `.databricks/token-cache.json` in your user's home folder.

#### Account-level operations

For default authentication:

```
provider "databricks" {
  alias = "account"
}
```

For direct configuration:

```
provider "databricks" {
  alias      = "account"
  host       = <retrieve-account-console-url>
  account_id = <retrieve-account-id>
}
```

Replace the `retrieve-` placeholders with your own implementation to retrieve the values from the console or some other configuration store, such as [HashiCorp Vault](https://developer.hashicorp.com/vault/docs/what-is-vault). See also [Vault Provider](https://registry.terraform.io/providers/hashicorp/vault/latest/docs). In this example, you can set `account_id` to the Azure Databricks account console URL.

#### Workspace-level operations

For default authentication:

```
  provider "databricks" {
  alias = "workspace"
}
```

For direct configuration:

```
provider "databricks" {
  alias = "workspace"
  host  = <retrieve-workspace-url>
}
```

### Python

Before you run your code, you must run the `databricks auth login` command on the **CLI** tab with either workspace or account operations options. These commands generate and cache the required OAuth token at `.databricks/token-cache.json` in your user's home folder.

#### Account-level operations

For default authentication:

```python
from databricks.sdk import AccountClient

a = AccountClient()
# ...
```

For direct configuration:

```python
from databricks.sdk import AccountClient

a = AccountClient(
  host       = retrieveAccountConsoleUrl(),
  account_id = retrieveAccountId()
)
# ...
```

Replace the `retrieve` placeholders with your own implementation to retrieve the values from the console or some other configuration store, such as [Azure KeyVault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview).

#### Workspace-level operations

For default authentication:

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()
# ...
```

For direct configuration:

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient(host = retrieve_workspace_url())
# ...
```

For more information about authenticating with Azure Databricks tools and SDKs that use Python and that implement [Databricks unified authentication](<../unified_auth.md>), see:

- [Set up the Databricks Connect client for Python](<../install_44c0b6.md#set-up-the-client>)
- [Set up authorization for the Databricks IDE extension](<../authentication.md>)
- [Authenticate the Databricks SDK for Python with your Azure Databricks account or workspace](<../sdk_python/_index.md>)

### Java

Before you run your code, you must run the `databricks auth login` command on the **CLI** tab with either workspace or account operations options. These commands generate and cache the required OAuth token at `.databricks/token-cache.json` in your user's home folder.

#### Account-level operations

For default authentication:

```java
import com.databricks.sdk.AccountClient;
// ...
AccountClient a = new AccountClient();
// ...
```

For direct configuration:

```java
import com.databricks.sdk.AccountClient;
import com.databricks.sdk.core.DatabricksConfig;
// ...
DatabricksConfig cfg = new DatabricksConfig()
  .setHost(retrieveAccountConsoleUrl())
  .setAccountId(retrieveAccountId());
AccountClient a = new AccountClient(cfg);
// ...
```

Replace the `retrieve` placeholders with your own implementation to retrieve the values from the console or some other configuration store, such as [Azure KeyVault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview).

#### Workspace-level operations

For default authentication:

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
WorkspaceClient w = new WorkspaceClient(cfg);
// ...
```

For more information about authorizing and authenticating with Azure Databricks tools and SDKs that use Java and that implement [Databricks unified authentication](<../unified_auth.md>), see:

- [Set up the Databricks Connect client for Scala](<../install_be563c.md#set-up-the-client>) (uses the Databricks SDK for Java for authentication)
- [Authenticate the Databricks SDK for Java with your Azure Databricks account or workspace](<../sdk_java/_index.md>)

### Go

Before you run your code, you must run the `databricks auth login` command on the **CLI** tab with either workspace or account operations options. These commands generate and cache the required OAuth token at `.databricks/token-cache.json` in your user's home folder.

#### Account-level operations

For default authentication:

```go
import (
  "github.com/databricks/databricks-sdk-go"
)
// ...
a := databricks.Must(databricks.NewAccountClient())
// ...
```

For direct configuration:

```go
import (
  "github.com/databricks/databricks-sdk-go"
)
// ...
a := databricks.Must(databricks.NewAccountClient(&databricks.Config{
  Host:      retrieveAccountConsoleUrl(),
  AccountId: retrieveAccountId(),
}))
// ...
```

Replace the `retrieve` placeholders with your own implementation to retrieve the values from the console or some other configuration store, such as [Azure KeyVault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview).

#### Workspace-level operations

For default authentication:

```go
import (
  "github.com/databricks/databricks-sdk-go"
)
// ...
w := databricks.Must(databricks.NewWorkspaceClient())
// ...
```

For direct configuration:

```go
import (
  "github.com/databricks/databricks-sdk-go"
)
// ...
w := databricks.Must(databricks.NewWorkspaceClient(&databricks.Config{
  Host: retrieveWorkspaceUrl(),
}))
// ...
```

For more information about authenticating with Databricks tools and SDKs that use Go and that implement [Databricks client unified authentication](<../unified_auth.md>), see [Authenticate the Databricks SDK for Go with your Azure Databricks account or workspace](<../sdk_go/_index.md>).
