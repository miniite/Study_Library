---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_configure_shir_for_log_analytics_colle/01_Prerequisites_Objectives_and_scena"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-configure-shir-for-log-analytics-collection"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure the self-hosted integration runtime (SHIR) for log analytics collection - Prerequisites + Objectives and scenarios

[← overview](<_index.md>) · [Configure event log and performance counter capture →](<02_Configure_event_log_and_performanc.md>) · section 1/3 of [Configure the self-hosted integration runtime (SHIR) for log analytics collection](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - This article describes how to instrument the self-hosted integration runtime for log analytics collection.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-configure-shir-for-log-analytics-collection](https://learn.microsoft.com/en-us/azure/data-factory/how-to-configure-shir-for-log-analytics-collection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

An available Log Analytics workspace is required for this approach. We recommended you note down the workspace ID and authentication Key of your Log Analytics workspace as you might need it for certain scenarios. This solution will increase the data that will be sent to the Log Analytics workspace and will have a small impact on overall cost. Read on for details on how to keep the amount of data to a minimum.

Centralize the events and the performance counter data to your Log Analytics workspace, first the virtual machine hosting the SHIR must be appropriately instrumented. Choose between two main scenarios below.

### Instrumenting on-premises virtual machines

The article [Install Log Analytics agent on Windows computers](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/agent-windows) describes how to install the client on a virtual machine typically hosted on-premises. This can be either a physical server or a virtual machine hosted on a customer managed hypervisor. As mentioned in the prerequisite section, when installing the Log Analytics agent, you'll have to provide the Log Analytics workspace ID and Workspace Key to finalize the connection.

### Instrument Azure virtual machines

The recommended approach to instrument an Azure virtual machine based SHIR is to use virtual machine insights as described in the article [Enable VM insights overview](https://learn.microsoft.com/en-us/azure/azure-monitor/vm/vminsights-enable-overview).  There are multiple ways to configure the Log Analytics agent when the SHIR is hosted in an Azure virtual machine. All the options are described in the article [Log Analytics agent overview](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/log-analytics-agent#installation-options).
