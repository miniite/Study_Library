---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/migrate_dotnet_to_isolated_model/11_Update_your_function_app_in_Azure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate C# apps from the in-process model to the isolated worker model - Update your function app in Azure

[← Migrate your local project - HTTP trigger migration example](<10_Migrate_your_local_project_HTTP_tr.md>) · [overview ↑](<_index.md>) · section 11/11 of [Migrate C# apps from the in-process model to the isolated worker model](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/11)** - Learn how to migrate your existing C# function apps running on .NET in the in-process model to the isolated worker model.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you migrate your local project, update your function app configuration and deploy the migrated code to complete the move to the isolated worker model.

### Before you publish your migrated project

Before you publish your updated code project, plan to complete these two changes together:

- Change the `FUNCTIONS_WORKER_RUNTIME` application setting to `dotnet-isolated`.
- Publish the migrated isolated worker project to your function app.

Each change restarts the app. After you complete the first change, the deployed code and configured runtime don't match, which causes a [runtime/payload mismatch error (`AZFD0013`)](https://learn.microsoft.com/en-us/azure/azure-functions/errors-diagnostics/diagnostic-events/azfd0013) until you complete the second change.

When feasible, use a [staging slot](<../../08_Deployment_and_Integration/functions_deployment_slots/_index.md>) during the migration. A staging slot gives you these benefits:

- Keeps the temporary error state resulting from the code and runtime mismatch out of production.
- Lets you test the migrated code and configuration before you swap them into production.

You might see errors in the staging slot logs while completing the two changes. Before you swap the slot, confirm that the errors have stopped and that the app works as expected.

### Update your function app by using slots

Use the following steps to update your function app to the isolated worker model by using a staging slot:

1. [Create a deployment slot](<../../08_Deployment_and_Integration/functions_deployment_slots/05_Add_a_slot.md#add-a-slot>) if you haven't already. You might also want to familiarize yourself with the slot swap process and ensure that you can make updates to the existing application with minimal disruption.

1. Change the configuration of the staging (nonproduction) slot to use the isolated worker model by setting the `FUNCTIONS_WORKER_RUNTIME` application setting to `dotnet-isolated`. Don't mark `FUNCTIONS_WORKER_RUNTIME` as a *slot setting*.

    If you're also targeting a different version of .NET as part of your update, change the stack configuration. To do so, see [Update the stack configuration](<../update_language_versions/02_Update_the_stack_configuration.md#update-the-stack-configuration>). You can use the same instructions for any future .NET version updates you make.

    If you have any automated infrastructure provisioning such as a CI/CD pipeline, ensure that the automations are also updated to keep `FUNCTIONS_WORKER_RUNTIME` set to `dotnet-isolated` and to target the correct .NET version.

1. Publish your migrated project to the staging (nonproduction) slot of your function app.

    If you use Visual Studio to publish an isolated worker model project to an existing app or slot that uses the in-process model, it can also complete the previous step for you at the same time. If you didn't complete the previous step, Visual Studio prompts you to update the function app during deployment. Visual Studio presents this update as a single operation, but these updates are still two separate operations. You might still see errors in your logs from the staging (nonproduction) slot during the interim state.

1. Confirm that your application is working as expected within the staging (nonproduction) slot.

1. Perform a [slot swap operation](<../../08_Deployment_and_Integration/functions_deployment_slots/06_Swap_slots.md#swap-slots>) to apply the changes you made in your staging (nonproduction) slot to the production slot. A slot swap happens as a single update, which avoids introducing the interim error state in your production environment.

1. Confirm that your application is working as expected within the production slot.

Once you complete these steps, the migration is complete, and your app runs on the isolated model. Congratulations! Repeat the steps from this guide as necessary for [any other apps that need migration](#identify-function-apps-to-migrate).

## Next step

> [!div class="nextstepaction"]
> [Learn more about running C# Azure Functions in the isolated worker model][isolated-guide]

[isolated-guide]: ./dotnet-isolated-process-guide.md
[.NET Upgrade Assistant]: /dotnet/core/porting/upgrade-assistant-overview
[ASP.NET Core integration]: ./dotnet-isolated-process-guide.md#aspnet-core-integration

[HttpRequestData]: /dotnet/api/microsoft.azure.functions.worker.http.httprequestdata?view=azure-dotnet&preserve-view=true 
[HttpResponseData]: /dotnet/api/microsoft.azure.functions.worker.http.httpresponsedata?view=azure-dotnet&preserve-view=true
