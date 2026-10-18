---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/external_embed/09_Configuration_options"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is embedding for external users? - Configuration options

[← Step 5: Run the example application](<08_Step_5_Run_the_example_application.md>) · [Control dashboard filters programmatically →](<10_Control_dashboard_filters_programm.md>) · section 9/10 of [What is embedding for external users?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/10)** - Learn how to implement embedding for external users to control access and manage permissions for embedded dashboards from an external application.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed](https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you initialize `DatabricksDashboard`, you can pass a `config` object to customize the appearance and behavior of the embedded dashboard. The `config` object requires a `version` field set to `1`.

### Hide the Databricks logo

By default, embedded dashboards display a **Powered by Databricks** logo in the footer. To hide the logo, set `hideDatabricksLogo: true` in the `config` object.

```javascript
const dashboard = new DatabricksDashboard({
  instanceUrl: '<your-instance>.databricks.com',
  workspaceId: '<workspace_id>',
  dashboardId: '<dashboard_id>',
  token: '<scoped-token>',
  container: document.getElementById('dashboard-content'),
  config: {
    version: 1,
    hideDatabricksLogo: true,
  },
});
dashboard.initialize();
```

### Control the global filters panel

By default, an embedded dashboard uses its own configuration to determine whether the global filters panel starts expanded or collapsed. To control this from your application, set `globalFilterVisibility` in the `config` object to one of the following values:

- `shownByDefault`: The panel starts expanded. Viewers can still collapse it.
- `hiddenByDefault`: The panel starts collapsed. Viewers can still open it.
- `disabled`: The panel and its toggle button are hidden entirely. Viewers can't open or change the global filters.

If you omit `globalFilterVisibility`, the dashboard's default behavior applies.

The `shownByDefault` and `hiddenByDefault` values set only the initial state. Viewers can toggle the panel afterward, and their saved preference takes precedence on later visits.

When set to `disabled`, only the filter controls are hidden. Filter values from the embed URL or the dashboard's author-configured defaults still apply and continue to filter the data.

```javascript
const dashboard = new DatabricksDashboard({
  instanceUrl: '<your-instance>.databricks.com',
  workspaceId: '<workspace_id>',
  dashboardId: '<dashboard_id>',
  token: '<scoped-token>',
  container: document.getElementById('dashboard-content'),
  config: {
    version: 1,
    globalFilterVisibility: 'shownByDefault',
  },
});
dashboard.initialize();
```

### Data downloads in external embedding

By default, viewers of embedded dashboards can download data as CSV, TSV, or Excel files, and download visualizations as PNG files. To disable data downloads across your workspace, a workspace admin can turn off the [download setting](<../admin/_index.md>) in the workspace admin console.
