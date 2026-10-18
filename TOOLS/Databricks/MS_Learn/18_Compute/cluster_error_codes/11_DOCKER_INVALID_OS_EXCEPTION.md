---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/11_DOCKER_INVALID_OS_EXCEPTION"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - DOCKER\_INVALID\_OS\_EXCEPTION

[← DOCKER\_IMAGE\_PULL\_FAILURE](<10_DOCKER_IMAGE_PULL_FAILURE.md>) · [EOS\_SPARK\_IMAGE →](<12_EOS_SPARK_IMAGE.md>) · section 11/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The custom Docker container uses an operating system that is not supported for Databricks compute.

**Example error message**

```
Failed to launch container due to an invalid Docker OS. Please revisit your OS configuration.
```

**Troubleshooting steps**

1. Verify the base operating system in the custom Docker image.
2. Review Databricks documentation for supported container operating systems.
3. Check the cluster Docker image configuration for the correct image reference.

**Recommended fix**

Rebuild the Docker image using a supported operating system base image. Databricks recommends using a Databricks base image. Ubuntu and Alpine Linux are also supported.

For guidance on building a custom container image, see [Databricks Container Services for dedicated compute](<../custom_containers/_index.md>) or [Databricks Container Services for standard compute](<../custom_containers_standard/_index.md>).

Update the cluster configuration with the corrected image and retry the launch. Contact Databricks support if the OS should be supported.
