---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/functions_zone_redundancy/02_Enable_zone_redundancy_on_an_exist"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-zone-redundancy"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure zone redundancy for Azure Functions - Enable zone redundancy on an existing plan

[← View regions that support availability zones + Create a zone-redundant function app](<01_View_regions_that_support_availabi.md>) · [Next steps →](<03_Next_steps.md>) · section 2/3 of [Configure zone redundancy for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to configure zone redundancy for Azure Functions, create zone-redundant Function Apps, and migrate existing function apps to use multiple availability zones.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-zone-redundancy](https://learn.microsoft.com/en-us/azure/azure-functions/functions-zone-redundancy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Changing the zone redundancy of your app requires a restart, which causes downtime in your app. Before updating your Flex Consumption plan to be zone-redundant, update the default host storage account to also be zone redundant. 

>**Tip**
>If you use a separate storage account for the app's deployment container, update it to be zone redundant as well.

Use these steps to prepare your storage accounts for the change:

1. Review [Storage Considerations](https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations).
1. Create or identify a zone-redundant storage account to be the default host storage account for the app.
1. Update the storage-related application settings of the app, like `AzureWebJobsStorage`, to reference the zone-redundant storage account. See [Work with application settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings#use-application-settings).
1. Update the deployment storage account for the app, which can be the same or different as the storage account associated with the app. See [Configure deployment settings](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to#configure-deployment-settings).

After you update the storage accounts used by your app, update the Flex Consumption plan to be zone-redundant.

**Azure portal**

1. In the Azure portal, search for and select the function app to update.

1. Under **Settings**, select **Scale and Concurrency**.

1. On the **Zone redundancy** tab, check **Add zone redundancy** to enable the feature. If already checked, you can uncheck this box to disable the feature.

1. Select **Save** to commit your changes and restart the app.

![Screenshot of the Scale and Concurrency tab of a Flex Consumption function app.](<../../_media/azure_functions_flex_update_az_35ce94.png>)

**Azure CLI**

Update the app by using the `--zone-redundant` parameter of the [az functionapp plan update](https://learn.microsoft.com/en-us/cli/azure/functionapp/plan#az-functionapp-plan-update) command. Use a value of `true` to enable zone redundancy and `false` to disable the feature. This example enables zone redundancy for an existing app in a Flex Consumption plan:

```azurecli
PLAN_RESOURCE_ID=$(az functionapp show --resource-group <RESOURCE_GROUP> --name <APP_NAME> --query "properties.serverFarmId"  -o tsv) 

az functionapp plan update --ids $PLAN_RESOURCE_ID --set zoneRedundant=true
```

In this example, replace `<RESOURCE_GROUP>` and `<APP_NAME>` with the names of your resource group and app, respectively.

**Bicep**

You can use this Bicep file to add the `zoneRedundant` property set to `true` in an existing plan definition:

```bicep
resource existingServerFarm 'Microsoft.Web/serverfarms@2024-04-01' existing = {
  name: '<YOUR_PLAN_NAME>'
  scope: resourceGroup()
}

resource updatedServerFarm 'Microsoft.Web/serverfarms@2024-04-01' = {
  name: existingServerFarm.name
  location: '<YOUR_REGION_NAME>'
  kind: 'functionapp'
  sku: {
    tier: 'FlexConsumption'
    name: 'FC1'
  }
  properties: {
    reserved: true
    zoneRedundant: true  // Enables zone redundancy
  }
}
```

In this file, replace `<YOUR_PLAN_NAME>` and `<YOUR_REGION_NAME>` with the name of your plan and region, respectively. To learn how to deploy a Bicep file, see [Deploy your template](https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code#deploy-your-template).

**ARM template**

You can use this ARM template fragment to set the `zoneRedundant` property to `true` in an existing plan definition:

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

In this template, replace `<YOUR_PLAN_NAME>` and `<YOUR_REGION_NAME>` with the name of your plan and region, respectively. To learn how to deploy an ARM template, see [Deploy your template](https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code#deploy-your-template).

---

Keep these important considerations in mind before you enable zone redundancy in your Premium plan hosted app:

+ The `zoneRedundant` property of an Elastic Premium plan is mutable, so you can toggle availability zone support without creating a new plan. 

+ Unlike in a Dedicated (App Service) plan, an Elastic Premium capacity behavior (`sku.capacity`) for each app is derived from app-level settings not just the plan setting.

+ To enable zone redundancy, you must update settings at both the plan level and the app level:

   | Level | Property | Required value | Notes |
   | --- | --- | --- | --- |
   | Plan | `zoneRedundant` | `true` | Enables availability zone distribution |
   | Plan | `sku.capacity` | `2` or higher | Sets the intended minimum instance count |
   | App (each) | `minimumElasticInstanceCount` | `2` or higher | The control plane sets plan `sku.capacity` to the **highest** value across all apps. Setting `sku.capacity` alone doesn't enforce a minimum, so you must also set this app-level property. |

+ You can't currently configure availability zone redundancy on existing Elastic Premium plans from the portal.

To enable availability zone redundancy in your Premium plan app:

**Azure portal**

Not currently supported, choose another tab.

**Azure CLI**

Follow these steps to enable zone redundancy on an existing Elastic Premium plan:

1. Enable zone redundancy on the plan:

    ```azurecli
    az appservice plan update \
      --resource-group <RESOURCE_GROUP> \
      --name <PLAN_NAME> \
      --set zoneRedundant=true sku.capacity=2
    ```

    > **Note**
    > The `sku.capacity=2` parameter in this command sets the intended minimum, but the system doesn't enforce it until you complete step 2.

1. Update always-ready instances to at least 2 for each function app that needs to be zone redundant in the plan:

    ```azurecli
    az functionapp update \
      --resource-group <RESOURCE_GROUP> \
      --name <APP_NAME> \
      --set siteConfig.minimumElasticInstanceCount=2
    ```

    The plan's actual `sku.capacity` updates to reflect the highest `minimumElasticInstanceCount` across all apps.

To disable zone redundancy on an existing plan:

```azurecli
az appservice plan update \
  --resource-group <RESOURCE_GROUP> \
  --name <PLAN_NAME> \
  --set zoneRedundant=false
```

After disabling zone redundancy, you can optionally reduce `minimumElasticInstanceCount` back to 1 on your function apps if desired.

**Bicep template**

You can update an existing Elastic Premium plan to be zone-redundant by using Bicep templates. The following example shows how to enable zone redundancy:

```bicep
resource EPFuncPlan 'Microsoft.Web/serverfarms@2024-04-01' existing = {
  name: '<YOUR_PLAN_NAME>'
}

resource EPFuncPlanUpdate 'Microsoft.Web/serverfarms@2024-04-01' = {
  name: EPFuncPlan.name
  location: EPFuncPlan.location
  sku: {
    name: 'EP1'
    tier: 'ElasticPremium'
    size: 'EP1'
    family: 'EP'
    capacity: 2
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

resource FunctionApp 'Microsoft.Web/sites@2024-04-01' = {
  name: '<YOUR_APP_NAME>'
  location: EPFuncPlan.location
  kind: 'functionapp'
  properties: {
    serverFarmId: EPFuncPlan.id
    siteConfig: {
      minimumElasticInstanceCount: 2
    }
  }
}
```

> **Note**
> Remember to update the `minimumElasticInstanceCount` property to at least 2 on all function apps in the plan to ensure zone redundancy requirements are met.

**ARM template**

You can update an existing Elastic Premium plan to be zone-redundant by using ARM templates. The following example shows how to enable zone redundancy:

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
        "capacity": 2
      },
      ...
      "properties": {
        ...
        "zoneRedundant": true
      }
    },
    {
      "type": "Microsoft.Web/sites",
      "apiVersion": "2024-04-01",
      "name": "<YOUR_APP_NAME>",
      "location": "<YOUR_REGION_NAME>",
      "kind": "functionapp",
      "properties": {
        "serverFarmId": "[resourceId('Microsoft.Web/serverfarms', '<YOUR_PLAN_NAME>')]",
        "siteConfig": {
          "minimumElasticInstanceCount": 2
        }
      },
      "dependsOn": [
        "[resourceId('Microsoft.Web/serverfarms', '<YOUR_PLAN_NAME>')]"
      ]
    }
  ]
}
```

> **Note**
> Remember to update the `minimumElasticInstanceCount` property to at least 2 on all function apps in the plan to ensure zone redundancy requirements are met.

---

### Verify instance zone placement

After you enable zone redundancy, you can confirm that your function app instances are distributed across availability zones by using either the Azure portal or Azure CLI.

**Azure portal**

In the Azure portal, go to your function app. Under **Settings**, select **Instances**. The **Instances** page shows each running instance and the availability zone it's placed in.

**Azure CLI**

Use the following commands to query instance zone placement:

```azurecli-interactive
RESOURCE_ID=$(az functionapp show \
  --resource-group <RESOURCE_GROUP> \
  --name <APP_NAME> \
  --query id -o tsv)

az rest \
  --method get \
  --url "${RESOURCE_ID}/instances?api-version=2024-04-01" \
  --query "value[].{machineName:properties.machineName, physicalZone:properties.physicalZone}" \
  -o table
```

In this example, replace `<RESOURCE_GROUP>` and `<APP_NAME>` with the names of your resource group and function app, respectively.

Example output:

```output
MachineName     PhysicalZone
--------------  --------------
pl1sdlwk0002Q7  westus3-az3
pl0sdlwk0002HP  westus3-az1
```

In the output:
- `machineName` is the internal name of the worker instance.
- `physicalZone` shows the actual availability zone the instance is placed in (format: `{region}-az{N}`).
- For a zone-redundant plan with two or more instances, you see instances distributed across different zones.

---

### Troubleshooting

If zone redundancy isn't working as expected after following these steps, check the following items:

- Verify the region supports availability zones for your plan type. See [Reliability in Azure Functions - Requirements](https://learn.microsoft.com/en-us/azure/reliability/reliability-functions#requirements).

- Ensure your storage account uses a zone-redundant SKU (ZRS or GZRS).

- Confirm that `minimumElasticInstanceCount` is set to at least 2 on each app.

- For issues related to scale units and SKU requirements, review the [Common Issues and Solutions](https://techcommunity.microsoft.com/blog/appsonazureblog/deep-dive-on-availability-zones-in-azure-app-service/4433526) section in the deep dive blog post on Availability Zones in Azure App Service.
