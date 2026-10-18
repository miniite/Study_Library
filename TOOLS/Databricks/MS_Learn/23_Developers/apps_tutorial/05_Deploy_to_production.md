---
id: "TOOLS/Databricks/MS_Learn/23_Developers/apps_tutorial/05_Deploy_to_production"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/apps-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Databricks apps using Declarative Automation Bundles - Deploy to production

[← Develop, test, iterate](<04_Develop_test_iterate.md>) · [overview ↑](<_index.md>) · section 5/5 of [Manage Databricks apps using Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Complete a tutorial that demonstrates how to develop and deploy Databricks apps using Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/apps-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/apps-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends using a service principal for authentication in production. When you are ready to make the app available in production, update your bundle configuration to use a service principal, then deploy the bundle to your target production workspace. For information about service principals, see [Service principals for CI/CD](<../service_principals/_index.md>).

### Modify bundle to use a service principal

Before deploying to production, configure a [grant](<../resources/84_Common_objects.md#grant>) in the bundle that gives permission to a service principal. You can configure the grant when the app is created or when the bundle is run.

To grant the service principal permission when the app is created on bundle deploy, modify the bundle's `databricks.yml` to define a grant for the app. Use a bundle substitution to assign the service principal:

```yaml
bundle:
  name: hello_world_bundle

resources:
  apps:
    hello_world_app:
      name: 'hello-world-app'
      source_code_path: . # This assumes the app source code is at the root of the project.
      description: 'A Databricks app'

  schemas:
    my_schema:
      name: my_schema
      grants:
        # highlight-next-line
        - principal: '${resources.apps.hello_world_app.service_principal_client_id}'
          privileges:
            - CREATE_TABLE
      catalog_name: main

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

Alternatively, define a job in the bundle that configures a grant when the bundle is run:

1. Add a notebook called `grant_notebook.ipynb` with the following contents in a cell. Replace `<schema-name>` with an admin username.

   ```python
   app_service_principal = dbutils.widgets.get("app_service_principal")
   spark.sql(f"GRANT ALL PRIVILEGES ON SCHEMA <schema-name> TO `{app_service_principal}`")
   ```
2. Define a job in the bundle's `databricks.yml` to run a notebook that grants permission to the service principal. Use bundle substitutions to assign the service principal value:

   ```yaml
   bundle:
     name: hello_world_bundle

   resources:
     apps:
       hello_world_app:
         name: 'hello-world-app'
         source_code_path: . # This assumes the app source code is at the root of the project.
         description: 'A Databricks app'

     jobs:
       grant_job:
         name: 'grant-job'
         parameters:
           - name: app_service_principal
             # highlight-next-line
             default: '${resources.apps.hello_world_app.service_principal_client_id}'
         tasks:
           - task_key: setup_grants
             notebook_task:
               notebook_path: ./grant_notebook.ipynb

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

### Deploy the updated bundle

Now deploy the bundle to the production workspace and run the app:

```bash
databricks bundle deploy -t prod
databricks bundle run grant_job -t prod # (Optional) Run this if the grant is configured with a job
databricks bundle run hello_world_app -t prod
```

## Additional resources

- [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/)
- [`bundle` command group](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands)
- [Configuration reference](<../reference_7081ff/_index.md>)
- [Get started with Databricks Apps](<../../19_Apps/get_started.md>)
