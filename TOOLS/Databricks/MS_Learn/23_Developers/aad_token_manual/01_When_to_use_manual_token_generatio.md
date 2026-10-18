---
id: "TOOLS/Databricks/MS_Learn/23_Developers/aad_token_manual/01_When_to_use_manual_token_generatio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/aad-token-manual"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get Microsoft Entra ID tokens manually - When to use manual token generation + Get tokens for users

[← overview](<_index.md>) · [Get tokens for service principals →](<02_Get_tokens_for_service_principals.md>) · section 1/5 of [Get Microsoft Entra ID tokens manually](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to manually generate Microsoft Entra ID access tokens for users and service principals to authenticate with Databricks REST APIs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/aad-token-manual](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/aad-token-manual); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## When to use manual token generation

Use manual token generation only when:

- You need to integrate with systems that cannot use Azure CLI or unified authentication
- You require explicit control over token lifecycle and refresh
- You are debugging authentication issues

For all other use cases, use the recommended authentication methods that handle token management automatically.

Use the Azure CLI or the Microsoft Authentication Library (MSAL) to get Microsoft Entra ID access tokens for users.

### Azure CLI method

1. Get the Azure subscription ID for your user account:

   - **From the Azure Databricks workspace:** Click your username > **Azure Portal** > **Overview**, and find the **Subscription ID**.
   - **With the Azure CLI:** Run the following command (replace with your workspace URL):

     ```bash
     az databricks workspace list --query "[?workspaceUrl==\`adb-0000000000000000.0.azuredatabricks.net\`].{id:id}" -o tsv

     # /subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/my-rg/providers/Microsoft.Databricks/workspaces/my-ws
     ```

     The `00000000-0000-0000-0000-000000000000` after `/subscriptions/` is your subscription ID.

     If you get a tenant error, sign in to the correct tenant:

     ```bash
     az login -t <tenant-id>
     ```

     See [Get subscription and tenant IDs in the Azure portal](https://learn.microsoft.com/en-us/azure/azure-portal/get-subscription-tenant-id).
2. Sign in to Azure:

   ```bash
   az login
   ```
3. Set the correct subscription:

   ```bash
   az account set -s <subscription-id>
   ```
4. Generate the access token:

   ```bash
   az account get-access-token \
   --resource 2ff814a6-3304-4ab8-85cb-cd0e6f879c1d \
   --query "accessToken" \
   -o tsv
   ```

   The resource ID `2ff814a6-3304-4ab8-85cb-cd0e6f879c1d` is the standard identifier for Azure Databricks across all Azure environments.

### MSAL method

Use the [Microsoft Authentication Library (MSAL)](https://learn.microsoft.com/en-us/azure/active-directory/develop/msal-overview) to get Microsoft Entra ID access tokens programmatically. MSAL supports two flows:

- **Authorization code flow (interactive):** Launches a browser for user sign-in. Use this when two-factor or federated authentication is enabled, or when admin consent is required.
- **Username-password flow (programmatic):** Authenticates with a username and password. Only use this when you have authority to sign in programmatically.

Before using MSAL, you must register an application in Microsoft Entra ID. See [Register an app by using the Azure portal](https://learn.microsoft.com/en-us/azure/active-directory/develop/scenario-web-app-sign-user-app-registration?tabs=python#register-an-app-by-using-the-azure-portal). When registering:

1. Set **Supported account types** to **Accounts in this organizational directory only (Single tenant)**.
2. Set **Redirect URI** to **Public client/native (mobile & desktop)** with value `http://localhost`.
3. Note the **Application (client) ID** and **Directory (tenant) ID** from the app's **Overview** page.
4. Add the **AzureDatabricks** API permission:
   1. Go to **API permissions** > **Add a permission**.
   2. Search for and select **AzureDatabricks**.
   3. Enable **user\_impersonation** and click **Add permissions**.
   4. Click **Grant admin consent** (requires admin privileges).

#### Authorization code flow

Install the MSAL Python SDK:

```bash
pip install msal
```

Save the following code as `get-tokens.py`:

```python
from msal import PublicClientApplication
import sys

# Provide client ID and tenant ID as command-line arguments
client_id = sys.argv[1] if len(sys.argv) > 1 else '<client-id>'
tenant_id = sys.argv[2] if len(sys.argv) > 1 else '<tenant-id>'

scopes = ['2ff814a6-3304-4ab8-85cb-cd0e6f879c1d/.default']

app = PublicClientApplication(
  client_id=client_id,
  authority=f"https://login.microsoftonline.com/{tenant_id}"
)

result = app.acquire_token_interactive(scopes=scopes)

if 'error' in result:
  print(f"Error: {result['error']}")
  print(f"Description: {result['error_description']}")
else:
  print(f"Access token:\n{result['access_token']}")
  print(f"\nRefresh token:\n{result['refresh_token']}")
```

Run the script:

```bash
python get-tokens.py <client-id> <tenant-id>
```

#### Username-password flow

Save the following code as `get-tokens-user.py`:

```python
from msal import PublicClientApplication
import sys

client_id = sys.argv[1] if len(sys.argv) > 1 else '<client-id>'
tenant_id = sys.argv[2] if len(sys.argv) > 1 else '<tenant-id>'
username = sys.argv[3] if len(sys.argv) > 1 else '<username>'
password = sys.argv[4] if len(sys.argv) > 1 else '<password>'

scopes = ['2ff814a6-3304-4ab8-85cb-cd0e6f879c1d/.default']

app = PublicClientApplication(
  client_id=client_id,
  authority=f"https://login.microsoftonline.com/{tenant_id}"
)

result = app.acquire_token_by_username_password(
  username=username,
  password=password,
  scopes=scopes
)

if 'error' in result:
  print(f"Error: {result['error']}")
  print(f"Description: {result['error_description']}")
else:
  print(f"Access token:\n{result['access_token']}")
  print(f"\nRefresh token:\n{result['refresh_token']}")
```

Run the script:

```bash
python get-tokens-user.py <client-id> <tenant-id> <username> <password>
```
