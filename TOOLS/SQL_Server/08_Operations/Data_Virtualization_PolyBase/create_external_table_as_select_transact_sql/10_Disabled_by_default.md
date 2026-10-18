---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_table_as_select_transact_sql/10_Disabled_by_default"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-as-select-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL TABLE AS SELECT (CETAS) (Transact-SQL) - Disabled by default

[← Limitations and restrictions](<09_Limitations_and_restrictions.md>) · [Troubleshoot →](<11_Troubleshoot.md>) · section 10/12 of [CREATE EXTERNAL TABLE AS SELECT (CETAS) (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/12)** - CREATE EXTERNAL TABLE AS SELECT (CETAS) creates an external table and then exports, in parallel, the results of a T-SQL SELECT statement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-as-select-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-as-select-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

CREATE EXTERNAL TABLE AS SELECT (CETAS) allows you to export data from your SQL managed instance into an external storage account, so there is potential for data exfiltration risk with these capabilities. Therefore, CETAS is disabled by default for Azure SQL Managed Instance.

### Enable CETAS

CETAS for Azure SQL Managed Instance can only be enabled via a method that requires elevated Azure permissions, and cannot be enabled via T-SQL. Because of the risk of unauthorized data exfiltration, CETAS cannot be enabled via the `sp_configure` T-SQL stored procedure, but instead requires that the user action outside of the SQL managed instance. 

#### Permissions to enable CETAS

To enable via Azure PowerShell, your user running the command must have **Contributor** or **SQL Security Manager** Azure RBAC roles for your SQL managed instance.

A custom role can be created for this as well, requiring the **Read** and **Write** action for the `Microsoft.Sql/managedInstances/serverConfigurationOptions` action.

#### Methods to enable CETAS

**PowerShell**

In order to invoke the PowerShell commands on a computer, [Az package version 9.7.0](https://www.powershellgallery.com/packages/Az/9.7.0) or newer must be installed locally. Or, consider using the [Azure Cloud Shell](https://learn.microsoft.com/en-us/azure/cloud-shell/overview) to run Azure PowerShell at [shell.azure.com](https://shell.azure.com/).

First, sign in to Azure and set the proper context for your subscription:

```powershell
Login-AzAccount
$SubscriptionID = "<YourSubscriptionIDHERE>"
Select-AzSubscription -SubscriptionName $SubscriptionID
```

To manage the server configuration option `allowPolybaseExport`, adjust the following PowerShell scripts to your subscription and SQL managed instance name, then run the commands. For more information, see [Set-AzSqlServerConfigurationOption](https://learn.microsoft.com/en-us/powershell/module/az.sql/set-azsqlserverconfigurationoption) and [Get-AzSqlServerConfigurationOption](https://learn.microsoft.com/en-us/powershell/module/az.sql/get-azsqlserverconfigurationoption).

```powershell
# Enable ServerConfigurationOption with name "allowPolybaseExport"
Set-AzSqlServerConfigurationOption -ResourceGroupName "resource_group_name" -InstanceName "ManagedInstanceName" `
-Name "allowPolybaseExport" -Value 1
```

To disable the server configuration option "allowPolybaseExport":

```powershell
# Disable ServerConfigurationOption with name "allowPolybaseExport"
Set-AzSqlServerConfigurationOption -ResourceGroupName "resource_group_name" -InstanceName "ManagedInstanceName" `
-Name "allowPolybaseExport" -Value 0
```

To get the current value of the server configuration option "allowPolybaseExport":

```powershell
# Get ServerConfigurationOptions with name "allowPolybaseExport"
Get-AzSqlServerConfigurationOption -ResourceGroupName "resource_group_name" -InstanceName "ManagedInstanceName" `
-Name "allowPolybaseExport"
```
    
**Azure CLI**

You can use [the Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) to manage the server configuration option "allowPolybaseExport".

First, open either a Windows Command Prompt (CMD) or PowerShell and sign into Azure. If needed, [switch to your subscription](https://learn.microsoft.com/en-us/cli/azure/manage-azure-subscriptions-azure-cli).

```azurecli-interactive
az login
$subscriptionId = "<your subscription ID>"
az account set --subscription $subscriptionId
```

Use the `az sql mi server-configuration-option set` to enable the server configuration option with name "allowPolybaseExport":

```azurecli-interactive
# Enable server-configuration-option with name "allowPolybaseExport"
az sql mi server-configuration-option set --resource-group 'resource_group_name' --managed-instance-name 'ManagedInstanceName' \
    --name 'allowPolybaseExport' --value '1'
```

To disable the server configuration option "allowPolybaseExport":

```azurecli-interactive
# Disable server-configuration-option with name "allowPolybaseExport"
az sql mi server-configuration-option set --resource-group 'resource_group_name' --managed-instance-name 'ManagedInstanceName' \
    --name 'allowPolybaseExport' --value '0'
```

To get the current value of the server configuration option "allowPolybaseExport":

```azurecli-interactive
# Get server-configuration-option with name "allowPolybaseExport"
az sql mi server-configuration-option show --resource-group 'resource_group_name' --managed-instance-name 'ManagedInstanceName' \
    --name 'allowPolybaseExport'
```
    
Azure CLI argument aliases:

| Short version | Aliases | 
|:--|:--|
| `-g` | `--resource-group` | 
| `--mi` | `--instance-name`  `--managed-instance`  `--managed-instance-name` |
| `-n` | `--name`  `--server-configuration-option-name` | 
| `--value` | `--server-configuration-option-value` | 
    
**API**

You can invoke a generic API command via Azure Cloud Shell to switch the `allowPolybaseExport` server configuration option to `1`. 

In order to enable CETAS on your SQL managed instance, adjust the following Azure PowerShell script variables to your subscription and SQL managed instance name and run it in your Azure Cloud Shell. 

> **Note**
> For the following Azure Cloud Shell steps regarding configuring or verifying CETAS, use the same PowerShell console throughout. Later scripts to verify the status depend on the context set by the original script.

```powershell
# Enter your Azure subscription ID
$SubscriptionID = "<YourSubscriptionIDHERE>"

# Enter your managed instance name - for example, "sqlmi1"
$ManagedInstanceName = "<YourManagedInstanceNameHere>"

# ===============================================================================
# INVOKING THE API CALL -- REST OF THE SCRIPT IS NOT USER CONFIGURABLE
# ===============================================================================
# Log in and select a subscription if needed.

if ((Get-AzContext ) -eq $null)
{
    echo "Logging to Azure subscription"
    Login-AzAccount
}
Select-AzSubscription -SubscriptionName $SubscriptionID

# Build the URI for the API call.
$resource_group_name = (Get-AzSqlInstance -InstanceName $ManagedInstanceName).ResourceGroupName
$uriFull = "https://management.azure.com/subscriptions/" + $SubscriptionID + "/resourceGroups/" + $resource_group_name+ "/providers/Microsoft.Sql/managedInstances/" + $ManagedInstanceName + "/serverConfigurationOptions/allowPolybaseExport" + "?api-version=2022-08-01-preview"

# Build the API request body.
$properties = @{serverConfigurationOptionValue = 1}
$bodyFull = @{properties = $properties}
$jsonBody = $bodyFull | ConvertTo-Json

# Get auth token and build the HTTP request header.
$azProfile = [Microsoft.Azure.Commands.Common.Authentication.Abstractions.AzureRmProfileProvider]::Instance.Profile
$currentAzureContext = Get-AzContext
$profileClient = New-Object Microsoft.Azure.Commands.ResourceManager.Common.RMProfileClient($azProfile)
$token = $profileClient.AcquireAccessToken($currentAzureContext.Tenant.TenantId)
$authToken = $token.AccessToken
$headers = @{}
$headers.Add("Authorization", "Bearer "+"$authToken")

# Invoke API call. API call creates an Asynchronous operation that will change the configuration setting. 
# In rare cases that your SQL MI is down when the async operation will run, the async operation may fail.
# You can check the status of the Async operation using the callback URL in the response header.
# Look for response header parameter: Azure-AsyncOperation.
Invoke-WebRequest -Method PUT -Headers $headers -Uri $uriFull -ContentType "application/json" -Body $jsonBody
```
    
> **Note**
> Setting the server configuration option via invoking the API is an asynchronous operation. It is expected that the asynchronous operation executes quickly and completes within seconds, but its execution can fail for various reasons, for example, if your SQL managed instance was down at the time of operation execution. It is therefore important to verify the outcome of the change to your configuration option. 

To check the asynchronous operation outcome of the API call, there are two methods:

> **Important**
> When executing the following scripts, use the same Azure Cloud Shell console where you ran the script to set the configuration option. This script depends on the context set by the original `Invoke-WebRequest` script.

- Use PowerShell to invoke HTTP GET toward the server configuration API and check if the configuration option contains the value you desired. The following PowerShell script shows how to invoke a GET request to check the server configuration option. Look for the response JSON and find the `serverConfigurationOptionValue` to make sure it corresponds to what you have set in previous step. Use the same PowerShell console where you ran the script to set the configuration option, because the script depends on the context set by the original script.

   ```powershell
   # You can query the configuration option directly to see if it contains the new changed value.
   # Get the configuration status using the call below. This will return JSON with 
   # serverConfigurationOptionValue variable value. 
   # It should match what you provided in your original request:
   Invoke-WebRequest -Method GET -Headers $headers -Uri $uriFull -ContentType "application/json" 
   ```

- Use PowerShell to invoke HTTP GET toward the callback URL for the asynchronous operation and read the response JSON looking for "status" variable and its value. When you invoke the API to perform server configuration change, the response header will contain a callback URL, which you can use to check the result and status of the asynchronous operation. The header value `Azure-AsyncOperation` contains the callback URL. 
 
   This is an example response header:

   ```cli
   [Azure-AsyncOperation, https://management.azure.com/subscriptions/abcdefgh-abcd-abcd-abcd-subscription/resourceGroups/<ResourceGroupName>/providers/Microsoft.Sql/locations/eastus/serverConfigurationOptionAzureAsyncOperation/abcdefgh-abcd-abcd-abcd-abcdef123456?api-version=2022-08-01-preview]
   ```

   The following PowerShell example uses the callback URL from the response header, beginning with `https://`:

   ```powershell
   # If you got the Azure-AsyncOperation URL from response header, 
   # use the below to query the operation for status:
   $AzAsyncOpURL = "https://management.azure.com/subscriptions/abcdefgh-abcd-abcd-abcd-subscription/resourceGroups/<ResourceGroupName>/providers/Microsoft.Sql/locations/eastus/serverConfigurationOptionAzureAsyncOperation/abcdefgh-abcd-abcd-abcd-abcdef123456?api-version=2022-08-01-preview"
   Invoke-WebRequest -Method GET -Headers $headers -Uri $AzAsyncOpURL -ContentType "application/json"
   ```

---

### Verify status of CETAS

At any time you can check the current status of the CETAS configuration option. 

Connect to your SQL managed instance. Run the following T-SQL and observe the `value` column of the response. Once the server configuration change is complete, the results of this query should match your desired setting.

   ```sql
   SELECT [name], [value] FROM sys.configurations WHERE name ='allow polybase export';
   ```
