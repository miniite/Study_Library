---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/10_DOCKER_IMAGE_PULL_FAILURE"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - DOCKER\_IMAGE\_PULL\_FAILURE

[← DOCKER\_CONTAINER\_CREATION\_EXCEPTION](<09_DOCKER_CONTAINER_CREATION_EXCEPTIO.md>) · [DOCKER\_INVALID\_OS\_EXCEPTION →](<11_DOCKER_INVALID_OS_EXCEPTION.md>) · section 10/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The cluster failed to download the Docker image from the container registry due to network, authentication, or configuration issues.

**Example error message**

```
Failed to pull docker image: authentication required
```

**Troubleshooting steps**

1. Verify the Docker image name and tag are correct in the cluster configuration.
2. Check network connectivity to the container registry from the workspace.
3. Test registry access from a VM in the same network.
4. Verify authentication credentials for private registries.
5. Review node daemon logs for detailed error messages.

**Recommended fix**

Correct the Docker image configuration and verify authentication credentials. Ensure network rules allow access to the container registry.

For Azure Container Registry (ACR), configure service endpoints in your VNet.

Contact Databricks support if the configuration appears correct, but the issue persists.

## DOCKER\_IMAGE\_TOO\_LARGE\_FOR\_INSTANCE\_EXCEPTION

The Docker image size exceeds the available disk space on the selected instance type.

**Example error message**

```
Failed to launch container as the docker image is too large for the instance.
```

**Troubleshooting steps**

1. Check the Docker image size.
2. Review the instance type's disk capacity.
3. Identify unnecessary layers or files in the Docker image.
4. Check whether multiple large images are being used.

**Recommended fix**

Use an instance type with a larger disk capacity, optimize the Docker image by removing unnecessary files and layers, use multi-stage builds to reduce image size, or split functionality across multiple smaller images. Contact Databricks support for assistance with image optimization.
