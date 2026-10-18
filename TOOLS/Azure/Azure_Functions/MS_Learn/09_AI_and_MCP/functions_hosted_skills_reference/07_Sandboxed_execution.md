---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills_reference/07_Sandboxed_execution"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions hosted skills reference - Sandboxed execution

[← Skills](<06_Skills.md>) · [Custom Python tools →](<08_Custom_Python_tools.md>) · section 7/11 of [Azure Functions hosted skills reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/11)** - Reference for agent file fields, app configuration, MCP servers, skills, tools, model providers, managed identity, and built-in endpoints in Azure Functions hosted skills.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For code execution or browser automation, the runtime can use [Azure Container Apps dynamic sessions](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/sessions). Dynamic sessions provide isolated environments from [session pools](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/session-pool). The runtime uses [code interpreter sessions](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/sessions-code-interpreter) to provide an `execute_python` tool to agents.

### Configuration

Configure sandboxed execution in `agents.config.yaml`:

```yaml
system_tools:
  dynamic_sessions_code_interpreter:
    endpoint: $ACA_SESSION_POOL_ENDPOINT
```

### Requirements

+ The session pool must be a Python code interpreter session pool, such as a pool created with `--container-type PythonLTS`.
+ The `endpoint` value is the session pool management endpoint.
+ In Azure, the [managed identity](#managed-identity-configuration) used by the function app must have the role assignments required to execute code in the session pool. Azure Container Apps code interpreter sessions require the `Azure ContainerApps Session Executor` and `Contributor` roles on the session pool.
+ When running locally, your developer identity must have the same required access to the session pool.
+ To use a user-assigned managed identity for sandboxed execution, set `system_tools.dynamic_sessions_code_interpreter.client_id` to the client ID of the identity that has the required role assignments. If this setting isn't set, the runtime uses `AZURE_CLIENT_ID`, then the default credential chain.

The sandbox tool runs Python in an isolated session. Variables, imports, and files can persist across tool calls in the same agent session. When no agent session ID is available, the runtime uses a fresh sandbox session so unrelated executions don't share state.

### Disabling per agent

Agents inherit sandboxed execution when it's configured globally. You can disable execution for a specific agent by setting `dynamic_sessions_code_interpreter` to `false` in the agent file.

```yaml
system_tools:
  dynamic_sessions_code_interpreter: false
```
