---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/12_EOS_SPARK_IMAGE"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - EOS\_SPARK\_IMAGE

[← DOCKER\_INVALID\_OS\_EXCEPTION](<11_DOCKER_INVALID_OS_EXCEPTION.md>) · [GLOBAL\_INIT\_SCRIPT\_FAILURE →](<13_GLOBAL_INIT_SCRIPT_FAILURE.md>) · section 12/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Databricks Runtime (DBR) version configured for the cluster has reached end of support (EOS).

**Example error message**

```
Spark image release__11.0.x-snapshot-cpu-ml-scala2.12__databricks-universe__head__[REDACTED]__format-2 does not exist with exit code 2
```

**Troubleshooting steps**

1. Check the DBR version in the cluster configuration.
2. Review the [Databricks Runtime release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/) for EOS dates.
3. Identify which DBR versions are currently supported.
4. Check whether notebooks or jobs have DBR version dependencies.

**Recommended fix**

Update the cluster configuration to use a supported Databricks Runtime version. Review compatibility requirements for libraries and code before deploying to production. Contact Databricks support if you need assistance with DBR migration.
