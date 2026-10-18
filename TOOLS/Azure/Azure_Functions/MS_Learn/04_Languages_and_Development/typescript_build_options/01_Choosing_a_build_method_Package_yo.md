---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/typescript_build_options/01_Choosing_a_build_method_Package_yo"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/typescript-build-options"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build and deploy TypeScript Azure Functions apps - Choosing a build method + Package your app for deployment

[← overview](<_index.md>) · [Local build →](<02_Local_build.md>) · section 1/4 of [Build and deploy TypeScript Azure Functions apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Understand how to build and deploy your TypeScript code projects to Azure Functions, including local build, remote build, and custom dependencies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/typescript-build-options](https://learn.microsoft.com/en-us/azure/azure-functions/typescript-build-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Choosing a build method

| Factor | [Local build](#local-build) (recommended) | [Remote build](#remote-build) |
| --- | --- | --- |
| Best for | Complex builds, monorepos, custom tooling | Simple projects, quick deploys |
| Package size | Larger (includes `node_modules`) | Smaller (dependencies installed in Azure) |
| TypeScript compilation | You compile locally | Azure compiles automatically |
| Native binary compatibility | You must match the target architecture | Handled automatically (Linux x64) |
| Build timeout risk | None (runs on your machine) | Possible for large dependency sets |
| Control | Full (any build tool, bundler, optimizer) | Limited to platform defaults |

For private npm packages or custom registries, see [Custom dependencies](#custom-dependencies).

When deploying your TypeScript function app to Azure, your deployment package must meet these requirements:

- **JavaScript output required**: Azure Functions runs JavaScript, so TypeScript must be compiled before or during deployment.
- **Root-level `host.json`**: Ensure a single `host.json` file is at the root of the deployment package, not nested in a subfolder.
- **`package.json` `main` field**: The Functions runtime reads this field at startup to locate and index your functions. It must point to your compiled JavaScript entry point (for example, `dist/src/index.js`).
- **Exclude development files**: Use a `.funcignore` file to exclude unnecessary files from deployment, as in this example:

  ```text
  .git/
  .vscode/
  local.settings.json
  test/
  .env
  tsconfig.json
  src/
  node_modules/
  ```

Also keep these trade-offs in mind when planning your deployment:

- **Build environment must match production**: Dependencies with native binaries must be built for Linux x64 architecture. [Remote build](#remote-build) handles this automatically; for [local build](#local-build), consider using Docker or a containerized build environment.
- **Deployment package size affects cold start**: Large dependency sets increase cold start latency because the runtime must load each file individually. Bundling your app into fewer files with tools like esbuild or webpack can significantly reduces startup time.
- **Remote build has timeout limits**: If dependency installation or TypeScript compilation exceeds platform limits, the build fails. Use a [local build](#local-build) with prebuilt dependencies for large projects.
- **Module initialization has time limits**: Node.js module loading and function indexing during startup are time-bound. Reduce top-level imports or use dynamic imports when possible.
