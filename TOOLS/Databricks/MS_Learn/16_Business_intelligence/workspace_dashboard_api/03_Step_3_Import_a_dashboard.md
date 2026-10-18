---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/workspace_dashboard_api/03_Step_3_Import_a_dashboard"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/workspace-dashboard-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage dashboards with Workspace APIs - Step 3: Import a dashboard

[← Step 2: Export a dashboard](<02_Step_2_Export_a_dashboard.md>) · [Step 5: Retrieve metadata →](<04_Step_5_Retrieve_metadata.md>) · section 3/5 of [Manage dashboards with Workspace APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Use the Databricks REST APIs to create and manage dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/workspace-dashboard-api](https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/workspace-dashboard-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the Workspace Import API [POST /api/2.0/workspace/import](https://docs.databricks.com/api/workspace/workspace/import) to import draft dashboards into a workspace. For example, after you've exported an encoded file, as in the previous example, you can import that dashboard to a new workspace.

For an import to be recognized as a AI/BI dashboard, two parameters must be set:

- `"format"`: “AUTO” - this setting will allow the system to detect the asset type automatically.
- `"path"`: must include a file path that ends with “.lvdash.json”.

Important

If these settings are not configured properly, the import might succeed, but the dashboard would be treated like a regular file.

The following example shows a properly configured import request.

```
POST /api/2.0/workspace/import

Request body parameters:
{
        "path": "/Users/first.last@example.com/examples_folder/myseconddashboard.lvdash.json",
        "content": "IORd/DYYsCNElspwM9XBZS/i5Z9dYgW5SkLpKJs48dR5p5KkIW8OmEHU8lx6CZotiCDS9hkppQG=",
        "format": "AUTO"
}

Response:
{}
```

## Step 4: Overwrite on import (Optional)

Attempting to reissue the same API request results in the following error:

```
{
        "error_code": "RESOURCE_ALREADY_EXISTS",
        "message": "Path (/Users/first.last@example.com/examples_folder/myseconddashboard.lvdash.json) already exists."
}
```

If you want to overwrite the duplicate request instead, set the `"overwrite"` property to `true` as in the following example.

```
POST /api/2.0/workspace/import

Request body parameters:
{
        "path": /Users/first.last@example.com/examples_folder/myseconddashboard.lvdash.json",
        "content": "IORd/DYYsCNElspwM9XBZS/i5Z9dYgW5SkLpKJs48dR5p5KkIW8OmEHU8lx6CZotiCDS9hkppQG=",
        "format": "AUTO",
        "overwrite": true
}

Response:
{}
```
