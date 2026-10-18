---
id: "TOOLS/Databricks/MS_Learn/23_Developers/apps_tutorial/03_Deploy_the_app_to_the_workspace"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/apps-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Databricks apps using Declarative Automation Bundles - Deploy the app to the workspace

[← Develop and debug the app locally](<02_Develop_and_debug_the_app_locally.md>) · [Develop, test, iterate →](<04_Develop_test_iterate.md>) · section 3/5 of [Manage Databricks apps using Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Complete a tutorial that demonstrates how to develop and deploy Databricks apps using Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/apps-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/apps-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you are ready to deploy your app to the workspace, add bundle configuration that creates the app, then deploy the bundle.

1. Create a file `databricks.yml` at the root of your app project. The Databricks CLI recognizes a folder with a `databricks.yml` file at its root as a bundle, which enables [databricks bundle commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands).
2. Copy and paste the following YAML into the `databricks.yml` file, substituting placeholder workspace and username values for your own:

   ```yaml
   bundle:
     name: hello_world_bundle

   resources:
     apps:
       hello_world_app:
         name: 'hello-world-app'
         source_code_path: . # This assumes the app source code is at the root of the project.
         description: 'A Databricks app'

   targets:
     dev:
       mode: development
       default: true
       workspace:
         host: https://myworkspace.cloud.databricks.com
     prod:
       mode: production
       workspace:
         host: https://myworkspace.cloud.databricks.com
         root_path: /Workspace/Users/someone@example.com/.bundle/${bundle.name}/${bundle.target}
       permissions:
         - user_name: someone@example.com
           level: CAN_MANAGE
   ```
3. Validate, then deploy the bundle. By default, this creates the app and bundle in the `dev` target in the workspace.

   ```bash
   databricks bundle validate
   databricks bundle deploy
   ```
4. Deploying a bundle doesn’t automatically deploy the app to compute. To deploy the app, use either the UI (from the app's page in the Databricks workspace) or the Databricks CLI (`databricks apps deploy`). See [Deploy a Databricks app](<../../19_Apps/deploy/_index.md>).
5. Use the `bundle summary` command to retrieve information about the deployed app:

   ```bash
   databricks bundle summary
   ```

   ```Output
   Name: hello_world_bundle
   Target: dev
   Workspace:
     Host: https://myworkspace.cloud.databricks.com
     User: someone@example.com
     Path: /Workspace/Users/someone@example.com/.bundle/hello_world_bundle/dev
   Resources:
     Apps:
       hello_world_app:
         Name: hello-world-app
         URL:  https://myworkspace.cloud.databricks.com/apps/hello-world-app?o=8498204313176880
   ```
