---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_authentication/03_User_authorization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication for agents - User authorization

[← App authorization](<02_App_authorization.md>) · [Authenticate to legacy workspace MCP endpoints →](<04_Authenticate_to_legacy_workspace_M.md>) · section 3/5 of [Authentication for agents](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Configure app authorization and user authorization for agents deployed on Databricks Apps, including service principals and OBO scopes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-authentication](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

User authorization is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Your workspace admin must enable it before you can use user authorization.

User authorization allows an agent to act with the identity of the user making the request. This provides:

- Per-user access to sensitive data
- Fine-grained data controls enforced by Unity Catalog
- User-specific audit trails
- Automatic enforcement of row-level filters and column masks

Use user authorization when your agent needs to access resources using the requesting user's identity instead of the app's service principal.

### How user authorization works

When you configure user authorization for your agent:

1. **Add API scopes to your app**: Define which Databricks APIs the app can access on behalf of users. See [Add scopes to an app](<../../19_Apps/auth/02_User_authorization.md#add-scopes-to-an-app>).
2. **User credentials are downscoped**: Databricks takes the user's credentials and restricts them to only the API scopes you defined.
3. **Token forwarding**: The downscoped token is made available to your app through the `x-forwarded-access-token` HTTP header.
4. **[MLflow AgentServer](https://mlflow.org/docs/latest/genai/serving/agent-server/) stores the token**: The Agent Server automatically stores this token per request for convenient access in agent code.

Configure user authorization by adding scopes in the Databricks Apps UI when creating or editing your app, or programmatically using the API. See [Add scopes to an app](<../../19_Apps/auth/02_User_authorization.md#add-scopes-to-an-app>) for detailed instructions.

Agents with user authorization can access the following Databricks resources:

- SQL Warehouse
- Genie Agent
- Files and directories
- Model Serving Endpoint
- AI Search Index
- Unity Catalog Connections
- Unity Catalog Tables

### Implement user authorization

To implement user authorization, you must add authorization scopes to your app. Scopes restrict what the app can do on the user's behalf. For the list of available scopes and scope semantics, see [Scope-based security and privilege escalation](<../../19_Apps/auth/_index.md>).

#### Workspace UI

1. In the Databricks UI, go to your app's **Authorization** settings.
2. Under **User authorization**, click **+ Add scope** and select the scopes that the app needs to access resources on behalf of the user.
3. Save the changes and restart the app.

#### Declarative Automation Bundles

1. Declare scopes under `user_api_scopes` on the app resource in `databricks.yml`:

   ```yaml
   resources:
     apps:
       my_agent:
         name: 'my-agent'
         source_code_path: ./
         user_api_scopes:
           - sql
           - genie
           - model-serving
         resources:
           - name: 'experiment'
             experiment:
               experiment_id: '<experiment-id>'
               permission: 'CAN_EDIT'
   ```
2. Redeploy the bundle and restart the app:

   ```bash
   databricks bundle deploy
   databricks bundle run my_agent
   ```

   Note

   After enabling user authorization on a workspace for the first time, you must restart existing apps before they can use scopes. See [Add scopes to an app](<../../19_Apps/auth/02_User_authorization.md#add-scopes-to-an-app>).

To configure user authorization in your agent code, retrieve the header for this request from the AgentServer and construct a workspace client with those credentials.

1. In your agent code, import the authentication utility:

   If using one of the provided templates from [databricks/app-templates](https://github.com/databricks/app-templates), import the provided utility:

   ```python
   from databricks_app.utils import get_user_workspace_client
   ```

   Otherwise, import from the Agent Server utilities:

   ```python
   from agent_server.utils import get_user_workspace_client
   ```

   The `get_user_workspace_client()` function uses the Agent Server to capture the `x-forwarded-access-token` header and constructs a workspace client with those user credentials, handling authentication between the user, app, and agent server.
2. Initialize the workspace client at query time, not during app startup:

   Important

   Call `get_user_workspace_client()` inside the `invoke` and `stream` handlers, not in `__init__` or at app startup. User credentials are only available at query time when a user makes a request. Initializing during app startup will fail because no user context exists yet.

   ```python
   # In your agent code (inside invoke or stream handler)
   user_client = get_user_workspace_client()

   # Use user_client to access Databricks resources with user permissions
   response = user_client.serving_endpoints.query(name="my-endpoint", inputs=inputs)
   ```

For a complete guide on adding scopes and understanding scope-based security, see [Scope-based security and privilege escalation](<../../19_Apps/auth/_index.md>). Request only the minimum scopes your agent needs and log every action performed on behalf of a user; see [Best practices for user authorization](<../../19_Apps/auth/02_User_authorization.md#best-practices-for-user-authorization>).

### Verify user authorization

After you add scopes and call `get_user_workspace_client()`, confirm the agent runs as the caller and not the app's service principal. If the forwarded token is missing, `get_user_workspace_client()` falls back to the service principal without raising, so the agent can return a normal-looking response while still acting as the app. To check, add a `whoami` tool and invoke it as yourself. If it returns your username, user authorization is working.

`current_user.me()` is covered by the default `iam.current-user:read` scope, so you don't need to add any scopes for this test.

```python
from agents import Agent, function_tool
from agent_server.utils import get_user_workspace_client

@function_tool
def whoami() -> str:
    """Returns the identity of the current user."""
    user_wc = get_user_workspace_client()
    return user_wc.current_user.me().user_name

agent = Agent(
    name="my-agent",
    instructions=(
        "When the user asks who they are, call the whoami tool "
        "and return the raw result."
    ),
    model="databricks-claude-sonnet-4-6",
    tools=[whoami],
)
```

Redeploy the agent. See [Run agents on Databricks Apps using the legacy agent server](<../author_agent/_index.md>).

#### Workspace UI

The Workspace UI test is the quickest sanity check and doesn't require OAuth tokens.

1. Scope changes take effect immediately, but internal caches can take up to 5 minutes to refresh — wait that long before testing (no app restart required). Always clear your browser cookies for the app URL (see the dropdown below for steps), otherwise the session reuses tokens issued before the scope change.
2. Confirm you have `CAN USE` permission on the app. See [Configure permissions for a Databricks app](<../../19_Apps/permissions.md>).
3. Open the app URL in a browser. On first visit, accept the consent prompt for the requested scopes.
4. In the chat, ask `Who am I?` and confirm the agent returns your username (for example, `you@your-company.com`).

Clear cookies in Chrome

1. Open DevTools: press **F12**, or **Cmd+Option+I** on macOS, or **Ctrl+Shift+I** on Windows or Linux.
2. Open the **Application** tab.
3. Under **Storage** > **Cookies**, select your app's URL.
4. Right-click each cookie and choose **Delete**.

![Chrome DevTools showing the Application tab, cookies for an app URL, and the right-click Delete menu.](<../../_media/chrome_devtools_clear_cookies_b81072_51bbe3.png>)

#### Python

Use a CLI profile or service principal credentials to invoke the agent. See [Query an agent that uses the legacy MLflow `AgentServer`](<../query_llms/_index.md>) for query options and [Connect to an API Databricks app using token authentication](<../../19_Apps/connect_local/_index.md>) for how to generate OAuth tokens.

1. Scope changes take effect immediately, but internal caches can take up to 5 minutes to refresh, so wait before testing (no app restart required).
2. Invoke the agent as yourself:

   ```python
   from databricks.sdk import WorkspaceClient
   from databricks_openai import DatabricksOpenAI

   app_name = "<your-app-name>"
   prompt = [{"role": "user", "content": "Call the whoami tool and return only the raw result."}]

   w = WorkspaceClient(profile="<your-profile>")
   client = DatabricksOpenAI(workspace_client=w)
   response = client.responses.create(model=f"apps/{app_name}", input=prompt)
   print(response.output_text)
   ```

   The output should be your username — for example, `you@your-company.com`.

If the tool returns a UUID instead of a username, the `x-forwarded-access-token` header isn't reaching the tool and the agent fell back to the app's service principal (the UUID is the app's service principal client ID). To diagnose, confirm each of the following:

1. User authorization is enabled on the workspace.
2. The app has scopes configured.
3. `get_user_workspace_client()` is called inside the `@invoke` or `@stream` handler, not at app startup.
4. The code uses `get_user_workspace_client()` and not `WorkspaceClient()`.

A few things to watch for:

- **Remove the `whoami` tool before production.** It's diagnostic only and exposes user identity to anyone who can invoke the agent.
- **Test with a second user.** A single-user check confirms the token is forwarded; a second caller confirms each request gets its own identity instead of a shared fallback.
- **Never log the forwarded token.** See [Best practices for user authorization](<../../19_Apps/auth/02_User_authorization.md#best-practices-for-user-authorization>).
- **To verify a specific scope**, replace `current_user.me()` with a call that requires that scope. For example, a `SELECT current_user()` statement against a warehouse exercises the `sql` scope end to end.
