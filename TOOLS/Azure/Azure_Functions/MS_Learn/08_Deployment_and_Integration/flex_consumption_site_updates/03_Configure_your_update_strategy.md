---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/flex_consumption_site_updates/03_Configure_your_update_strategy"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-site-updates"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Site update strategies in Flex Consumption - Configure your update strategy

[← Update strategy behaviors](<02_Update_strategy_behaviors.md>) · [Monitoring site updates →](<04_Monitoring_site_updates.md>) · section 3/5 of [Site update strategies in Flex Consumption](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to configure zero downtime deployments and choose the right site update strategy for your Flex Consumption app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-site-updates](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-site-updates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can set the update strategy for your app using the `SiteUpdateStrategy` site setting, which is a child of `functionAppConfig`. By default, `SiteUpdateStrategy.type` is set to `Recreate`. You can configure this setting by using Azure CLI 2.87.0 or later, Bicep, or ARM templates with API version `2023-12-01` or later.

**Azure CLI**

To enable rolling updates, use the [az functionapp update-strategy config set](https://learn.microsoft.com/en-us/cli/azure/functionapp/update-strategy/config#az-functionapp-update-strategy-config-set) command:

```azurecli
az functionapp update-strategy config set \
  --name MyFunctionApp \
  --resource-group MyResourceGroup \
  --type RollingUpdate
```

**Bicep**

```bicep
functionAppConfig: {
  ...
  siteUpdateStrategy: {
    type: 'RollingUpdate'
  }
  ...
}
```

**ARM Template**

```json
"functionAppConfig": {
  ...
  "siteUpdateStrategy": {
    "type": "RollingUpdate"
  }
  ...
}
```

---
