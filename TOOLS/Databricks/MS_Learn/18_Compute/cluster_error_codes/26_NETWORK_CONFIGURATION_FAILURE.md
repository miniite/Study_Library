---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/26_NETWORK_CONFIGURATION_FAILURE"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - NETWORK\_CONFIGURATION\_FAILURE

[← NETWORK\_CHECK\_STORAGE\_FAILURE](<25_NETWORK_CHECK_STORAGE_FAILURE.md>) · [NPIP\_TUNNEL\_SETUP\_FAILURE →](<27_NPIP_TUNNEL_SETUP_FAILURE.md>) · section 26/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 26/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A network configuration error is preventing the proper setup of VMs or clusters. This code covers a general VM network setup error (for example, an incorrect route table).

It also covers two pre-bootstrap network health check cases where the VM reaches an endpoint, but the connection fails at the TLS or HTTP layer:

- An SSL error (typically from TLS inspection on a firewall or proxy), or
- An HTTP `401` (typically from workspace access restrictions such as Private Link or IP access lists).

These TLS and HTTP-authorization cases are not retryable, because a retry cannot succeed until the underlying configuration is corrected.

**Example error message (VM route table)**

```
Instance bootstrap failed command: AzureInvalidNic
Failure message: Azure instance did not set up route table correctly
```

**Example error message (SSL error from TLS inspection)**

```
Instance failed network health check before bootstrapping with fatal error: X_NHC_STORAGE_SSL_ERROR
2 failed component(s): internet storage
Retryable: false
```

**Example error message (workspace access restriction, HTTP 401)**

```
Instance failed network health check before bootstrapping with fatal error: X_NHC_CONTROL_PLANE_HTTP_ERROR
1 failed component(s): control_plane
Retryable: false
```

**Troubleshooting steps**

1. For general setup errors, review firewall and security group or network security group (NSG) rules, route tables, subnet configuration, IP address conflicts, and DNS settings.
2. If the detailed error message shows an SSL error, inspect any firewall, proxy, or TLS-inspection device on the path to the failed endpoint. From a VM in the same subnet, capture the TLS details:

   - `curl -vvv https://<fqdn>/`
   - `openssl s_client -showcerts -connect <fqdn>:443`

   Confirm the device is not intercepting TLS with its own certificate, supports the required TLS versions and ciphers, and is not resetting connections early.
3. If the detailed error message shows an HTTP `401`, check the workspace network access setting and any Private Link configuration. Verify that the workspace hostname resolves to the private endpoint IP (with Private Link) or that the compute plane's public IP is permitted by the IP access list (with public access).

**Recommended fix**

- For general setup errors, correct the route table, security group or NSG rules, subnet CIDR ranges, and DNS configuration based on the specific error.
- For SSL errors, configure TLS inspection correctly for the Azure Databricks storage and control plane endpoints, or bypass inspection for them.
- For `401` errors, align the workspace access mode with your network path (private endpoint or allowed public IP). Retry the cluster after making changes.

Contact Azure Databricks support if the configuration appears correct but the failure persists.
