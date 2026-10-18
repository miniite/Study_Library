---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/05_Plan_migration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage your function app - Plan migration

[← Hosting plan type](<04_Hosting_plan_type.md>) · [Development limitations in the Azure portal →](<06_Development_limitations_in_the_Azu.md>) · section 5/7 of [Manage your function app](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn how to configure function app settings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can migrate a function app between a Consumption plan and a Premium plan on Windows. 

>**Tip**
>We recommend you run your Consumption plan app in a Flex Consumption plan instead of a Premium plan. For a Linux Consumption plan app, moving to the Flex Consumption plan is the only option. Because in-place plan migration to and from Flex Consumption isn't supported, you must create a new function app in the Flex Consumption plan. For more information, see [Migrate Consumption plan apps to the Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/migration/migrate-plan-consumption-to-flex), which walks you through creating a new Flex Consumption app with the same settings as your existing app.   

When migrating between plans, keep in mind the following considerations:

+ Direct migration to a Dedicated (App Service) plan isn't supported.
+ Migration isn't supported on Linux.
+ The source plan and the target plan must be in the same resource group and geographical region. For more information, see [Move an app to another App Service plan](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-plan-manage#move-an-app-to-another-app-service-plan).
+ The specific CLI commands depend on the direction of the migration.
+ Downtime in your function executions occurs as the function app is migrated between plans.
+ State and other app-specific content is maintained, because the same Azure Files share is used by the app both before and after migration.
+ In-place plan migration to or from the Flex Consumption plan isn't supported. You must create a new function app in the Flex Consumption plan.

You can migrate your plan using these tools:

**Azure portal**

You can use the [Azure portal](https://portal.azure.com) to switch to a different plan.

**Azure CLI**

You can use the Azure CLI commands to manually create a new plan, switch your app to use the new plan, and delete the original plan.

**Azure PowerShell**

You can use Azure PowerShell commands to manually create a new plan, switch your app to use the new plan, and delete the original plan.

---

Choose the direction of the migration for your app on Windows.

**Consumption-to-Premium**

1. In the Azure portal, navigate to your Consumption plan app, and in the left pane expand **App Service plan** and select **App Service plan**.

1. In the **App Service plan** page, select **Change plan** under **Current App Service plan**. 

1. In **Change App Service plan**, select **Premium** for **Plan type**, create a new Premium plan, and select **OK**.

For more information, see [Move an app to another App Service plan](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-plan-manage#move-an-app-to-another-app-service-plan).

**Premium-to-Consumption**

1. In the Azure portal, navigate to your Elastic Premium plan app, and in the left pane expand **App Service plan** and select **App Service plan**.

1. In the **App Service plan** page, select **Change plan** under **Current App Service plan**. 

1. In **Change App Service plan**, select **Consumption** under **Plan type**, create a new Consumption plan, and select **OK**.

For more information, see [Move an app to another App Service plan](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-plan-manage#move-an-app-to-another-app-service-plan).

**Consumption-to-Premium**

Use the following procedure to migrate from a Consumption plan to a Premium plan on Windows:

1. Run the [az functionapp create](https://learn.microsoft.com/en-us/cli/azure/functionapp/plan#az-functionapp-plan-create) command as follows to create a new App Service plan (Elastic Premium) in the same region and resource group as your existing function app:

    ```azurecli-interactive
    az functionapp plan create --name <NEW_PREMIUM_PLAN_NAME> --resource-group <MY_RESOURCE_GROUP> --location <REGION> --sku EP1
    ```

1. Run the [az functionapp update](https://learn.microsoft.com/en-us/cli/azure/functionapp#az-functionapp-update) command as follows to migrate the existing function app to the new Premium plan:

    ```azurecli-interactive
    az functionapp update --name <MY_APP_NAME> --resource-group <MY_RESOURCE_GROUP> --plan <NEW_PREMIUM_PLAN>
    ```

1. When you no longer need the Consumption plan originally used by the app, delete your original plan after confirming you've successfully migrated to the new one. Run the [az functionapp plan list](https://learn.microsoft.com/en-us/cli/azure/functionapp/plan#az-functionapp-plan-list) command as follows to get a list of all Consumption plans in your resource group:

    ```azurecli-interactive
    az functionapp plan list --resource-group <MY_RESOURCE_GROUP> --query "[?sku.family=='Y'].{PlanName:name,Sites:numberOfSites}" -o table
    ```

    You can safely delete the plan with zero sites, which is the one you migrated from.

1. Run the [az functionapp plan delete](https://learn.microsoft.com/en-us/cli/azure/functionapp/plan#az-functionapp-plan-delete) command as follows to delete the Consumption plan you migrated from.

    ```azurecli-interactive
    az functionapp plan delete --name <CONSUMPTION_PLAN_NAME> --resource-group <MY_RESOURCE_GROUP>
    ```

**Premium-to-Consumption**

Use the following procedure to migrate from a Premium plan to a Consumption plan on Windows:

1. Run the [az functionapp create](https://learn.microsoft.com/en-us/cli/azure/functionapp#az-functionapp-create) command as follows to create a new function app (Consumption) in the same region and resource group as your existing function app. This command also creates a new Consumption plan in which the function app runs:

    ```azurecli-interactive
    az functionapp create --resource-group <MY_RESOURCE_GROUP> --name <NEW_CONSUMPTION_APP_NAME> --consumption-plan-location <REGION> --runtime <LANGUAGE_RUNTIME> --functions-version 4 --storage-account <STORAGE_NAME>
    ```

1. Run the [az functionapp show](https://learn.microsoft.com/en-us/cli/azure/functionapp#az-functionapp-show) command as follows to get the name of the Consumption plan created with the new function app:

    ```azurecli-interactive
    az functionapp show --resource-group <MY_RESOURCE_GROUP> --name <NEW_CONSUMPTION_APP_NAME> --query "{appServicePlanId}" -o tsv
    ```

    The Consumption plan name is the final segment of the fully qualified resource ID that is returned.

1. Run the [az functionapp update](https://learn.microsoft.com/en-us/cli/azure/functionapp#az-functionapp-update) command as follows to migrate the existing function app to the new Consumption plan:

    ```azurecli-interactive
    az functionapp update --name <MY_APP_NAME> --resource-group <MY_RESOURCE_GROUP> --plan <NEW_CONSUMPTION_PLAN> --force
    ```

1. Run the [az functionapp delete](https://learn.microsoft.com/en-us/cli/azure/functionapp#az-functionapp-delete) command as follows to delete the function app you created in step 1, since you only need the plan that was created to run the existing function app:

    ```azurecli-interactive
    az functionapp delete --name <NEW_CONSUMPTION_APP_NAME> --resource-group <MY_RESOURCE_GROUP>
    ```

1. When you no longer need the Premium plan originally used by the app, delete your original plan after confirming you've successfully migrated to the new one. Until the Premium plan is deleted, you continue to be charged for it. Run the [az functionapp plan list](https://learn.microsoft.com/en-us/cli/azure/functionapp/plan#az-functionapp-plan-list) command as follows to get a list of all Premium plans in your resource group:

    ```azurecli-interactive
    az functionapp plan list --resource-group <MY_RESOURCE_GROUP> --query "[?sku.family=='EP'].{PlanName:name,Sites:numberOfSites}" -o table
    ```

1. Run the [az functionapp plan delete](https://learn.microsoft.com/en-us/cli/azure/functionapp/plan#az-functionapp-plan-delete) command as follows to delete the Premium plan you migrated from:

    ```azurecli-interactive
    az functionapp plan delete --name <PREMIUM_PLAN> --resource-group <MY_RESOURCE_GROUP>
    ```

**Consumption-to-Premium**

Use the following procedure to migrate from a Consumption plan to a Premium plan on Windows:

1. Run the [New-AzFunctionAppPlan](https://learn.microsoft.com/en-us/powershell/module/az.functions/new-azfunctionappplan) command as follows to create a new App Service plan (Elastic Premium) in the same region and resource group as your existing function app:

    ```powershell-interactive
    New-AzFunctionAppPlan -Name <NEW_PREMIUM_PLAN_NAME> -ResourceGroupName <MY_RESOURCE_GROUP> -Location <REGION> -Sku EP1 -WorkerType Windows
    ```

1. Run the [Update-AzFunctionApp](https://learn.microsoft.com/en-us/powershell/module/az.functions/update-azfunctionapp) command as follows to migrate the existing function app to the new Premium plan:

    ```powershell-interactive
    Update-AzFunctionApp -Name <MY_APP_NAME> -ResourceGroupName <MY_RESOURCE_GROUP> -PlanName <NEW_PREMIUM_PLAN> -Force
    ```

1. When you no longer need the Consumption plan originally used by the app, you can run the [Remove-AzFunctionAppPlan](https://learn.microsoft.com/en-us/powershell/module/az.functions/remove-azfunctionappplan) command as follows to delete the Consumption plan you migrated from:

    ```powershell-interactive
    Remove-AzFunctionAppPlan -Name <CONSUMPTION_PLAN_NAME> -ResourceGroupName <MY_RESOURCE_GROUP> -Force
    ```

**Premium-to-Consumption**

Use the following procedure to migrate from a Premium plan to a Consumption plan on Windows:

1. Run the [New-AzFunctionApp](https://learn.microsoft.com/en-us/powershell/module/az.functions/new-azfunctionapp) command as follows to create a new function app (Consumption) in the same region and resource group as your existing function app. This command also creates a new Consumption plan in which the function app runs:

    ```powershell-interactive
    New-AzFunctionApp -Name <NEW_CONSUMPTION_APP_NAME> -StorageAccountName <STORAGE_NAME> -Location <REGION> -ResourceGroupName <MY_RESOURCE_GROUP> -Runtime <LANGUAGE_RUNTIME> -RuntimeVersion <LANGUAGE_VERSION> -FunctionsVersion 4 -OSType Windows
    ```

1. Run the [Get-AzFunctionApp](https://learn.microsoft.com/en-us/powershell/module/az.functions/get-azfunctionapp) command as follows to get the name of the Consumption plan created with the new function app:

    ```powershell-interactive
    Get-AzFunctionApp -ResourceGroupName <MY_RESOURCE_GROUP> -Name <NEW_CONSUMPTION_APP_NAME> | Select-Object -Property AppServicePlan | Format-List
    ```

1. Run the [Update-AzFunctionApp](https://learn.microsoft.com/en-us/powershell/module/az.functions/update-azfunctionapp) command as follows to migrate the existing function app to the new Consumption plan:

    ```powershell-interactive
    Update-AzFunctionApp -Name <MY_APP_NAME> -ResourceGroupName <MY_RESOURCE_GROUP> -PlanName <NEW_CONSUMPTION_PLAN> -Force
    ```

1. When you no longer need the Consumption plan originally used by the app, you can run the [Remove-AzFunctionAppPlan](https://learn.microsoft.com/en-us/powershell/module/az.functions/remove-azfunctionappplan) command as follows to delete the Consumption plan you migrated from:

    ```powershell-interactive
    Remove-AzFunctionAppPlan -Name <CONSUMPTION_PLAN_NAME> -ResourceGroupName <MY_RESOURCE_GROUP> -Force
    ```

---
