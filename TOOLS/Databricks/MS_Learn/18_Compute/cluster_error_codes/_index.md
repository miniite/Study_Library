---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes

**Learn page, split into 33 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes)

<!-- explainer:start -->
> **From Microsoft Learn** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article provides troubleshooting guidance for common cluster termination error codes. Use the error code from your [cluster event log](<../clusters_manage/_index.md>) to find the relevant cause and recommended fix.

## Sections (read in order)

1. [AZURE\_OPERATION\_NOT\_ALLOWED\_EXCEPTION + AZURE\_QUOTA\_EXCEEDED\_EXCEPTION](<01_AZURE_OPERATION_NOT_ALLOWED_EXCEPT.md>)
2. [BOOTSTRAP\_TIMEOUT\_DUE\_TO\_MISCONFIG](<02_BOOTSTRAP_TIMEOUT_DUE_TO_MISCONFIG.md>)
3. [CLOUD\_OPERATION\_CANCELLED](<03_CLOUD_OPERATION_CANCELLED.md>)
4. [CLOUD\_PROVIDER\_RESOURCE\_STOCKOUT](<04_CLOUD_PROVIDER_RESOURCE_STOCKOUT.md>)
5. [CLOUD\_PROVIDER\_RESOURCE\_STOCKOUT\_DUE\_TO\_MISCONFIG](<05_CLOUD_PROVIDER_RESOURCE_STOCKOUT_D.md>)
6. [CLOUD\_PROVIDER\_LAUNCH\_FAILURE](<06_CLOUD_PROVIDER_LAUNCH_FAILURE.md>)
7. [COMMUNICATION\_LOST](<07_COMMUNICATION_LOST.md>)
8. [CONTROL\_PLANE\_REQUEST\_FAILURE / CONTROL\_PLANE\_REQUEST\_FAILURE\_DUE\_TO\_MISCONFIG](<08_CONTROL_PLANE_REQUEST_FAILURE_CONT.md>)
9. [DOCKER\_CONTAINER\_CREATION\_EXCEPTION](<09_DOCKER_CONTAINER_CREATION_EXCEPTIO.md>)
10. [DOCKER\_IMAGE\_PULL\_FAILURE](<10_DOCKER_IMAGE_PULL_FAILURE.md>)
11. [DOCKER\_INVALID\_OS\_EXCEPTION](<11_DOCKER_INVALID_OS_EXCEPTION.md>)
12. [EOS\_SPARK\_IMAGE](<12_EOS_SPARK_IMAGE.md>)
13. [GLOBAL\_INIT\_SCRIPT\_FAILURE](<13_GLOBAL_INIT_SCRIPT_FAILURE.md>)
14. [HIVEMETASTORE\_CONNECTIVITY\_FAILURE](<14_HIVEMETASTORE_CONNECTIVITY_FAILURE.md>)
15. [INIT\_SCRIPT\_FAILURE](<15_INIT_SCRIPT_FAILURE.md>)
16. [INSTANCE\_UNREACHABLE / INSTANCE\_UNREACHABLE\_DUE\_TO\_MISCONFIG](<16_INSTANCE_UNREACHABLE_INSTANCE_UNRE.md>)
17. [INVALID\_ARGUMENT](<17_INVALID_ARGUMENT.md>)
18. [INVALID\_SPARK\_IMAGE](<18_INVALID_SPARK_IMAGE.md>)
19. [INVALID\_WORKER\_ENVIRONMENT](<19_INVALID_WORKER_ENVIRONMENT.md>)
20. [NETWORK\_CHECK\_CONTROL\_PLANE\_FAILURE / NETWORK\_CHECK\_CONTROL\_PLANE\_FAILURE\_DUE\_TO\_MISCONFIG](<20_NETWORK_CHECK_CONTROL_PLANE_FAILUR.md>)
21. [NETWORK\_CHECK\_DNS\_SERVER\_FAILURE / NETWORK\_CHECK\_DNS\_SERVER\_FAILURE\_DUE\_TO\_MISCONFIG](<21_NETWORK_CHECK_DNS_SERVER_FAILURE_N.md>)
22. [NETWORK\_CHECK\_METADATA\_ENDPOINT\_FAILURE / NETWORK\_CHECK\_METADATA\_ENDPOINT\_FAILURE\_DUE\_TO\_MISCONFIG](<22_NETWORK_CHECK_METADATA_ENDPOINT_FA.md>)
23. [NETWORK\_CHECK\_MULTIPLE\_COMPONENTS\_FAILURE / NETWORK\_CHECK\_MULTIPLE\_COMPONENTS\_FAILURE\_DUE\_TO\_MISCONFIG](<23_NETWORK_CHECK_MULTIPLE_COMPONENTS.md>)
24. [NETWORK\_CHECK\_NIC\_FAILURE](<24_NETWORK_CHECK_NIC_FAILURE.md>)
25. [NETWORK\_CHECK\_STORAGE\_FAILURE](<25_NETWORK_CHECK_STORAGE_FAILURE.md>)
26. [NETWORK\_CONFIGURATION\_FAILURE](<26_NETWORK_CONFIGURATION_FAILURE.md>)
27. [NPIP\_TUNNEL\_SETUP\_FAILURE](<27_NPIP_TUNNEL_SETUP_FAILURE.md>)
28. [RATE\_LIMITED](<28_RATE_LIMITED.md>)
29. [SPARK\_IMAGE\_DOWNLOAD\_FAILURE](<29_SPARK_IMAGE_DOWNLOAD_FAILURE.md>)
30. [SPARK\_IMAGE\_NOT\_FOUND](<30_SPARK_IMAGE_NOT_FOUND.md>)
31. [SPARK\_STARTUP\_FAILURE](<31_SPARK_STARTUP_FAILURE.md>)
32. [STORAGE\_DOWNLOAD\_FAILURE\_SLOW](<32_STORAGE_DOWNLOAD_FAILURE_SLOW.md>)
33. [SUBNET\_EXHAUSTED\_FAILURE](<33_SUBNET_EXHAUSTED_FAILURE.md>)
