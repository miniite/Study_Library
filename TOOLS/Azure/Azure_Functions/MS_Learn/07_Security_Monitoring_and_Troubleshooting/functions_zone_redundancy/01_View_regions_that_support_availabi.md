---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/functions_zone_redundancy/01_View_regions_that_support_availabi"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-zone-redundancy"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure zone redundancy for Azure Functions - View regions that support availability zones + Create a zone-redundant function app

[← overview](<_index.md>) · [Enable zone redundancy on an existing plan →](<02_Enable_zone_redundancy_on_an_exist.md>) · section 1/3 of [Configure zone redundancy for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to configure zone redundancy for Azure Functions, create zone-redundant Function Apps, and migrate existing function apps to use multiple availability zones.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-zone-redundancy](https://learn.microsoft.com/en-us/azure/azure-functions/functions-zone-redundancy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## View regions that support availability zones

You can deploy zone-redundant apps to a Flex Consumption plan only in specific regions. To see the current list of supported regions, use Azure CLI:

1. If you didn't already, install Azure CLI and sign in to Azure.

    ```azurecli
    az login
    ```

1. Use the [`az functionapp list-flexconsumption-locations`](https://learn.microsoft.com/en-us/cli/azure/functionapp#az-functionapp-list-flexconsumption-locations) command with the `--zone-redundant=true` argument. This command returns a list of regions that currently support zone-redundant Flex Consumption plans:

    ```azurecli-interactive
    az functionapp list-flexconsumption-locations --zone-redundant=true --query "sort_by(@, &name)[].{Region:name}" -o table
    ```

Follow these steps to create a zone-redundant Flex Consumption plan when you create your app.

**Azure portal**

1. To create a function app in a zone-redundant plan, you must have an existing [zone-redundant storage account](https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations#storage-account-requirements). If you don't already have a zone-redundant storage account, create one before you proceed.

1. In the Azure portal, go to **Create Function App**. For more information about creating a function app in the portal, see [Create a function app](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-function-app-portal#create-a-function-app).

1. Select **Flex Consumption** and then select the **Select** button.

1. On the **Create Function App (Flex Consumption)** page, on the **Basics** tab, enter the settings for your function app. Pay special attention to the settings in the following table (also highlighted in the following screenshot), which have specific requirements for zone redundancy.

    |Setting|Suggested value|Notes for zone redundancy|
    |-------|---------------|-------------------------|
    |**Region**|Your preferred supported region|The region in which your Flex Consumption plan is created. For a list of regions that support zone redundancy for Azure Functions Premium plans, see [Reliability in Azure Functions - Resilience to availability zone failures - Requirements](https://learn.microsoft.com/en-us/azure/reliability/reliability-functions#requirements).|
    |**Zone redundancy**|Enabled|This setting specifies whether your app is zone redundant. You can only select `Enabled` when you've chosen a region that supports zone redundancy.|

    ![Screenshot of the Basics tab of the Flex Consumption function app create page.](<../../_media/azure_functions_flex_basics_az_4c4782.png>)

1. On the **Storage** tab, select the zone-redundant storage account for your function app. Pay special attention to the setting in the following table, which has specific requirements for zone redundancy.

    |Setting|Suggested value|Notes for zone redundancy|
    |-------|---------------|-------------------------|
    |**Storage account**|A [zone-redundant storage account](https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations#storage-account-requirements)|As described in the [reliability guide for Azure Functions](https://learn.microsoft.com/en-us/azure/reliability/reliability-functions?pivots=flex-consumption#resilience-to-availability-zone-failures), use a zone-redundant storage account for your zone-redundant function app.|
  
1. For the rest of the function app creation process, create your function app as normal. There are no settings in the rest of the creation process that affect zone redundancy.

**Azure CLI**

1. When creating the storage account for the function app, choose a zone redundant SKU, such as `Standard_ZRS`. For example:

    ```azurecli
    az storage account create \
      --name <STORAGE_NAME> \
      --location <REGION> \
      --resource-group <RESOURCE_GROUP> \
      --sku Standard_ZRS \
      --allow-blob-public-access false
    ```

1. When creating the Flex Consumption plan and app, add the `--zone-redundant true` parameter:

    ```azurecli
    az functionapp create \
      --resource-group <RESOURCE_GROUP> \
      --name <APP_NAME> \
      --storage-account <STORAGE_NAME> \
      --flexconsumption-location <REGION> \
      --runtime <RUNTIME> \
      --runtime-version <RUNTIME_VERSION> \
      --zone-redundant true 
    ```

**Bicep**

You can use a [Bicep file](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/quickstart-create-bicep-use-visual-studio-code) to deploy to a zone-redundant Flex Consumption plan. To learn how to deploy function apps to a Flex Consumption, see [Automate resource deployment in Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code).

The only property to be aware of while creating a zone-redundant hosting plan is the `zoneRedundant` property. Set the `zoneRedundant` property to `true`.

The following Bicep template snippet is for a zone-redundant, Flex Consumption plan. It shows the `zoneRedundant` field specification.

```bicep
resource flexFuncPlan 'Microsoft.Web/serverfarms@2024-04-01' = {
  name: <YOUR_PLAN_NAME>
  location: <YOUR_REGION_NAME>
  kind: 'functionapp'
  sku: {
    tier: 'FlexConsumption'
    name: 'FC1'
  }
  properties: {
    reserved: true
    zoneRedundant: true
  }
}
```

To learn more about these templates, see [Automate resource deployment in Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code).

**ARM template**

You can use an [ARM template](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/quickstart-create-templates-use-visual-studio-code) to deploy to a zone-redundant Flex Consumption plan. To learn how to deploy function apps to a Flex Consumption plan, see [Automate resource deployment in Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code).

The only property to be aware of while creating a zone-redundant hosting plan is the `zoneRedundant` property. Set the `zoneRedundant` property to `true`.

The following ARM template snippet is for a zone-redundant, Flex Consumption plan. It shows the `zoneRedundant` field specification.

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "resources": [
    {
      "type": "Microsoft.Web/serverfarms",
      "apiVersion": "2024-04-01",
      "name": "<YOUR_PLAN_NAME>",
      "location": "<YOUR_REGION_NAME>",
      "kind": "functionapp",
      "sku": {
        "tier": "FlexConsumption",
        "name": "FC1"
      },
      "properties": {
        "reserved": true,
        "zoneRedundant": true
      }
    }
  ]
}
```

To learn more about these templates, see [Automate resource deployment in Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code).

---

After you create and deploy the zone-redundant plan, the Flex Consumption function app hosted on your new plan is considered zone-redundant.

Follow these steps to create a zone-redundant Premium plan and app.

**Azure portal**

1. In the Azure portal, go to **Create Function App**. For more information about creating a function app in the portal, see [Create a function app](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-function-app-portal#create-a-function-app).

1. Select **Functions Premium** and then select **Select**.

1. On **Create Function App (Functions Premium)**, on the **Basics** tab, enter the settings for your function app. Pay special attention to the settings in the following table (also highlighted in the following screenshot), which have specific requirements for zone redundancy.

    |Setting|Suggested value|Notes for zone redundancy|
    |-------|---------------|-------------------------|
    |**Region**|Your preferred supported region|The region in which you create your Elastic Premium plan. Pick a region that supports availability zones. For a list of regions that support zone redundancy for Azure Functions Premium plans, see [Reliability in Azure Functions - Resilience to availability zone failures - Requirements](https://learn.microsoft.com/en-us/azure/reliability/reliability-functions#requirements).|
    |**Pricing plan**|One of the Elastic Premium plans. For more information, see [Available instance SKUs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan#available-instance-skus).|This article describes how to create a zone redundant app in a Premium plan. Zone redundancy isn't currently available in Consumption plans. For information on zone redundancy on App Service plans, see [Configure availability zones for App Service](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/how-to-zone-redundancy).|
    |**Zone redundancy**|Enabled|This setting specifies whether your app is zone redundant. You can't select `Enabled` unless you choose a region that supports zone redundancy, as described previously.|

    ![Screenshot of the Basics tab of the function app create page.](<../../_media/azure_functions_ep_basics_az_ef532e.png>)

1. On the **Storage** tab, enter the settings for your function app storage account. Pay special attention to the setting in the following table, which has specific requirements for zone redundancy.

    |Setting|Suggested value|Notes for zone redundancy|
    |-------|---------------|-------------------------|
    |**Storage account**|A [zone-redundant storage account](https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations#storage-account-requirements)|As described in the [reliability guide for Azure Functions](https://learn.microsoft.com/en-us/azure/reliability/reliability-functions?pivots=premium#resilience-to-availability-zone-failures), use a zone-redundant storage account for your zone-redundant function app.|
  
1. For the rest of the function app creation process, create your function app as normal. There are no settings in the rest of the creation process that affect zone redundancy.

**Azure CLI**

1. When creating the storage account for the function app, choose a zone redundant SKU, such as `Standard_ZRS`. For example:

    ```azurecli
    az storage account create \
      --name <STORAGE_NAME> \
      --location <REGION> \
      --resource-group <RESOURCE_GROUP> \
      --sku Standard_ZRS \
      --allow-blob-public-access false
    ```

1. When creating the Premium plan, add the `--zone-redundant true` parameter:

    ```azurecli
    az functionapp plan create \
      --resource-group <RESOURCE_GROUP> \
      --name <PLAN_NAME> \
      --location <REGION> \
      --sku EP1 \
      --zone-redundant true
    ```

1. Create the function app and associate it with the zone-redundant Premium plan:

    ```azurecli
    az functionapp create \
      --resource-group <RESOURCE_GROUP> \
      --name <APP_NAME> \
      --storage-account <STORAGE_NAME> \
      --plan <PLAN_NAME> \
      --runtime <RUNTIME> \
      --runtime-version <RUNTIME_VERSION>
    ```

**Bicep template**

You can use a [Bicep file](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/quickstart-create-bicep-use-visual-studio-code) to deploy to a zone-redundant Premium plan. To learn how to deploy function apps to a Premium plan, see [Automate resource deployment in Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code).

The only properties to be aware of while creating a zone-redundant hosting plan are the `zoneRedundant` property and the plan's instance count (`capacity`) fields. Set the `zoneRedundant` property to `true` and set the `capacity` property based on the workload requirement, but not less than `3`. Choosing the right capacity varies based on several factors and high availability and fault tolerance strategies. A good rule of thumb is to specify sufficient instances for the application to ensure that losing one zone instance leaves sufficient capacity to handle expected load.

> **Important**
> Azure Functions apps hosted on an Elastic Premium, zone-redundant plan must have a minimum [always ready instance](https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan#always-ready-instances) count of 2. This minimum ensures that a zone-redundant function app always has enough instances to satisfy at least one worker per zone.

The following snippet is a Bicep template for a zone-redundant, Premium plan. It shows the `zoneRedundant` field and the `capacity` specification.

```bicep
resource EPFuncPlan 'Microsoft.Web/serverfarms@2024-04-01' = {
    name: '<YOUR_PLAN_NAME>'
    location: '<YOUR_REGION_NAME>'
    sku: {
        name: 'EP1'
        tier: 'ElasticPremium'
        size: 'EP1'
        family: 'EP'
        capacity: 3
    }
    kind: 'elastic'
    properties: {
        perSiteScaling: false
        elasticScaleEnabled: true
        maximumElasticWorkerCount: 20
        isSpot: false
        reserved: false
        isXenon: false
        hyperV: false
        targetWorkerCount: 0
        targetWorkerSizeId: 0
        zoneRedundant: true
    }
}
```

To learn more about these templates, see [Automate resource deployment in Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code).

**ARM template**

You can use an [ARM template](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/quickstart-create-templates-use-visual-studio-code) to deploy to a zone-redundant Premium plan. To learn how to deploy function apps to a Premium plan, see [Automate resource deployment in Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code).

The only properties to be aware of while creating a zone-redundant hosting plan are the `zoneRedundant` property and the plan's instance count (`capacity`) fields. Set the `zoneRedundant` property to `true` and set the `capacity` property based on the workload requirement, but not less than `3`. Choosing the right capacity varies based on several factors and high availability and fault tolerance strategies. A good rule of thumb is to specify sufficient instances for the application to ensure that losing one zone instance leaves sufficient capacity to handle expected load.

> **Important**
> Azure Functions apps hosted on an Elastic Premium, zone-redundant plan must have a minimum [always ready instance](https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan#always-ready-instances) count of 2. This minimum ensures that a zone-redundant function app always has enough instances to satisfy at least one worker per zone.

The following snippet is an ARM template for a zone-redundant, Premium plan. It shows the `zoneRedundant` field and the `capacity` specification.

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "resources": [
    {
        "type": "Microsoft.Web/serverfarms",
        "apiVersion": "2024-04-01",
        "name": "<YOUR_PLAN_NAME>",
        "location": "<YOUR_REGION_NAME>",
        "sku": {
            "name": "EP1",
            "tier": "ElasticPremium",
            "size": "EP1",
            "family": "EP", 
            "capacity": 3
        },
        "kind": "elastic",
        "properties": {
            "perSiteScaling": false,
            "elasticScaleEnabled": true,
            "maximumElasticWorkerCount": 20,
            "isSpot": false,
            "reserved": false,
            "isXenon": false,
            "hyperV": false,
            "targetWorkerCount": 0,
            "targetWorkerSizeId": 0, 
            "zoneRedundant": true
        }
    }
  ]
}
```

To learn more about these templates, see [Automate resource deployment in Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code).

---

After you create and deploy the zone-redundant plan, any function app you host on your new plan is considered zone-redundant.
