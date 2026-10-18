---
id: "TOOLS/Databricks/MS_Learn/19_Apps/deploy/01_Deployment_logic"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy a Databricks app - Deployment logic

[← overview](<_index.md>) · [Prepare for deployment →](<02_Prepare_for_deployment.md>) · section 1/7 of [Deploy a Databricks app](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Deploy a Azure Databricks app from a workspace folder or Git repository using the UI or CLI, then redeploy or roll back to a previous version.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Apps supports deploying applications that use either Python, Node.js, or a combination of both. This allows for flexible architectures, such as a Node.js frontend with a Python backend.

During deployment, the build process checks for a `package.json` file at the root of your app directory to determine whether Node.js is used. If present, it includes Node-specific build steps alongside Python steps. The deployment logic follows this pattern:

**If `package.json` is present**:

1. Install Node.js dependencies. If `pnpm-lock.yaml` is present, run `pnpm install --frozen-lockfile`; otherwise, run `npm install`. See [Define Node.js dependencies](<../dependencies/_index.md>).
2. Install Python dependencies:
   - If `requirements.txt` exists, run `pip install -r requirements.txt`
   - If `requirements.txt` doesn't exist and both `pyproject.toml` and `uv.lock` exist, run `uv sync` to install dependencies
3. Run the `build` script if one is defined in `package.json` (`npm run build` or `pnpm run build`).
4. Run the command specified in `app.yaml`. For `npm` apps, if no command is specified, Azure Databricks runs `npm run start`. `pnpm` apps must specify a command in `app.yaml`.

Note

For `npm` apps, if no command is specified in `app.yaml`, Azure Databricks executes `npm run start`, even if the app includes Python code. To run both Python and Node.js processes, define a custom `start` script that uses a tool like [`concurrently`](https://www.npmjs.com/package/concurrently) to launch both. For example: `concurrently "npm run start:node" "python my_app.py"`.

**If `package.json` is not present**:

1. Install Python dependencies:
   - If `requirements.txt` exists, run `pip install -r requirements.txt`
   - If `requirements.txt` doesn't exist and both `pyproject.toml` and `uv.lock` exist, run `uv sync` to install dependencies
2. Run the command specified in `app.yaml`, or `python <my-app>.py` if no command is specified
