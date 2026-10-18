---
id: "TOOLS/Databricks/MS_Learn/19_Apps/key_concepts/04_App_resources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/key-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Key concepts in Databricks Apps - App resources

[← System environment](<03_System_environment.md>) · [App state →](<05_App_state.md>) · section 4/6 of [Key concepts in Databricks Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn about key concepts in Databricks app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/key-concepts](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/key-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

App resources are Azure Databricks-native services that an app depends on, such as SQL warehouses, model serving endpoints, jobs, secrets, or volumes. You declare these dependencies in the `databricks.yml` manifest using the `resources` field. Azure Databricks supports the following resource types:

- SQL warehouse
- Job
- Model serving endpoint
- Genie Agent
- Secret
- Volume

To access Azure Databricks services that don’t yet have a supported resource type, use a Unity Catalog–managed secret to securely inject credentials. See [Secret management](<../../26_Security_compliance/secrets/_index.md>).

There are two stages to configuring app resources:

- **Declaration (development)** - Declare each required resource in the `databricks.yml` manifest. This defines which resources the app needs and what permissions it requires.
- **Configuration (deployment)** - During deployment, use the Databricks Apps UI to configure the declared resources with actual workspace-specific instances (for example, selecting a specific SQL warehouse).

This separation between declaration and configuration allows apps to be portable across environments. For example, you can deploy the same app code in a development workspace and link it to one SQL warehouse. In production, you can reuse the code and configure a different warehouse without making code changes. To support this, avoid hardcoding resource IDs or environment-specific values in your app.

Azure Databricks enforces least-privilege access. Apps must use existing resources and can't create new ones. During deployment, workspace admins review and approve the app’s requested access to resources. The app’s service principal receives the necessary permissions, and the app developer must have permission to grant them.

To learn more, see [Add resources to a Databricks app](<../resources.md>).

## App status

An app can have one of the following statuses: **Running**, **Stopped**, **Deploying**, or **Crashed**.

- **Running** - The app is active and accessible. Azure Databricks bills for the compute resources used while the app is running.
- **Stopped** - The app is not accessible and doesn't incur any costs. Azure Databricks preserves the app's configuration and environment, so you can restart it without reconfiguring.
- **Deploying** - The app is starting up. It's not yet accessible and doesn't incur any charges during this stage.
- **Crashed** - The app failed to start or stopped unexpectedly. It's inaccessible and doesn't incur charges. You can view logs to troubleshoot and restart the app once the issue is resolved.
