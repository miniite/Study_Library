---
id: "TOOLS/Databricks/MS_Learn/19_Apps/embed"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/embed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Embed Databricks apps in web applications

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/embed)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to embed Databricks apps in other web applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/embed](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/embed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Embed Databricks apps in other web applications using an HTML iframe element. To embed an app, specify the app URL as the `src` attribute in an iframe tag.

## Requirements

- Users viewing the embedded app must be authenticated Azure Databricks users.
- Users must have the appropriate permissions to access the app. See [Configure permissions for a Databricks app](<permissions.md>).
- The app must be running and accessible in the workspace.

## Example

```html
<iframe src="https://your-workspace.databricks.com/apps/your-app-name" width="100%" height="600px" frameborder="0">
</iframe>
```

Replace `your-workspace` with your actual workspace URL and `your-app-name` with the name of your app.
