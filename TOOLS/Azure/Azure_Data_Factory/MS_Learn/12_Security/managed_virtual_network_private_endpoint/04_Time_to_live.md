---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/managed_virtual_network_private_endpoint/04_Time_to_live"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/managed-virtual-network-private-endpoint"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Data Factory managed virtual network - Time to live

[← Interactive authoring](<03_Interactive_authoring.md>) · [Create a managed virtual network via Azure PowerShell →](<05_Create_a_managed_virtual_network_v.md>) · section 4/7 of [Azure Data Factory managed virtual network](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn about managed virtual network and managed private endpoints in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/managed-virtual-network-private-endpoint](https://learn.microsoft.com/en-us/azure/data-factory/managed-virtual-network-private-endpoint); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Copy activity

By default, every copy activity spins up a new compute based on the copy activity configuration. With managed virtual network enabled, the cold compute startup time takes a few minutes, and data movement can't start until it's complete. If your pipelines contain multiple sequential copy activities, or you have many copy activities in a foreach loop and can't run them all in parallel, you can enable a time to live (TTL) value in the Azure integration runtime configuration. Specifying a TTL value and the data integration unit (DIU) numbers required for the copy activity keeps the corresponding computes alive for a period of time after execution completes. If a new copy activity starts during the TTL time, it reuses the existing computes, and startup time is greatly reduced. After the second copy activity completes, the computes stay alive again for the TTL time.
You can select from the predefined compute sizes, ranging from small to medium to large. Alternatively, you can customize the compute size based on your requirements and real-time needs.

> **Note**
> Reconfiguring the DIU number doesn't affect the current copy activity execution. 

> **Note**
> The DIU measure of 2 DIU isn't supported for the Copy activity in a managed virtual network.

Data Factory uses the DIU that you select in TTL to run all copy activities. The size of the DIU isn't autoscaled according to actual needs, so you have to choose enough DIUs. 

> **Warning**
> Selecting too few DIUs to run many activities causes many activities to remain pending in the queue, which seriously affects the overall performance.

### Pipeline and external activity

Similar to copy, you can tailor the compute size and TTL duration according to your requirements. However, unlike copy, you can't disable pipeline and external TTL.

> **Note**
> Time to live (TTL) is only applicable to managed virtual network.

![Screenshot that shows the TTL configuration.](<../../_media/time_to_live_configuration_84fe85.png>)

Use the following table as a reference to determine the optimal number of nodes for running both pipelines and external activities.

| Activity type | Capacity |
| --------------------------- | --------------------------------------------- |
| Pipeline activity | Approximately 50 per node <br> Script activity and Lookup activity with SQL alwaysEncrypted tend to consume more resources compared to other pipeline activities, with the suggested number being around 4 per node |
| External activity | Approximately 800 per node |

### Comparison of different TTL

The following table lists the differences between the types of TTL:

| Feature | Interactive authoring | Copy compute scale | Pipeline & External compute scale |
| ----------------- | ---------- | -------- | --------------- |
| When to take effect |	Immediately after enablement | First activity execution | First activity execution |
| Can be disabled | Y | Y | N |
| Reserved compute is configurable | N | Y | Y |

> **Note**
> You can't enable TTL in default auto-resolve Azure integration runtime. You can create a new Azure integration runtime for it.

> **Note**
> When Copy, Pipeline, or External compute scale TTL is activated, reserved compute resources determine the billing. As a result, the activity output doesn't include the **billingReference**, as this value is exclusively relevant in non-TTL scenarios.
