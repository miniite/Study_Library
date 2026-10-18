---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/azure_ssis_integration_runtime_standard_virtu/03_Configure_static_public_IP_address"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-standard-virtual-network-injection"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Standard virtual network injection method - Configure static public IP addresses

[← Select a subnet](<02_Select_a_subnet.md>) · [Configure a custom DNS server →](<04_Configure_a_custom_DNS_server.md>) · section 3/9 of [Standard virtual network injection method](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Learn how to configure a virtual network for standard injection of Azure-SSIS integration runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-standard-virtual-network-injection](https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-standard-virtual-network-injection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you want to bring your own static public IP addresses for the outbound traffic of Azure-SSIS IR while joining it to a virtual network, so you can allow them on your firewalls, make sure they meet the following requirements:

- Exactly two unused ones that are not already associated with other Azure resources should be provided. The extra one will be used when we periodically upgrade your Azure-SSIS IR. Note that one public IP address can't be shared among your active Azure-SSIS IRs.

- They should both be static ones of standard type. Refer to the [SKUs of public IP address](https://learn.microsoft.com/en-us/azure/data-factory/../virtual-network/ip-services/public-ip-addresses#sku) section for more details.

- They should both have a DNS name. If you haven't provided a DNS name when creating them, you can do so on Azure portal.

  ![Azure-SSIS IR](<../../_media/setup_publicipdns_name_36aa2a.png>)

- They and the virtual network should be under the same subscription and in the same region.
