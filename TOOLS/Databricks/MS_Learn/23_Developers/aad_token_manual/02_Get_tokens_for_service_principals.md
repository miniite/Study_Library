---
id: "TOOLS/Databricks/MS_Learn/23_Developers/aad_token_manual/02_Get_tokens_for_service_principals"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/aad-token-manual"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get Microsoft Entra ID tokens manually - Get tokens for service principals

[← When to use manual token generation + Get tokens for users](<01_When_to_use_manual_token_generatio.md>) · [Use tokens with Databricks APIs →](<03_Use_tokens_with_Databricks_APIs.md>) · section 2/5 of [Get Microsoft Entra ID tokens manually](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to manually generate Microsoft Entra ID access tokens for users and service principals to authenticate with Databricks REST APIs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/aad-token-manual](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/aad-token-manual); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Service principals use the [OAuth 2.0 client credentials flow](https://learn.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-client-creds-grant-flow) and can have different access control than regular users.

### Create a service principal

If you don't have a service principal, create one using the Azure portal or Azure CLI:

#### Azure portal

1. Sign in to the [Azure portal](https://portal.azure.com/).
2. Switch to the correct tenant using **Directories + subscriptions** if needed.
3. Search for and select **Microsoft Entra ID**.
4. Click **+ Add** > **App registration**.
5. Enter a **Name** and select **Accounts in this organizational directory only (Single tenant)**.
6. Click **Register**.
7. Copy these values from the **Overview** page:
   - **Application (client) ID**
   - **Directory (tenant) ID**
8. Go to **Certificates & secrets** > **Client secrets** > **New client secret**.
9. Add a description, set an expiry period, and click **Add**.
10. Copy and securely store the client secret **Value**.

#### Azure CLI

See [Create an Azure service principal with Azure CLI](https://learn.microsoft.com/en-us/cli/azure/azure-cli-sp-tutorial-1) for complete instructions.

### Generate a token

Generate a token using the REST API or Azure CLI. Gather the following information first:

- **Tenant ID:** The **Directory (tenant) ID** from Microsoft Entra ID
- **Client ID:** The **Application (client) ID** from Microsoft Entra ID
- **Client secret:** The client secret **Value** from Microsoft Entra ID

#### REST API method

```bash
curl -X POST -H 'Content-Type: application/x-www-form-urlencoded' \
https://login.microsoftonline.com/<tenant-id>/oauth2/v2.0/token \
-d 'client_id=<client-id>' \
-d 'grant_type=client_credentials' \
-d 'scope=2ff814a6-3304-4ab8-85cb-cd0e6f879c1d%2F.default' \
-d 'client_secret=<client-secret>'
```

The access token is in the `access_token` field of the response.

#### Azure CLI method

1. Get your Azure subscription ID. See [Get tokens for users](#get-tokens-for-users).
2. Sign in with your service principal:

   ```bash
   az login \
   --service-principal \
   -t <tenant-id> \
   -u <client-id> \
   -p <client-secret>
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
