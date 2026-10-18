---
id: "TOOLS/Databricks/MS_Learn/19_Apps/key_concepts/06_App_authorization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/key-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Key concepts in Databricks Apps - App authorization

[← App state](<05_App_state.md>) · [overview ↑](<_index.md>) · section 6/6 of [Key concepts in Databricks Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn about key concepts in Databricks app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/key-concepts](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/key-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Apps uses OAuth 2.0 for authentication and access control. Each app has two complementary identities that determine how it authenticates and authorizes access to Azure Databricks resources: **app authorization** and **user authorization**.

- **App authorization** - Azure Databricks automatically creates a service principal for each app. This service principal acts as the app’s identity and is granted permissions by the app developer. All users of the app share this identity and have access to the same set of permissions. This model is useful for operations that don't depend on the individual user’s context, such as logging or system-level actions.
- **User authorization** - This model uses the app user’s identity to authenticate and authorize access. Users must belong to the Azure Databricks account where the app is deployed. After signing in through single sign-on (SSO), the app can use the user's credentials to access governed resources like a SQL warehouse. This allows the app to respect the fine-grained permissions managed by Unity Catalog without granting those permissions to the app’s service principal.

Apps request specific OAuth scopes in their manifest to control which APIs and resources they can access. This flexible model supports enterprise-grade security and enables fine-grained access control.

For more information, see [Configure authorization in a Databricks app](<../auth/_index.md>).

## App users

After deployment, app developers can share an app with users or groups by granting the `CAN_USE` or `CAN_MANAGE` permission on the app instance. Users don’t need to belong to the same workspace, but they must be part of the same Azure Databricks account. To share with external users, first sync them into the account using your identity provider. For more information, see [Sync users and groups from Microsoft Entra ID using SCIM](<../../25_Administration/scim.md>).

You can also distribute the same app across development, staging, and production environments using CI/CD pipelines and infrastructure as code. The centralized Apps UI helps users discover and launch apps that they’re authorized to use.
