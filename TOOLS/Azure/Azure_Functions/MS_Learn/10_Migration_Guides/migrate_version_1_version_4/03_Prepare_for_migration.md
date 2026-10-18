---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/migrate_version_1_version_4/03_Prepare_for_migration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-1-version-4"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# <a name="top"></a>Migrate apps from Azure Functions version 1.x to version 4.x - Prepare for migration

[← Choose your target .NET version](<02_Choose_your_target_NET_version.md>) · [Migrate your local project →](<04_Migrate_your_local_project.md>) · section 3/12 of [<a name="top"></a>Migrate apps from Azure Functions version 1.x to version 4.x](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/12)** - This article shows you how to migrate your existing function apps running on version 1.x of the Azure Functions runtime to be able to run on version 4.x of the runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-1-version-4](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-1-version-4); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you haven't already, identify the list of apps that need to be migrated in your current Azure subscription by using the [Azure PowerShell](#identify-function-apps-to-migrate).

Before you migrate an app to version 4.x of the Functions runtime, you should do the following tasks:

1. Review the list of [behavior changes after version 1.x](#behavior-changes-after-version-1x). Migrating from version 1.x to version 4.x also can affect bindings.
1. Complete the steps in [Migrate your local project](#migrate-your-local-project) to migrate your local project to version 4.x.
1. After migrating your project, fully test the app locally using version 4.x of the [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/_index.md>). 
1. Update your function app in Azure to the new version. If you need to minimize downtime, consider using a [staging slot](<../../08_Deployment_and_Integration/functions_deployment_slots/_index.md>) to test and verify your migrated app in Azure on the new runtime version. You can then deploy your app with the updated version settings to the production slot. For more information, see [Update using slots](#update-using-slots).
1. Publish your migrated project to the updated function app.

  When you use Visual Studio to publish a version 4.x project to an existing function app at a lower version, you're prompted to let Visual Studio update the function app to version 4.x during deployment. This update uses the same process defined in [Update without slots](#update-without-slots).
