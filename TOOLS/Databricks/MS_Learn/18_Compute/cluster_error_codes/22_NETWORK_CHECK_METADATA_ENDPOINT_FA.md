---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/22_NETWORK_CHECK_METADATA_ENDPOINT_FA"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - NETWORK\_CHECK\_METADATA\_ENDPOINT\_FAILURE / NETWORK\_CHECK\_METADATA\_ENDPOINT\_FAILURE\_DUE\_TO\_MISCONFIG

[← NETWORK\_CHECK\_DNS\_SERVER\_FAILURE / NETWORK\_CHECK\_DNS\_SERVER\_FAILURE\_DUE\_TO\_MISCONFIG](<21_NETWORK_CHECK_DNS_SERVER_FAILURE_N.md>) · [NETWORK\_CHECK\_MULTIPLE\_COMPONENTS\_FAILURE / NETWORK\_CHECK\_MULTIPLE\_COMPONENTS\_FAILURE\_DUE\_TO\_MISCONFIG →](<23_NETWORK_CHECK_MULTIPLE_COMPONENTS.md>) · section 22/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 22/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A pre-bootstrap network health check failed because the VM cannot reach the cloud provider's instance metadata service at the link-local address `169.254.169.254`. During bootstrap, the VM queries this service for its identity token and instance metadata. The check fails if any probed endpoint fails. Both error codes share the same underlying failure and troubleshooting guidance. `NETWORK_CHECK_METADATA_ENDPOINT_FAILURE_DUE_TO_MISCONFIG` is typically reported when the workspace has a history of similar network health check failures.

The `failed component(s)` line reports `metadata_endpoint`. The specific endpoint that failed is named by endpoint type in the failure detail. Possible endpoints are:

- `instance_id`: `http://169.254.169.254/metadata/instance/compute?api-version=2018-02-01`
- `identity`: `http://169.254.169.254/metadata/identity/oauth2/token` for the managed identity `dbmanagedidentity`

All Azure Instance Metadata Service requests require the `Metadata: true` header.

**Example error message**

```
Instance failed network health check before bootstrapping with fatal error: X_NHC_METADATA_ENDPOINT_UNREACHABLE
1 failed component(s): metadata_endpoint
Retryable: true
```

**Troubleshooting steps**

1. Review cluster event logs for the endpoint type in the failure detail.
2. Confirm that traffic to the link-local metadata address (`169.254.169.254`) is not blocked or redirected by a firewall, proxy, or user-defined route (UDR).
3. Check that no custom route table sends link-local traffic through an appliance that drops it.

**Recommended fix**

Ensure the instance metadata service at `169.254.169.254` is reachable from the compute plane subnets and is not intercepted by a firewall, proxy, or UDR. Retry the cluster launch, as metadata endpoint failures are often transient. Contact Azure Databricks support if the endpoint is reachable but the health check still fails.
