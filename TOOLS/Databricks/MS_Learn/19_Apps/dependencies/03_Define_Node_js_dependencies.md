---
id: "TOOLS/Databricks/MS_Learn/19_Apps/dependencies/03_Define_Node_js_dependencies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/dependencies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage dependencies for a Databricks app - Define Node.js dependencies

[← Define Python dependencies with `uv`](<02_Define_Python_dependencies_with_uv.md>) · [Dependency installation and management →](<04_Dependency_installation_and_manage.md>) · section 3/4 of [Manage dependencies for a Databricks app](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Manage Python and Node.js dependencies for a Databricks app with requirements.txt, pyproject.toml, or package.json, and override pre-installed libraries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/dependencies](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/dependencies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To define Node.js libraries, include a `package.json` file in the root of your app. Azure Databricks supports both `npm` and `pnpm`, and selects the package manager based on the lock file you include:

- If `pnpm-lock.yaml` is present, the app uses `pnpm`. See [Use `pnpm`](#pnpm-dependencies).
- Otherwise, the app uses `npm`.
- If both `pnpm-lock.yaml` and `package-lock.json` are present, `pnpm` takes precedence.

For example, a `package.json` file for a React app using Vite might look like this:

```json
{
  "name": "react-fastapi-app",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "build": "npm run build:frontend",
    "build:frontend": "vite build frontend"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "typescript": "^5.0.0",
    "vite": "^5.0.0",
    "@vitejs/plugin-react": "^4.2.0",
    "@types/react": "^18.2.0",
    "@types/react-dom": "^18.2.0"
  }
}
```

Note

List all packages required for the build step under `dependencies`, not `devDependencies`. If you set `NODE_ENV=production` in your environment variables, the deployment process skips installing `devDependencies`.

### Use `pnpm`

To build with `pnpm`, include a `pnpm-lock.yaml` file alongside your `package.json`. Generate it by running `pnpm install` locally and include it in your app directory. Azure Databricks provides `pnpm` through [Corepack](https://nodejs.org/api/corepack.html).

Note the following requirements for `pnpm` apps:

- Dependencies install with `pnpm install --frozen-lockfile`, so `pnpm-lock.yaml` must stay in sync with `package.json`. If they drift, the build fails instead of updating the lock file. Regenerate the lock file with `pnpm install` after you change dependencies.
- You must specify the start command in `app.yaml`. Unlike `npm` apps, `pnpm` apps don't fall back to a default `start` script. See [Configure Databricks app execution with `app.yaml`](<../app_runtime.md>).

For `pnpm` workspace projects (where a `pnpm-workspace.yaml` file is present), some `app.yaml` commands run `pnpm` recursively. For example, a build or start step might run `pnpm -r run build`. These commands must call `corepack pnpm` instead of `pnpm` so that the nested commands resolve correctly.

## Avoid version conflicts

Follow these guidelines to avoid version conflicts:

- For `pip`-based apps, overriding pre-installed packages can cause compatibility issues if your specified version differs significantly from the pre-installed one.
- Always test your app to verify that package version changes don't introduce errors.
- Pinning explicit versions in `requirements.txt` helps maintain consistent app behavior across deployments.
- When using `uv`, include a `uv.lock` file for fully reproducible installs across deployments.
