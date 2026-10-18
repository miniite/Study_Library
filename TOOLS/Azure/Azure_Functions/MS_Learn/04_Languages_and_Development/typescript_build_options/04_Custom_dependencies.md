---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/typescript_build_options/04_Custom_dependencies"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/typescript-build-options"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build and deploy TypeScript Azure Functions apps - Custom dependencies

[← Remote build](<03_Remote_build.md>) · [overview ↑](<_index.md>) · section 4/4 of [Build and deploy TypeScript Azure Functions apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Understand how to build and deploy your TypeScript code projects to Azure Functions, including local build, remote build, and custom dependencies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/typescript-build-options](https://learn.microsoft.com/en-us/azure/azure-functions/typescript-build-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions supports custom and private npm dependencies by using custom npm registries, private packages, or local packages.

### Remote build with custom npm registry

When your private packages are available in a custom npm registry, you can request a remote build after configuring the registry location. 

To use a custom registry, create an `.npmrc` file in your project root:

```ini
registry=https://your-private-registry.com/
//your-private-registry.com/:_authToken=${NPM_TOKEN}
```

### Local packages and private modules

Local packages and private modules are supported when building TypeScript Azure Function apps.

To include local packages using [remote build](#remote-build), reference them in your `package.json` file:

```json
{
  "dependencies": {
    "@azure/functions": "^4.0.0",
    "my-private-package": "file:../my-private-package",
    "another-local-package": "file:./packages/local-lib"
  }
}
```

To include local dependencies using [local build](#local-build), install the dependencies locally and deploy with remote build disabled:

```bash
# Install all dependencies including local ones
npm install

# Build your TypeScript project
npm run build

# Publish with local build
func azure functionapp publish <APP_NAME> --no-build
```

### Use workspace packages

For monorepo or npm workspace setups, reference shared packages by using npm workspaces in your `package.json` file:

```json
{
  "name": "functions-app",
  "dependencies": {
    "@azure/functions": "^4.0.0",
    "@mycompany/shared-lib": "workspace:*"
  },
  "workspaces": [
    "packages/*"
  ]
}
```

### Bundle before deployment

Use bundling tools like webpack, esbuild, or rollup to create a single bundle before deployment:

```bash
# Bundle your application
npm run bundle

# Deploy the bundled output
func azure functionapp publish <APP_NAME> --no-build
```

## Related articles

- [Azure Functions developer reference guide for Node.js apps](<../functions_reference_node/_index.md>)
- [Deployment technologies in Azure Functions](<../../08_Deployment_and_Integration/functions_deployment_technologies/_index.md>)
- [Work with Azure Functions Core Tools](<../functions_run_local/_index.md>)

[`NPM_REGISTRY_URL`]: ./functions-app-settings.md#npm_registry_url
