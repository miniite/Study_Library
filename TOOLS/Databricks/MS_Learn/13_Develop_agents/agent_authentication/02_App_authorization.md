---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_authentication/02_App_authorization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication for agents - App authorization

[← Configure authentication with the workspace UI or Declarative Automation Bundles](<01_Configure_authentication_with_the.md>) · [User authorization →](<03_User_authorization.md>) · section 2/5 of [Authentication for agents](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Configure app authorization and user authorization for agents deployed on Databricks Apps, including service principals and OBO scopes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-authentication](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, Databricks Apps authenticate using app authorization. Databricks automatically creates a service principal when you create the app, and it acts as the app's identity.

All users who interact with the app share the same permissions defined for the service principal. This model works well when you want all users to see the same data or when the app performs shared operations not tied to user-specific access controls.

For detailed information about app authorization, see [App authorization](<../../19_Apps/auth/01_App_authorization.md#app-authorization>).

### Grant permissions to the MLflow experiment

Your agent needs access to an MLflow experiment to log traces and evaluation results. Grant the service principal `Can Edit` permission on the experiment.

#### Workspace UI

1. Click **Edit** on your app home page.
2. Go to the **Configure** step.
3. In the **App resources** section, add the MLflow experiment resource with `Can Edit` permission.

See [Add an MLflow experiment resource to a Databricks app](<../../19_Apps/mlflow.md>).

#### Declarative Automation Bundles

1. Declare the experiment under your app's `resources` list in `databricks.yml`. The `name` you assign to the resource is referenced later when you wire up environment variables.

   ```yaml
   resources:
     apps:
       my_agent:
         name: 'my-agent'
         source_code_path: ./
         resources:
           - name: 'experiment'
             experiment:
               experiment_id: '<experiment-id>'
               permission: 'CAN_EDIT'
   ```
2. Redeploy the bundle:

   ```bash
   databricks bundle deploy
   databricks bundle run my_agent
   ```

See [app.resources.experiment](<../../23_Developers/resources/_index.md>) for all fields.

### Grant permissions to other Databricks resources

If your agent uses other Databricks resources, such as Genie Agents, AI Search indexes, or SQL warehouses, grant the service principal permissions on each one.

To access the prompt registry, grant `CREATE FUNCTION`, `EXECUTE`, and `MANAGE` permissions on the Unity Catalog schema for storing prompts.

When granting access to Unity Catalog resources, you must also grant permissions to all downstream dependent resources. For example, if you grant access to a Genie Agent, you must also grant access to its underlying tables, SQL warehouses, and Unity Catalog functions.

#### Workspace UI

Add resources to the app through the **App resources** section when you create or edit the app in the Databricks workspace.

1. Click **Edit** on your app home page.
2. Go to the **Configure** step.
3. In **App resources**, click **+ Add resource** for each resource the agent uses and set the permission.

See [Add resources to a Databricks app](<../../19_Apps/resources.md>) for the complete list of supported resources and screenshots.

#### Declarative Automation Bundles

1. Declare every resource the agent uses in the `resources` list under your app in `databricks.yml`. The example below shows an agent that uses an MLflow experiment, a serving endpoint, a Genie Agent, a SQL warehouse, an AI Search index, a Unity Catalog function, and a Lakebase instance. Each resource `name` is referenced from `config.env` through `value_from` so the agent receives the resolved identifier at runtime.

   ```yaml
   bundle:
     name: my_agent

   resources:
     apps:
       my_agent:
         name: 'my-agent'
         description: 'Custom agent deployed on Databricks Apps'
         source_code_path: ./
         config:
           command: ['uv', 'run', 'start-app']
           env:
             - name: MLFLOW_EXPERIMENT_ID
               value_from: 'experiment'
             - name: LAKEBASE_INSTANCE_NAME
               value_from: 'database'

         resources:
           - name: 'experiment'
             experiment:
               experiment_id: '<experiment-id>'
               permission: 'CAN_EDIT'

           - name: 'llm'
             serving_endpoint:
               name: 'databricks-claude-sonnet-4-5'
               permission: 'CAN_QUERY'

           - name: 'sales-genie'
             genie_space:
               space_id: '<genie-space-id>'
               permission: 'CAN_RUN'

           - name: 'warehouse'
             sql_warehouse:
               id: '<warehouse-id>'
               permission: 'CAN_USE'

           - name: 'docs-index'
             uc_securable:
               securable_full_name: 'main.docs.chunks_index'
               securable_type: 'TABLE'
               permission: 'SELECT'

           - name: 'lookup-function'
             uc_securable:
               securable_full_name: 'main.tools.order_lookup'
               securable_type: 'FUNCTION'
               permission: 'EXECUTE'

           - name: 'database'
             database:
               instance_name: '<lakebase-instance-name>'
               database_name: 'databricks_postgres'
               permission: 'CAN_CONNECT_AND_CREATE'

   targets:
     dev:
       mode: development
       default: true
   ```

   Important

   Every `value_from` value in `config.env` must match a `name` field in the `resources` list. Mismatches cause the environment variable to resolve to `None` in the deployed app.
2. Deploy and start the bundle:

   ```bash
   databricks bundle validate
   databricks bundle deploy
   databricks bundle run my_agent
   ```

   `bundle deploy` uploads the source and configures resources. `bundle run` starts or restarts the app with the latest source. The argument to `bundle run` is the YAML key under `resources.apps` (here `my_agent`), not the deployed app's `name` field.

For the full schema of every resource subtype, see [app.resources](<../../23_Developers/resources/_index.md>).

The following table lists the minimum permissions used in the examples above and the equivalent Declarative Automation Bundles value for each resource type:

| Resource type | Workspace UI permission | Declarative Automation Bundles resource and permission |
| --- | --- | --- |
| SQL Warehouse | `Can Use` | `sql_warehouse` with `CAN_USE` |
| Model Serving endpoint | `Can Query` | `serving_endpoint` with `CAN_QUERY` |
| Unity Catalog Function | `Can Execute` | `uc_securable` with `securable_type: FUNCTION` and `EXECUTE` |
| Genie Agent | `Can Run` | `genie_space` with `CAN_RUN` |
| AI Search index | `Can Select` | `uc_securable` with `securable_type: TABLE` and `SELECT` |
| Unity Catalog Table | `SELECT` | `uc_securable` with `securable_type: TABLE` and `SELECT` |
| Unity Catalog Connection | `Use Connection` | `uc_securable` with `securable_type: CONNECTION` and `USE_CONNECTION` |
| Unity Catalog Volume | `Can Read` or `Can Read and Write` | `uc_securable` with `securable_type: VOLUME` and `READ_VOLUME` or `WRITE_VOLUME` |
| Lakebase (provisioned) | `Can Connect and Create` | `database` with `CAN_CONNECT_AND_CREATE` |
| Lakebase (autoscaling) | `Can Connect and Create` | `postgres` with `CAN_CONNECT_AND_CREATE` |

Follow the principle of least privilege. Grant the service principal only the permissions the agent needs, and use a dedicated service principal per app. For the full list, see [Security best practices](<../../19_Apps/best_practices.md#security-best-practices>).
