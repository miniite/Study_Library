---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_authentication_model_serving/05_Manual_authentication"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-authentication-model-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication for agents (Model Serving) - Manual authentication

[← On-behalf-of-user authentication](<04_On_behalf_of_user_authentication.md>) · [overview ↑](<_index.md>) · section 5/5 of [Authentication for agents (Model Serving)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn about authentication methods for agents accessing Databricks and external resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-authentication-model-serving](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-authentication-model-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Manual authentication allows credentials to be explicitly specified during agent deployment. This method has the most flexibility but requires more setup and ongoing credential management. Use this method when:

- The dependent resource does not support automatic authentication passthrough
- The agent needs to use credentials other than those of the agent deployer
- The agent accesses external resources or APIs outside of Databricks
- The deployed agent accesses the [prompt registry](<../use_prompts_in_deployed_apps.md>)

Important

Overriding security environment variables disables automatic passthrough for other resources your agent depends on.

### OAuth authentication (recommended)

OAuth is the recommended approach for manual authentication because it has secure, token-based authentication for service principals with automatic token refresh capabilities:

1. [Create a service principal](<../../25_Administration/manage_service_principals/_index.md>) and [generate OAuth credentials](<../../23_Developers/oauth_m2m/_index.md>).
2. Grant the service principal permissions to any Databricks resource that the agent has access to [privileges to access Databricks resources](#supported-resources-for-automatic-passthrough). To access the prompt registry, grant `CREATE FUNCTION`, `EXECUTE`, and `MANAGE` permissions on the Unity Catalog schema for storing prompts.
3. [Create databricks secrets](<../../15_Machine_learning/store_env_variable_model_serving/_index.md>) for the OAuth credentials.
4. Configure the OAuth credentials in the agent code:

   ```python
   import os

   # Configure OAuth authentication for Prompt Registry access
   # Replace with actual secret scope and key names
   secret_scope_name = "your-secret-scope"
   client_id_key = "oauth-client-id"
   client_secret_key = "oauth-client-secret"

   os.environ["DATABRICKS_HOST"] = "https://<your-workspace-url>"
   os.environ["DATABRICKS_CLIENT_ID"] = dbutils.secrets.get(scope=secret_scope_name, key=client_id_key)
   os.environ["DATABRICKS_CLIENT_SECRET"] = dbutils.secrets.get(scope=secret_scope_name, key=client_secret_key)
   ```
5. Use the secrets to connect to the workspace:

   ```python
   w = WorkspaceClient(
     host=os.environ["DATABRICKS_HOST"],
     client_id=os.environ["DATABRICKS_CLIENT_ID"],
     client_secret = os.environ["DATABRICKS_CLIENT_SECRET"]
   )
   ```
6. When deploying with `agents.deploy()`, include the OAuth credentials as environment variables:

   ```python
   agents.deploy(
       UC_MODEL_NAME,
       uc_registered_model_info.version,
       environment_vars={
           "DATABRICKS_HOST": "https://<your-workspace-url>",
           "DATABRICKS_CLIENT_ID": f"{{{{secrets/{secret_scope_name}/{client_id_key}}}}}",
           "DATABRICKS_CLIENT_SECRET": f"{{{{secrets/{secret_scope_name}/{client_secret_key}}}}}"
       },
   )
   ```

### PAT authentication

Personal Access Token (PAT) authentication provides a simpler setup for development and testing environments, though it requires more manual credential management:

1. Get a PAT using a service principal or personal account:

   **Service principal (recommended for security):**

   1. [Create a service principal](<../../25_Administration/manage_service_principals/_index.md>).
   2. Grant the service principal permissions to any Databricks resource that the agent has access to [privileges to access Databricks resources](#supported-resources-for-automatic-passthrough). To access the prompt registry, grant `CREATE FUNCTION`, `EXECUTE`, and `MANAGE` permissions on the Unity Catalog schema used to store prompts.
   3. [Create a PAT for the service principal](<../../23_Developers/pat/_index.md>).

   **Personal account:**

   1. [Create a PAT for a personal account](<../../23_Developers/pat/_index.md>).
2. Store the PAT securely by [creating a Databricks secret](<../../15_Machine_learning/store_env_variable_model_serving/_index.md>) for the PAT.
3. Configure PAT authentication in the agent code:

   ```python
   import os

   # Configure PAT authentication for Prompt Registry access
   # Replace with your actual secret scope and key names
   secret_scope_name = "your-secret-scope"
   secret_key_name = "your-pat-key"

   os.environ["DATABRICKS_HOST"] = "https://<your-workspace-url>"
   os.environ["DATABRICKS_TOKEN"] = dbutils.secrets.get(scope=secret_scope_name, key=secret_key_name)

   # Validate configuration
   assert os.environ["DATABRICKS_HOST"], "DATABRICKS_HOST must be set"
   assert os.environ["DATABRICKS_TOKEN"], "DATABRICKS_TOKEN must be set"
   ```
4. When deploying the agent using `agents.deploy()`, include the PAT as an environment variable:

   ```python
   agents.deploy(
       UC_MODEL_NAME,
       uc_registered_model_info.version,
       environment_vars={
           "DATABRICKS_HOST": "https://<your-workspace-url>",
           "DATABRICKS_TOKEN": f"{{{{secrets/{secret_scope_name}/{secret_key_name}}}}}"
       },
   )
   ```
