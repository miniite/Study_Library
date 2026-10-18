---
id: "TOOLS/Databricks/MS_Learn/23_Developers/oauth_federation_exchange/01_Authentication_process_Configure_y"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-exchange"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authenticate with an identity provider token - Authentication process + Configure your environment

[← overview](<_index.md>) · [Implement a custom authorization provider →](<02_Implement_a_custom_authorization_p.md>) · section 1/3 of [Authenticate with an identity provider token](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to securely call a Databricks REST API using a token from a federated identity provider.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-exchange](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-exchange); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Authentication process

To authenticate Azure Databricks API access with a token from a federated identity provider, first set the required environment variables or configuration fields. Your preferred tool or SDK retrieves the federated JSON Web Token (JWT) from the location you specify, exchanges it for a Azure Databricks OAuth token, and uses the OAuth token to authenticate Azure Databricks REST API calls.

## Prerequisites

Before you begin, perform the following steps:

1. [Create a federation policy](<../oauth_federation_policy/_index.md>) for your account or service principal.
2. Obtain a valid JWT from your identity provider that matches the policy. Tokens must be signed using RS256 or ES256. The steps vary by provider, so refer to your provider’s documentation or ask an administrator.

Configure your environment based on where your federated token comes from. Set the following environment variables, `.databrickscfg` fields, Terraform fields, or `Config` fields:

- **Databricks host:** `https://accounts.azuredatabricks.net` for account operations or the target [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net` for workspace operations.
- **Databricks account ID:** Only required if the host is the account console URL.
- **Service principal client ID:** Only required for workload identity federation. Must not be set if authenticating using an account-wide token federation policy.
- **Databricks authentication type:** `env-oidc` if the token comes from an environment variable. `file-oidc` if the token comes from a file.
- **OIDC token environment variable:** The name of the environment variable that contains the token. Only required if the authentication method is `env-oidc`. Defaults to `DATABRICKS_OIDC_TOKEN`.
- **OIDC token filepath:** Path to the file that contains the federated token. Only required if the authentication method is `file-oidc`.

For a complete reference of all unified authentication environment variables and configuration fields, see [Environment variables and fields for unified authentication](<../env_vars.md>).

Choose your preferred configuration method to set up the authentication environment:

### Environment

Set the following environment variables:

```bash
export DATABRICKS_HOST=<workspace-url-or-account-console-url>
export DATABRICKS_ACCOUNT_ID=<account-id>  # If DATABRICKS_HOST is the account console URL
export DATABRICKS_CLIENT_ID=<client-id>    # Only for workload identity federation
export DATABRICKS_AUTH_TYPE=<auth-method> # env-oidc or file-oidc
export DATABRICKS_OIDC_TOKEN_ENV=<token-env-name>  # If auth type is env-oidc
export DATABRICKS_OIDC_TOKEN_FILEPATH=<token-filepath-name> # If auth type is file-oidc
```

### Profile

Create or identify a `.databrickscfg` [configuration profile](<../config_profiles.md>) with the following fields:

```
[<profile-name>]
host = <workspace-url-or-account-console-url>
account_id = <account-id>  # If host is the account console URL
client_id = <client-id>    # Only for workload identity federation
auth_type = <auth-method>  # env-oidc or file-oidc
oidc_token_env = <token-env-name>  # If auth type is env-oidc
oidc_token_filepath = <token-filepath-name> # If auth type is file-oidc
```

### CLI

For the Databricks CLI, do one of the following:

- Set the environment variables as specified on the **Environment** tab.
- Set the values in your `.databrickscfg` file as specified on the **Profile** tab.

Environment variables always take precedence over values in your `.databrickscfg` file.

### Connect

For Databricks Connect, you can either:

- **Use a config profile:** Set workspace-level values in your `.databrickscfg` file as described on the **Profile** tab. Also set the `cluster_id` to your workspace instance URL.
- **Use environment variables:** Set the same values as shown on the **Environment** tab. Also set the `DATABRICKS_CLUSTER_ID` to your workspace instance URL.

Values in `.databrickscfg` take precedence over environment variables.

To initialize Databricks Connect with these settings, see [Compute configuration for Databricks Connect](<../cluster_config/_index.md>).

### VS Code

For the Databricks IDE extension, do the following:

1. Set the values in your `.databrickscfg` file for Azure Databricks [workspace-level operations](https://docs.databricks.com/api/workspace) as specified on the **Profile** tab.
2. In the **Configuration** pane of the Databricks IDE extension, click **Configure Databricks**.
3. In the **Command Palette**, for **Databricks Host**, enter your [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`, and then press `Enter`.
4. In the **Command Palette**, select your target profile's name in the list for your URL.

For more details, see [Set up authorization for the Databricks IDE extension](<../authentication.md>).

### Terraform

For account-level operations

```
provider "databricks" {
  alias = "accounts"
}
```

For workspace-level operations:

```
provider "databricks" {
  alias = "workspace"
}
```

### Python

For workspace-level operations:

```python
from databricks.sdk import WorkspaceClient

# Uses environment configuration automatically
w = WorkspaceClient()
```

For account-level operations:

```python
from databricks.sdk import AccountClient

# Uses environment configuration automatically
a = AccountClient()
```

### Java

For workspace-level operations:

```java
import com.databricks.sdk.WorkspaceClient;

// Uses environment configuration automatically
WorkspaceClient w = new WorkspaceClient();
```

For account-level operations:

```java
import com.databricks.sdk.AccountClient;

// Uses environment configuration automatically
AccountClient a = new AccountClient();
```

### Go

For workspace-level operations:

```go
import "github.com/databricks/databricks-sdk-go"

// Uses environment configuration automatically
w := databricks.Must(databricks.NewWorkspaceClient())
```

For account-level operations:

```go
import "github.com/databricks/databricks-sdk-go"

// Uses environment configuration automatically
a := databricks.Must(databricks.NewAccountClient())
```

For more information about authenticating with Databricks tools and SDKs that use Go and that implement [Databricks client unified authentication](<../unified_auth.md>), see [Authenticate the Databricks SDK for Go with your Azure Databricks account or workspace](<../sdk_go/_index.md>).

## Access Databricks APIs

After you configure your environment, you can use the Databricks CLI and SDKs normally. They automatically handle the token exchange and use the resulting OAuth token for API authentication.

### CLI

```bash
databricks clusters list
```

### Python

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()  # Uses environment configuration
clusters = w.clusters.list()
```

### Java

```java
import com.databricks.sdk.WorkspaceClient;

WorkspaceClient w = new WorkspaceClient();
List<ClusterDetails> clusters = w.clusters().list();
```

### Go

```go
import "github.com/databricks/databricks-sdk-go"

w := databricks.Must(databricks.NewWorkspaceClient())
clusters := w.Clusters.ListAll(context.Background(), compute.List{})
```
