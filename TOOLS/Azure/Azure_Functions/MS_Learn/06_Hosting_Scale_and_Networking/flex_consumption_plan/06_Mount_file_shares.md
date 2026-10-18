---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_plan/06_Mount_file_shares"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Flex Consumption plan hosting - Mount file shares

[← Scale-out rate](<05_Scale_out_rate.md>) · [Deployment →](<07_Deployment.md>) · section 6/10 of [Azure Functions Flex Consumption plan hosting](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - Running your function code in the Azure Functions Flex Consumption plan provides virtual network integration, dynamic scale (to zero), and reduced cold starts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Flex Consumption lets you mount Azure Files shares as local directories in your function app. Mounting is useful when you need to:

+ **Keep large binaries out of your deployment**: Mount executables like ffmpeg instead of packaging them, so you keep deployments small and cold starts fast.
+ **Share reference data across instances**: All instances read ML models, lookup tables, or corpus data from the same share without per-request downloads.
+ **Share files between apps**: A producer app writes and a consumer app reads from the same mount.

Only Server Message Block (SMB) shares are supported (NFS isn't available). Mounts authenticate by using a storage account access key. For more information, see [Choose a file access strategy](https://learn.microsoft.com/en-us/azure/azure-functions/concept-file-access-options).

To learn how to configure storage mounts, see [Mount file shares](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/08_Mount_file_shares.md#mount-file-shares>).
