---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_node/03_Running_and_debugging"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Node.js developer reference - Running and debugging

[← Building your function app](<02_Building_your_function_app.md>) · [Deployment →](<04_Deployment.md>) · section 3/24 of [Azure Functions Node.js developer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/24)** - Develop Azure Functions using JavaScript and TypeScript with the @azure/functions npm package, including programming models, triggers, bindings, and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section covers local development, debugging techniques, and testing strategies for Node.js Azure Functions.

#### Local development setup

**Prerequisites:**
- [Node.js](https://nodejs.org/) version 18.x or 20.x
- [Azure Functions Core Tools](<../functions_run_local/_index.md>) v4.x
- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) (optional)

**Setup steps:**

1. **Install dependencies:**
   ```bash
   npm install
   ```

1. **Build TypeScript projects:**
   ```bash
   npm run build
   ```

1. **Start the local runtime:**
   ```bash
   npm start
   # or directly:
   func start
   ```

#### Environment configuration

Configure your local development environment by using `local.settings.json`:

```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "node",
    "NODE_ENV": "development",
    "CUSTOM_ENV_VARIABLE": "local-value"
  },
  "Host": {
    "LocalHttpPort": 7071,
    "CORS": "*",
    "CORSCredentials": false
  }
}
```

#### Debugging

**Visual Studio Code debugging:**

Create `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Attach to Node Functions",
      "type": "node",
      "request": "attach",
      "port": 9229,
      "preLaunchTask": "func: host start"
    }
  ]
}
```

Create `.vscode/tasks.json`:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "type": "func",
      "label": "func: host start",
      "command": "host start",
      "problemMatcher": "$func-node-watch",
      "isBackground": true,
      "options": {
        "cwd": "${workspaceFolder}"
      }
    }
  ]
}
```

**Command line debugging:**

```bash
# Start with debugging enabled
func start --p <port>

# For TypeScript, ensure you build first
npm run build
func start --p 9229
```
