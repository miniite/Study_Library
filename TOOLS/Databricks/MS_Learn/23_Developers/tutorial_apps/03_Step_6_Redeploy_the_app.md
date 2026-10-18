---
id: "TOOLS/Databricks/MS_Learn/23_Developers/tutorial_apps/03_Step_6_Redeploy_the_app"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/tutorial-apps"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Develop a Databricks app locally with Databricks Connect - Step 6: Redeploy the app

[← Step 5: Modify the app and test locally](<02_Step_5_Modify_the_app_and_test_loc.md>) · [overview ↑](<_index.md>) · section 3/3 of [Tutorial: Develop a Databricks app locally with Databricks Connect](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Complete a tutorial that demonstrates how to develop a Databricks app that uses Databricks Connect for Python.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/tutorial-apps](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/tutorial-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Finally, upload your locally modified app to your Databricks workspace and deploy it to compute.

Important

To avoid uploading your entire Python virtual environment to Databricks, your project should have a `.gitignore` file either at the root with `.myvenv` in it, or inside the `.myvenv` folder that excludes these files.

1. In your Databricks workspace, click **Compute**, then **Apps**. Select the `dash-hello-world` app.
2. Under **Sync the files**, copy the command under *Sync future edits back to Databricks* and run it from your local app project folder:

   ```bash
   databricks sync --watch . /Workspace/Users/someone@example.com/databricks_apps/dash-hello-world_2025_12_05-21_35/dash-hello-world-app
   ```
3. To deploy the modified app to compute, copy the command under **Deploy to Databricks Apps** on the app page and run it from your local app project folder:

   ```bash
   databricks apps deploy dash-hello-world --source-code-path /Workspace/Users/someone@example.com/databricks_apps/dash-hello-world_2025_12_05-21_35/dash-hello-world-app
   ```

If the deployment is successful, the command outputs confirmation JSON:

```json
{
  "create_time": "2025-12-06T01:30:16Z",
  "creator": "someone@example.com",
  "deployment_artifacts": {
    "source_code_path": "/Workspace/Users/1234abcd-5678-90ab-cdef-123456abcdef/src/abcd1234efgh5678ijkl9012mnop3456"
  },
  "deployment_id": "abcd1234efgh5678ijkl9012mnop3456",
  "mode": "SNAPSHOT",
  "source_code_path": "/Workspace/Users/someone@example.com/databricks_apps/dash-hello-world_2025_12_05-21_35/dash-hello-world-app",
  "status": {
    "message": "App started successfully",
    "state": "SUCCEEDED"
  },
  "update_time": "2025-12-06T01:30:20Z"
}
```

## Additional resources

- [Configure authorization](<../../19_Apps/auth/_index.md>) to manage who can access and edit your app.
- [Integrate your app](<../../19_Apps/resources.md>) with Databricks platform features such as Databricks secrets or Databricks SQL.
- [Share your app](<../../19_Apps/permissions.md>) with other users in your workspace or across your organization.
- [Explore app templates](<../../19_Apps/create_app_template.md>) and experiment with different frameworks and capabilities.
