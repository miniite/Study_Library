---
id: "TOOLS/Databricks/MS_Learn/23_Developers/nodejs_sql_driver/02_Authentication"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL Driver for Node.js - Authentication

[← Requirements](<01_Requirements.md>) · [Set User-Agent →](<03_Set_User_Agent.md>) · section 2/13 of [Databricks SQL Driver for Node.js](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/13)** - Demonstrates how to use the Databricks SQL Driver for Node.js, a Node.js library that allows you to run SQL commands on Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/nodejs-sql-driver); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Databricks SQL Driver for Node.js supports the following Azure Databricks authentication types:

- [Databricks personal access token authentication](#auth-pat)
- [Microsoft Entra ID token authentication](#auth-entra)
- [OAuth machine-to-machine (M2M) authentication](#auth-m2m)
- [OAuth user-to-machine (U2M) authentication](#auth-u2m)

The Databricks SQL Driver for Node.js does not yet support the following Azure Databricks authentication types:

- [Authenticate with Azure managed identities](<../azure_mi/_index.md>)
- [Authenticate with Microsoft Entra service principals](<../azure_sp/_index.md>)
- [Authenticate with the Azure CLI](<../azure_cli/_index.md>)

Note

As a security best practice, you should not hard code connection variable values into your code. Instead, you should retrieve these connection variable values from a secure location. For example, the code snippets and examples in this article use environment variables.

### Databricks personal access token authentication

To use the Databricks SQL Driver for Node.js with authentication, you must first create an Azure Databricks personal access token. For details on this step, see [Create personal access tokens for workspace users](<../pat/_index.md>).

To authenticate the Databricks SQL Driver for Node.js, use the following code snippet. This snippet assumes that you have set the following environment variables:

- `DATABRICKS_SERVER_HOSTNAME`set to the **Server Hostname** value for your cluster or SQL warehouse.
- `DATABRICKS_HTTP_PATH`, set to **HTTP Path** value for your cluster or SQL warehouse.
- `DATABRICKS_TOKEN`, set to the Azure Databricks personal access token.

To set environment variables, see your operating system's documentation.

#### JavaScript

```javascript
const { DBSQLClient } = require('@databricks/sql');

const serverHostname = process.env.DATABRICKS_SERVER_HOSTNAME;
const httpPath = process.env.DATABRICKS_HTTP_PATH;
const token = process.env.DATABRICKS_TOKEN;

if (!token || !serverHostname || !httpPath) {
  throw new Error(
    'Cannot find Server Hostname, HTTP Path, or ' +
      'personal access token. ' +
      'Check the environment variables DATABRICKS_SERVER_HOSTNAME, ' +
      'DATABRICKS_HTTP_PATH, and DATABRICKS_TOKEN.',
  );
}

const client = new DBSQLClient();
const connectOptions = {
  token: token,
  host: serverHostname,
  path: httpPath,
};

client.connect(connectOptions);
// ...
```

#### TypeScript

```typescript
import { DBSQLClient } from '@databricks/sql';

const serverHostname: string = process.env.DATABRICKS_SERVER_HOSTNAME || '';
const httpPath: string = process.env.DATABRICKS_HTTP_PATH || '';
const token: string = process.env.DATABRICKS_TOKEN || '';

if (token == '' || serverHostname == '' || httpPath == '') {
  throw new Error(
    'Cannot find Server Hostname, HTTP Path, or personal access token. ' +
      'Check the environment variables DATABRICKS_SERVER_HOSTNAME, ' +
      'DATABRICKS_HTTP_PATH, and DATABRICKS_TOKEN.',
  );
}

const client: DBSQLClient = new DBSQLClient();
const connectOptions = {
  token: token,
  host: serverHostname,
  path: httpPath,
};

client.connect(connectOptions);
// ...
```

### OAuth user-to-machine (U2M) authentication

Databricks SQL Driver for Node.js versions 1.8.0 and above support [OAuth user-to-machine (U2M) authentication](<../oauth_u2m/_index.md>).

To authenticate the Databricks SQL Driver for Node.js with OAuth U2M authentication, use the following code snippet. This snippet assumes that you have set the following environment variables:

- `DATABRICKS_SERVER_HOSTNAME`set to the **Server Hostname** value for your cluster or SQL warehouse.
- `DATABRICKS_HTTP_PATH`, set to **HTTP Path** value for your cluster or SQL warehouse.

To set environment variables, see your operating system's documentation.

#### JavaScript

```javascript
const { DBSQLClient } = require('@databricks/sql');

const serverHostname = process.env.DATABRICKS_SERVER_HOSTNAME;
const httpPath = process.env.DATABRICKS_HTTP_PATH;

if (!serverHostname || !httpPath) {
  throw new Error(
    'Cannot find Server Hostname or HTTP Path. ' +
      'Check the environment variables DATABRICKS_SERVER_HOSTNAME ' +
      'and DATABRICKS_HTTP_PATH.',
  );
}

const client = new DBSQLClient();
const connectOptions = {
  authType: 'databricks-oauth',
  azureTenantId: '<tenant-id>',
  useDatabricksOAuthInAzure: true,
  host: serverHostname,
  path: httpPath,
};

client.connect(connectOptions);
// ...
```

#### TypeScript

```typescript
import { DBSQLClient } from '@databricks/sql';

const serverHostname: string = process.env.DATABRICKS_SERVER_HOSTNAME || '';
const httpPath: string = process.env.DATABRICKS_HTTP_PATH || '';

if (serverHostname == '' || httpPath == '') {
  throw new Error(
    'Cannot find Server Hostname or HTTP Path. ' +
      'Check the environment variables DATABRICKS_SERVER_HOSTNAME ' +
      'and DATABRICKS_HTTP_PATH.',
  );
}

const client: DBSQLClient = new DBSQLClient();
const connectOptions = {
  authType: 'databricks-oauth',
  azureTenantId: '<tenant-id>',
  useDatabricksOAuthInAzure: true,
  host: serverHostname,
  path: httpPath,
};

client.connect(connectOptions);
// ...
```

### OAuth machine-to-machine (M2M) authentication

Databricks SQL Driver for Node.js versions 1.8.0 and above support [OAuth machine-to-machine (U2M) authentication](<../oauth_m2m/_index.md>).

To use the Databricks SQL Driver for Node.js with OAuth M2M authentication, you must do the following:

1. Create an Azure Databricks service principal in your Azure Databricks workspace, and create an OAuth secret for that service principal.

   To create the service principal and its OAuth secret, see [Authorize service principal access to Azure Databricks with OAuth](<../oauth_m2m/_index.md>). Make a note of the service principal's **UUID** or **Application ID** value, and the **Secret** value for the service principal's OAuth secret.
2. Give the service principal access to your cluster or warehouse. See [Compute permissions](<../../18_Compute/clusters_manage/_index.md>) or [Manage a SQL warehouse](<../../18_Compute/create/_index.md>).

To authenticate the Databricks SQL Driver for Node.js, use the following code snippet. This snippet assumes that you have set the following environment variables:

- `DATABRICKS_SERVER_HOSTNAME`set to the **Server Hostname** value for your cluster or SQL warehouse.
- `DATABRICKS_HTTP_PATH`, set to **HTTP Path** value for your cluster or SQL warehouse.
- `DATABRICKS_CLIENT_ID`, set to the service principal's **UUID** or **Application ID** value.
- `DATABRICKS_CLIENT_SECRET`, set to the **Secret** value for the service principal's OAuth secret.

To set environment variables, see your operating system's documentation.

#### JavaScript

```javascript
const { DBSQLClient } = require('@databricks/sql');

const serverHostname = process.env.DATABRICKS_SERVER_HOSTNAME;
const httpPath = process.env.DATABRICKS_HTTP_PATH;
const clientId = process.env.DATABRICKS_CLIENT_ID;
const clientSecret = process.env.DATABRICKS_CLIENT_SECRET;

if (!serverHostname || !httpPath || !clientId || !clientSecret) {
  throw new Error(
    'Cannot find Server Hostname, HTTP Path, or ' +
      'service principal ID or secret. ' +
      'Check the environment variables DATABRICKS_SERVER_HOSTNAME, ' +
      'DATABRICKS_HTTP_PATH, DATABRICKS_CLIENT_ID, and ' +
      'DATABRICKS_CLIENT_SECRET.',
  );
}

const client = new DBSQLClient();
const connectOptions = {
  authType: 'databricks-oauth',
  azureTenantId: '<tenant-id>',
  useDatabricksOAuthInAzure: true,
  host: serverHostname,
  path: httpPath,
  oauthClientId: clientId,
  oauthClientSecret: clientSecret,
};

client.connect(connectOptions);
// ...
```

#### TypeScript

```typescript
import { DBSQLClient } from '@databricks/sql';

const serverHostname: string = process.env.DATABRICKS_SERVER_HOSTNAME || '';
const httpPath: string = process.env.DATABRICKS_HTTP_PATH || '';
const clientId: string = process.env.DATABRICKS_CLIENT_ID || '';
const clientSecret: string = process.env.DATABRICKS_CLIENT_SECRET || '';

if (serverHostname == '' || httpPath == '' || clientId == '' || clientSecret == '') {
  throw new Error(
    'Cannot find Server Hostname, HTTP Path, or ' +
      'service principal ID or secret. ' +
      'Check the environment variables DATABRICKS_SERVER_HOSTNAME, ' +
      'DATABRICKS_HTTP_PATH, DATABRICKS_CLIENT_ID, and ' +
      'DATABRICKS_CLIENT_SECRET.',
  );
}

const client: DBSQLClient = new DBSQLClient();
const connectOptions = {
  authType: 'databricks-oauth',
  azureTenantId: '<tenant-id>',
  useDatabricksOAuthInAzure: true,
  host: serverHostname,
  path: httpPath,
  oauthClientId: clientId,
  oauthClientSecret: clientSecret,
};

client.connect(connectOptions);
// ...
```

### Microsoft Entra ID token authentication

To use the Databricks SQL Driver for Node.js with Microsoft Entra ID token authentication, you must provide the Databricks SQL Driver for Node.js with the Microsoft Entra ID token. To create a Microsoft Entra ID access token, do the following:

- For an Azure Databricks user, you can use the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli). See [Get Microsoft Entra ID tokens manually](<../aad_token_manual/_index.md>).
- For a Microsoft Entra ID service principal, see [Get tokens for service principals](<../aad_token_manual/02_Get_tokens_for_service_principals.md#get-tokens-for-service-principals>). To create a Microsoft Entra ID managed service principal, see [Service principals](<../../25_Administration/service_principals.md>).

Microsoft Entra ID tokens have a default lifetime of about 1 hour. To create a new Microsoft Entra ID token, repeat this process.

To authenticate the Databricks SQL Driver for Node.js, use the following code snippet. This snippet assumes that you have set the following environment variables:

- `DATABRICKS_SERVER_HOSTNAME`set to the **Server Hostname** value for your cluster or SQL warehouse.
- `DATABRICKS_HTTP_PATH`, set to **HTTP Path** value for your cluster or SQL warehouse.
- `DATABRICKS_TOKEN`, set to the Microsoft Entra ID token.

To set environment variables, see your operating system's documentation.

#### JavaScript

```javascript
const { DBSQLClient } = require('@databricks/sql');

const serverHostname = process.env.DATABRICKS_SERVER_HOSTNAME;
const httpPath = process.env.DATABRICKS_HTTP_PATH;
const token = process.env.DATABRICKS_TOKEN;

if (!token || !serverHostname || !httpPath) {
  throw new Error(
    'Cannot find Server Hostname, HTTP Path, or ' +
      '<ms-entra-id> token. ' +
      'Check the environment variables DATABRICKS_SERVER_HOSTNAME, ' +
      'DATABRICKS_HTTP_PATH, and DATABRICKS_TOKEN.',
  );
}

const client = new DBSQLClient();
const connectOptions = {
  token: token,
  host: serverHostname,
  path: httpPath,
};

client.connect(connectOptions);
// ...
```

#### TypeScript

```typescript
import { DBSQLClient } from '@databricks/sql';

const serverHostname: string = process.env.DATABRICKS_SERVER_HOSTNAME || '';
const httpPath: string = process.env.DATABRICKS_HTTP_PATH || '';
const token: string = process.env.DATABRICKS_TOKEN || '';

if (token == '' || serverHostname == '' || httpPath == '') {
  throw new Error(
    'Cannot find Server Hostname, HTTP Path, or ' +
      '<ms-entra-id> token. ' +
      'Check the environment variables DATABRICKS_SERVER_HOSTNAME, ' +
      'DATABRICKS_HTTP_PATH, and DATABRICKS_TOKEN.',
  );
}

const client: DBSQLClient = new DBSQLClient();
const connectOptions = {
  token: token,
  host: serverHostname,
  path: httpPath,
};

client.connect(connectOptions);
// ...
```
