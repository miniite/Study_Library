---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sdk_javascript"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-javascript"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SDKs for JavaScript

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-javascript)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Databricks SDKs for JavaScript to automate Azure Databricks operations with typed clients for the Databricks REST API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-javascript](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-javascript); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Databricks SDKs for JavaScript is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). During Beta, Databricks recommends that you pin a dependency on the specific version of each Databricks SDKs for JavaScript package that your code depends on, for example in a project's `package.json` file.

Report issues in the [Databricks SDKs for JavaScript repository](https://github.com/databricks/sdk-js/issues) in GitHub.

Automate Azure Databricks operations and accelerate development with the [Databricks SDKs for JavaScript](https://github.com/databricks/sdk-js). These SDKs provide typed clients for the Databricks REST API. They have a *modular architecture*, with a separate npm package for each API (for example, `@databricks/sdk-postgres`). Install only the packages for the APIs that you use.

This page supplements the Databricks SDKs for JavaScript [README](https://github.com/databricks/sdk-js/blob/main/README.md) and [examples](https://github.com/databricks/sdk-js/tree/main/packages/examples).

## Requirements

To use the Databricks SDKs for JavaScript, your development machine must have:

- [Node.js](https://nodejs.org/en/download) and npm installed.
- Azure Databricks [authentication](#authentication) configured.

## Get started

1. Install the package for each API that you need. Each Databricks API is published as a separate package named `@databricks/sdk-<api>`. For example, to work with Postgres, run the following command from the root of your Node.js project:

   ```bash
   npm install @databricks/sdk-postgres
   ```
2. If it isn't already configured, set up your development machine for Azure Databricks [authentication](#authentication).
3. Import the client from the package's versioned subpath, and then call the API. The following TypeScript example lists your Postgres projects, using the default authentication described in [Authenticate](#authentication). List methods expose an `Iter` variant that pages through results transparently as you iterate:

   ```typescript
   import { PostgresClient } from '@databricks/sdk-postgres/v1';

   const client = new PostgresClient({});

   for await (const project of client.listProjectsIter({})) {
     console.log(project.name);
   }
   ```

For more runnable examples, including pagination, long-running operations, error handling, and authentication strategies, see the [examples](https://github.com/databricks/sdk-js/tree/main/packages/examples) folder in the Databricks SDKs for JavaScript repository in GitHub.

## Authenticate

By default, a client reads its configuration, including the host and credentials, from a [Databricks configuration profile](<config_profiles.md>) (`~/.databrickscfg`) and `DATABRICKS_*` environment variables. With those set, you do not need to pass any credentials in code, so for example:

```typescript
import { PostgresClient } from '@databricks/sdk-postgres/v1';

// Resolves the host and credentials from the DEFAULT profile and DATABRICKS_* environment variables.
const client = new PostgresClient({});
```

To configure credentials explicitly, import a helper from `@databricks/sdk-auth/credentials` and pass it as `credentials`. The following example configures Databricks personal access token authentication.

```typescript
import { PostgresClient } from '@databricks/sdk-postgres/v1';
import { newPatCredentials } from '@databricks/sdk-auth/credentials';

const client = new PostgresClient({
  host: 'https://my-company.databricks.com',
  credentials: newPatCredentials(MY_PAT_ENV_VAR),
});
```

The `@databricks/sdk-auth` package provides additional credential providers, including `newU2mCredentials` for user-to-machine (U2M) OAuth and `newM2mCredentials` for machine-to-machine (M2M) OAuth, as well as the default credential chain. For more information about Azure Databricks authentication, see [Databricks unified authentication](<unified_auth.md>).

## Packages

Each Databricks API is published as a separate package named `@databricks/sdk-<api>`. Import its client from the package's versioned subpath. For example, `@databricks/sdk-postgres/v1` exports `PostgresClient`.

For the full list of available API packages, see [Packages](https://github.com/databricks/sdk-js#packages) in the Databricks SDKs for JavaScript README.

### Shared packages

Three packages are shared by every API client and provide pieces that you import directly:

| Package | Description |
| --- | --- |
| `@databricks/sdk-core` | The HTTP client, configuration-profile resolution, logging, and API error types (`ApiError`). |
| `@databricks/sdk-auth` | Credential providers (`newPatCredentials`, `newU2mCredentials`, `newM2mCredentials`) and the default credential chain. |
| `@databricks/sdk-options` | The option types passed to clients and calls (`ClientOptions`, `CallOptions`). |

## Additional resources

- Databricks SDKs for JavaScript [README](https://github.com/databricks/sdk-js/blob/main/README.md)
- Databricks SDKs for JavaScript [examples](https://github.com/databricks/sdk-js/tree/main/packages/examples)
- [Databricks unified authentication](<unified_auth.md>)
