---
id: "TOOLS/Databricks/MS_Learn/19_Apps/dependencies/04_Dependency_installation_and_manage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/dependencies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage dependencies for a Databricks app - Dependency installation and management

[← Define Node.js dependencies](<03_Define_Node_js_dependencies.md>) · [overview ↑](<_index.md>) · section 4/4 of [Manage dependencies for a Databricks app](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Manage Python and Node.js dependencies for a Databricks app with requirements.txt, pyproject.toml, or package.json, and override pre-installed libraries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/dependencies](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/dependencies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks installs libraries defined in `requirements.txt`, `pyproject.toml`, and `package.json` directly on the container running on your dedicated compute. You're responsible for managing and patching these dependencies.

You can specify libraries from multiple sources in your dependency files:

- Libraries downloaded from public repositories like PyPI and npm
- Private repositories that authenticate using credentials stored in Azure Databricks secrets
- Libraries stored in your `/Volumes/` directory (for example, `/Volumes/<catalog>/<schema>/<volume>/<path>`)

### Install from private repositories

To install packages from a private repository, configure environment variables for authentication. For example, set `PIP_INDEX_URL` to point to your private repository:

```yaml
env:
  - name: PIP_INDEX_URL
    valueFrom: my-pypi-secret
```

Your workspace network configuration must allow access to the private repository. See [Configure networking for Databricks Apps](<../networking/_index.md>).

### Use workspace-level default package repositories

If a workspace admin configures default package repositories for the workspace, apps in that workspace install Python and Node.js packages from the workspace-configured repositories instead of the public PyPI and npm registries. This lets app developers automatically inherit corporate package repository settings without duplicating configuration in each app, while still allowing per-app overrides.

To configure these workspace-level settings, see [Configure default package repositories](<../../25_Administration/default_package_repositories.md>).

#### Python packages

During the package installation phase of the build, Databricks Apps inherits the workspace settings for the following environment variables:

- `PIP_INDEX_URL`
- `PIP_EXTRA_INDEX_URL`
- `PIP_CERT`
- `UV_INDEX_URL`
- `UV_EXTRA_INDEX_URL`
- `SSL_CERT_FILE`

App-specific configuration takes precedence over the workspace defaults. If you set any of the preceding environment variables (except the certificate settings noted below) in your app's `app.yaml` file, the values in `app.yaml` override the workspace settings for that app.

Note

The `PIP_CERT` and `SSL_CERT_FILE` certificate settings always use the workspace-configured values and can't be overridden in `app.yaml`.

Warning

Test your apps after the workspace admin turns on the preview, and set `PIP_INDEX_URL` in `app.yaml` if you need to keep installing from a different index.

#### Node.js packages

When a workspace admin configures a default npm registry, Databricks Apps writes the workspace registry configuration to the app's `.npmrc` file during deployment. This lets apps install Node.js packages, including private packages, from the workspace-configured registry without each app storing its own registry URL or authentication token.

To use a different registry for a specific app, set the `NPMRC` environment variable in your app's `app.yaml` file to reference your own npm configuration. App-specific configuration takes precedence over the workspace defaults.

### Install wheel files from Unity Catalog volumes

To install Python packages from wheel files stored in Unity Catalog volumes:

1. Add the Unity Catalog volume as a resource to your app. See [Unity Catalog volume](<../uc_volumes.md>).
2. Reference the full wheel file path:
   - **Install with `pip`**

     Add the path directly to your `requirements.txt`:

     ```
     /Volumes/<catalog>/<schema>/<volume>/my_package-1.0.0-py3-none-any.whl
     ```
   - **Install with `uv`**

     Create a `uv-requirements.txt` file that contains the path, and include it in your app directory:

     ```
     /Volumes/<catalog>/<schema>/<volume>/my_package-1.0.0-py3-none-any.whl
     ```

Note

Environment variable references are not supported in `requirements.txt` or `uv-requirements.txt`. You must hard-code the full wheel file path.

To enhance security when accessing external package repositories, use serverless egress controls to restrict access to public repositories and configure private networking. See [Configure networking for Databricks Apps](<../networking/_index.md>).
