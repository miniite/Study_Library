---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/external_embed/05_Step_1_Create_a_service_principal"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is embedding for external users? - Step 1: Create a service principal

[← Prerequisites](<04_Prerequisites.md>) · [Step 3: Assign permissions to your service principal →](<06_Step_3_Assign_permissions_to_your.md>) · section 5/10 of [What is embedding for external users?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/10)** - Learn how to implement embedding for external users to control access and manage permissions for embedded dashboards from an external application.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed](https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a service principal to act as the identity for your external application within Azure Databricks. This service principal authenticates requests on behalf of your application.

To create a service principal:

1. As a workspace admin, log in to the Azure Databricks workspace.
2. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
3. Click **Identity and access** in the left pane.
4. Next to **Service principals**, click **Manage**.
5. Click **Add service principal**.
6. Click **Add new**.
7. Enter a descriptive name for the service principal.
8. Click **Add**.
9. Open the service principal you just created from the **Service principals** listing page. Use the **Filter** text entry field to search for it by name, if necessary.
10. On the **Service principal details** page, record the **Application Id**. Verify that the **Databricks SQL access** and **Workspace access** checkboxes are selected.

## Step 2: Create an OAuth secret

Generate a secret for the service principal and collect the following configuration values, which you'll need for your external application:

- Service principal (client) ID
- Client secret

The service principal uses an OAuth secret to verify its identity when requesting an access token from your external application.

To generate a secret:

1. Click **Secrets** on the **Service principal details** page.
2. Click **Generate secret**.
3. Enter a lifetime value for the new secret in days (e.g., between 1 and 730 days).
4. **Copy the secret immediately.** You cannot view this secret again after you leave this screen.
