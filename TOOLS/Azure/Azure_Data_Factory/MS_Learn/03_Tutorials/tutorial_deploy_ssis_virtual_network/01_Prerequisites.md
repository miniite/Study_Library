---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_deploy_ssis_virtual_network/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-virtual-network"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure Azure-SSIS integration runtime to join a virtual network - Prerequisites

[← overview](<_index.md>) · [Configure a virtual network →](<02_Configure_a_virtual_network.md>) · section 1/4 of [Configure Azure-SSIS integration runtime to join a virtual network](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to configure Azure-SSIS integration runtime to join a virtual network.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-virtual-network](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-virtual-network); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Azure-SSIS IR**: If you don't have one already, [create an Azure-SSIS IR via ADF UI](<../tutorial_deploy_ssis_packages_azure/_index.md>) first.

- **Virtual network**: If you don't have one already, [create a virtual network via Azure portal](https://learn.microsoft.com/en-us/azure/data-factory/../virtual-network/quick-create-portal) first. Make sure of the following:
  - There's no resource lock in your virtual network.
  - The user creating Azure-SSIS IR is granted the necessary role-based access control (RBAC) permissions to join your virtual network/subnet, see the [Select virtual network permissions](<../../08_Integration_Runtime_and_SSIS/azure_ssis_integration_runtime_express_virtua/_index.md>) section.

The following virtual network configurations aren't covered in this tutorial:

- If you use a static public IP address for Azure-SSIS IR.
- If you use your own domain name system (DNS) server.
- If you use a network security group (NSG).
- If you use user-defined routes (UDRs).

If you want to perform these optional steps, see the [Express virtual network injection method](<../../08_Integration_Runtime_and_SSIS/azure_ssis_integration_runtime_express_virtua/_index.md>) article.
