---
id: "TOOLS/Databricks/MS_Learn/23_Developers/serverless_private_git"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/serverless-private-git"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure Databricks Serverless Private Git

**Learn page** · `get-started` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/repos/serverless-private-git)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Databricks Serverless Private Git
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/serverless-private-git](https://learn.microsoft.com/en-us/azure/databricks/repos/serverless-private-git); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Databricks Serverless Private Git is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Compute and networking costs apply when serverless compute resources connect to external resources. See [Understand Databricks networking costs](<../26_Security_compliance/cost_management.md>) for billing details.

Databricks Serverless Private Git lets you connect a Databricks workspace to a private Git server using serverless compute and Azure Private Link. A Git server is private if internet users can't access it.

The following diagram illustrates the overall system architecture:

![Databricks serverless private Git architecture](<../_media/azure_system_architecture_6e12a9_ff979f.png>)

## Why use Serverless Private Git?

Compared to [Git server proxy](<git_proxy/_index.md>), Serverless Private Git offers the following advantages:

- Serverless Private Git acquires serverless compute only when it receives a Git request, and it can be inactive when not in use. In contrast, the Git proxy requires the proxy cluster to be active when the user submits a Git request.
- Serverless Private Git uses Azure Private Link to securely connect to the private Git instance.

## Requirements

- Enable serverless compute for the workspace.
- Place the private Git server in the same Azure VNet as the Standard Load Balancer.
- Ensure the private Git server has a signed certificate and valid HTTPS fully qualified domain name (FQDN).
- Configure the VNet with a Standard Load Balancer (SLB) for the Private Link service.

## Set up Serverless Private Git

1. Follow the steps to [Configure private connectivity to resources in your VNet](<../26_Security_compliance/pl_to_internal_network.md>). This allows you to create an Azure Private Link connection from Serverless to backends in your network behind an SLB.
2. Create a network connectivity configuration (NCC) to configure egress to a standard load balancer.
   - You can configure only one NCC per workspace for private Git. If the workspace connects to multiple private Git servers, they must all use the same NCC.
   - For NCC limitations, such as regional limits and workspace attachment limits, see [What is a network connectivity configuration (NCC)?](<../26_Security_compliance/serverless_network_security.md#ncc>).

![Azure network connectivity configuration](<../_media/git_ncc_pl_8986ba_8fd399.png>)

3. Obtain an account API token using a [service principal with account-level access](<oauth_m2m/_index.md>).

```bash
curl --location 'https://accounts.azuredatabricks.net/oidc/accounts/{accountid}/v1/token' \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'client_id=SP_CLIENT_ID_HERE' \
  --data-urlencode 'grant_type=client_credentials' \
  --data-urlencode 'scope=2ff814a6-3304-4ab8-85cb-cd0e6f879c1d/.default' \
  --data-urlencode 'client_secret=SP_CLIENT_SECRET_HERE'
```

The response contains an access token:

```json
{ "access_token": "...", "scope": "all-apis", "token_type": "Bearer", "expires_in": 3600 }
```

Alternatively, you can use a Microsoft Entra ID access token:

```bash
BEARER_TOKEN=$(az account get-access-token --resource \
  2ff814a6-3304-4ab8-85cb-cd0e6f879c1d --query "accessToken" -o tsv)
```

4. Add a private endpoint rule to define DNS logic using the API.

In the example, specify the following:

- Account ID
- NCC ID
- Account OAuth Token
- Private Link service fesource ID
- Git server’s FQDN in the `domain_name` list

```bash
curl --location 'https://accounts.azuredatabricks.net/api/2.0/accounts/{accountid}/network-connectivity-configs/{nccid}/private-endpoint-rules' \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Bearer BEARER_TOKEN' \
  --data '{
    "resource_id": "/subscriptions/3f262328b/resourceGroups/rg/providers/Microsoft.Network/privateLinkServices/example",
    "domain_names": ["git-server.contoso.com"]
  }'
```

The response contains the private endpoint rule details:

```json
{
  "rule_id": "843ba2e5-bbbb-bbbb-bbbb-7f0d55555215",
  "network_connectivity_config_id": "5a9bdc5f-c43d-41cd-9a6d-1b653e20c7d2",
  "resource_id": "/subscriptions/3f262328b/resourceGroups/rg/providers/Microsoft.Network/privateLinkServices/example",
  "endpoint_name": "databricks-5a9bdc5f-c43d-41cd-9a6d-1b653e20c7d2-pe-99cbbac3",
  "connection_state": "PENDING",
  "creation_time": 1740000647980,
  "updated_time": 1740000647949,
  "domain_names": ["git-server.contoso.com"]
}
```

5. Wait a few minutes after setting up the NCC private endpoint rules. The NCC displays the private endpoint rule with a pending status.
6. Approve the pending private endpoint connection in the Private Link service you configured in Step 1.

![Private endpoint connections](<../_media/private_endpoint_connections_553d90_a62fdb.png>)

7. Return to the NCC inside the account console and check that it was established.
8. Perform a Git operation in the workspace. A UI indicator confirms that Serverless Private Git is active. The indicator might take a few seconds to appear while serverless compute starts.

After you configure it, Serverless Private Git takes precedence over other forms of private Git connectivity you already provisioned, such as classic Git proxy. If you have a classic Git proxy cluster running, terminate it after setting up Serverless Private Git.

## Additional configurations

Customize Git operations using a configuration file.

1. Create a configuration file at `/Workspace/.git_settings/config.json` following the specification below.
2. Grant all Git users View permissions to the configuration file and any CA certificate files it references.
3. Validate connectivity to the Git remote by performing a Git operation, such as cloning a Git folder.
4. The system can take up to one minute to apply configuration file changes.

## Top-level config file structure

```json
{
  "default": { ... },  // Optional global settings
  "remotes": [ ... ]   // Optional list of per-remote settings
}
```

### `default` section (optional)

Global defaults apply to all Git operations unless a specific remote overrides them.

| Field | Type | Required | Default Value | Description |
| --- | --- | --- | --- | --- |
| `sslVerify` | boolean | No | true | Whether to verify SSL certificates. |
| `caCertPath` | string | No | "" (empty) | Workspace path to a custom CA certificate. |
| `httpProxy` | string | No | "" (empty) | HTTP proxy to route Git traffic through. |
| `customHttpPort` | integer | No | Unspecified | Custom HTTP port of the Git server. |

### `remotes` section (optional)

A list of objects defining settings for individual remote Git servers. These settings override the `default` block on a per-remote basis.

| Field | Type | Required | Default Value | Description |
| --- | --- | --- | --- | --- |
| urlPrefix | string | Yes | — | Prefix to match Git remote URLs. |
| sslVerify | boolean | No | true | Whether to verify SSL certificates. |
| caCertPath | string | No | "" (empty) | Workspace path to a custom CA certificate path for this remote. |
| httpProxy | string | No | "" (empty) | HTTP proxy to route Git traffic through. |
| customHttpPort | integer | No | Unspecified | Custom HTTP port of the Git server. |

### Example configuration with no remote-specific configuration

```json
{
  "default": {
    "sslVerify": false
  }
}
```

### Full configuration example

```json
{
  "default": {
    "sslVerify": true,
    "caCertPath": "/Workspace/my_ca_cert.pem",
    "httpProxy": "https://git-proxy-server.company.com",
    "customHttpPort": "8080"
  },
  "remotes": [
    {
      "urlPrefix": "https://my-private-git.company.com/",
      "caCertPath": "/Workspace/my_ca_cert_2.pem"
    },
    {
      "urlPrefix": "https://another-git-server.com/project.git",
      "sslVerify": false
    }
  ]
}
```

## Notes

- The `default` section must be at least partially present.
- The `remotes` section is optional. If included, each entry must include a `urlPrefix` field.
- Unspecified fields use their default values.
- Unknown fields are ignored.

## Limitations

- Serverless proxy logs aren't available.
- Serverless Private Git is available only in Azure serverless regions.
