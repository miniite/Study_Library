---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/external_embed/08_Step_5_Run_the_example_application"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is embedding for external users? - Step 5: Run the example application

[← Step 4: Use the example app to authenticate and generate tokens](<07_Step_4_Use_the_example_app_to_auth.md>) · [Configuration options →](<09_Configuration_options.md>) · section 8/10 of [What is embedding for external users?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - Learn how to implement embedding for external users to control access and manage permissions for embedded dashboards from an external application.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed](https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Replace the following values and then run the code block from your terminal. Your values should *not* be surrounded by angle brackets (`< >`):

- Use the [workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>) to find and replace the following values:
  - `<your-instance>`
  - `<workspace_id>`
  - `<dashboard_id>`
- Replace the following values with the values you created when creating the service principal (step 2):
  - `<service_principal_id>`
  - `<service_principal_secret>` (client secret)
- Replace the following values with identifiers associated with users of the external application:
  - `<some-external-viewer>`
  - `<some-external-value>`
- Replace `</path/to/example>` with the path to the `.py` or `.js` file you created in the previous step. Include the file extension.

Note

Do not include any personally-identifiable information (PII) in the `EXTERNAL_VIEWER_ID` value.

```bash
INSTANCE_URL='https://<your-instance>.databricks.com' \
WORKSPACE_ID='<workspace_id>' \
DASHBOARD_ID='<dashboard_id>' \
SERVICE_PRINCIPAL_ID='<service-principal-id>' \
SERVICE_PRINCIPAL_SECRET='<service-principal_secret>' \
EXTERNAL_VIEWER_ID='<some-external-viewer>' \
EXTERNAL_VALUE='<some-external-value>' \
~</path/to/example>

# Terminal will output: :rocket: Server running on http://localhost:3000
```
