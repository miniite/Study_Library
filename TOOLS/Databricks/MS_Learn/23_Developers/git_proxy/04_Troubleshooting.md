---
id: "TOOLS/Databricks/MS_Learn/23_Developers/git_proxy/04_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/git-proxy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up private Git connectivity for Azure Databricks Git folders - Troubleshooting

[← Set up Git Server Proxy](<03_Set_up_Git_Server_Proxy.md>) · [Frequently asked questions →](<05_Frequently_asked_questions.md>) · section 4/5 of [Set up private Git connectivity for Azure Databricks Git folders](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about the Databricks Git server proxy for Git folders and how to configure your private Git repository to work with it.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/git-proxy](https://learn.microsoft.com/en-us/azure/databricks/repos/git-proxy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section covers common issues and how to diagnose them.

**Checklist for common problems**

Before you start diagnosing an error, confirm the following:

- Your proxy cluster is running with this [Git proxy server debug notebook](https://github.com/databricks/databricks-repos-proxy/blob/main/debug_git_proxy_jupyter.ipynb).
- You're a workspace administrator.

Run the rest of the debug notebook and capture the results. If you can't resolve the issue or don't see any failures reported, Databricks support can review the results. Export and send the debug notebook as a DBC archive if requested.

**Change your Git proxy configuration**

If your Git proxy service isn't working with the default configuration, set environment variables to support your network infrastructure.

Use the following environment variables to update the configuration for your Git proxy service:

| Environment variable | Format | Description |
| --- | --- | --- |
| `GIT_PROXY_ENABLE_SSL_VERIFICATION` | `true`/`false` | Set this to `false` if you are using a self-signed certificate for your private Git server. |
| `GIT_PROXY_CA_CERT_PATH` | File path (string) | Set this to the path to a CA certificate file used for SSL verification. Example: `/FileStore/myCA.pem` |
| `GIT_PROXY_HTTP_PROXY` | `https://<hostname>:<port #>` | Set this to the HTTPS URL for your network's firewall proxy for HTTP traffic. |
| `GIT_PROXY_CUSTOM_HTTP_PORT` | Port number (integer) | Set this to the port number assigned to your Git server's HTTP port. |

To set these environment variables:

1. Go to the **Compute** tab in your Azure Databricks workspace.
2. Select the compute configuration for your Git proxy service.
3. At the bottom of the **Configuration** pane, expand **Advanced** and select the **Spark** tab.
4. Add environment variables to the **Environment variables** field.

**Inspect logs on the proxy cluster**

The file at `/databricks/git-proxy/git-proxy.log` on the proxy cluster contains logs that are useful for debugging purposes.

The log file should start with `Data-plane proxy server binding to ('', 8000)…`. If it doesn't, the proxy server didn't start properly. Restart the cluster, or delete the cluster and run the enablement notebook again.

If the log file starts with this line, review the log statements that follow for each Git request initiated by Git operations in Databricks Git folders.

For example:

```
  do_GET: https://server-address/path/to/repo/info/refs?service=git-upload-pack 10.139.0.25 - - [09/Jun/2021 06:53:02] /
  "GET /server-address/path/to/repo/info/refs?service=git-upload-pack HTTP/1.1" 200`
```

Error logs written to this file can be useful to help you or Databricks Support debug issues.

**SSL certificate errors**

You might see the following error:

```
  https://git.consult-prodigy.com/Prodigy/databricks_test: Secure connection to https://git.consult-prodigy.com/Prodigy/databricks_test could not be established because of SSL problems
```

This often means you're using a repository that requires special SSL certificates. Check the `/databricks/git-proxy/git-proxy.log` file on the proxy cluster. If certificate validation failed, add the certificate authority to the system certificate chain:

1. Extract the root certificate using your [browser](https://daniel.haxx.se/blog/2018/11/07/get-the-ca-cert-for-curl/) or another method, and upload it to Databricks File System.
2. Edit the **Git folders Git Proxy** cluster to set the `GIT_PROXY_CA_CERT_PATH` environment variable to point to the root certificate file. See [Environment variables](<../../18_Compute/configure/_index.md>).

After you complete these steps, restart the cluster.
