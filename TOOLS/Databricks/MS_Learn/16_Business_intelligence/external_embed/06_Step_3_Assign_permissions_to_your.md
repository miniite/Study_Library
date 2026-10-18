---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/external_embed/06_Step_3_Assign_permissions_to_your"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is embedding for external users? - Step 3: Assign permissions to your service principal

[← Step 1: Create a service principal](<05_Step_1_Create_a_service_principal.md>) · [Step 4: Use the example app to authenticate and generate tokens →](<07_Step_4_Use_the_example_app_to_auth.md>) · section 6/10 of [What is embedding for external users?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - Learn how to implement embedding for external users to control access and manage permissions for embedded dashboards from an external application.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed](https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The service principal you created acts as the identity that provides dashboard access through your application. Its permissions apply only if the dashboard is *not* published with shared data permissions. If shared data permissions are used, the publisher’s credentials access data. For more details and recommendations, see [Embedding authentication approaches](<../embedding.md#embed-auth-approach>).

1. Click **Dashboards** in the workspace sidebar to open the dashboard listing page.
2. Click the name of the dashboard you want to embed. The published dashboard opens.
3. Click **Share**.
4. Use the text entry field in the **Sharing** dialog to find your service principal and then click on it. Set the permission level to **CAN RUN**. Then, click **Add**.
5. Record the **dashboard ID**. You can find the dashboard ID in the dashboard's URL (e.g., `https://<your-workspace-url>/dashboards/<dashboard-id>`). See [Databricks workspace details](<../../05_Workspace_UI/workspace_details.md#dashboard-url-and-id>).

Note

If you publish a dashboard with individual data permissions, you must grant your service principal access to the data used in the dashboard. Compute access always uses the publisher’s credentials, so you do not need to grant compute permissions to the service principal.

To read and display data, the service principal must have at least `SELECT` privileges on the tables and views referenced in the dashboard. See [Who can manage privileges?](<../../27_Unity_Catalog/manage_privileges/_index.md>).
