---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/cross_tenant_connections_to_azure_devops"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/cross-tenant-connections-to-azure-devops"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cross-tenant connections to Azure DevOps

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/cross-tenant-connections-to-azure-devops)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure connections to Azure DevOps in another tenant in Azure Data Factory
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/cross-tenant-connections-to-azure-devops](https://learn.microsoft.com/en-us/azure/data-factory/cross-tenant-connections-to-azure-devops); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This document covers a step-by-step guide for configuring Azure DevOps organization in another tenant than the Azure Data Factory.  This is useful for when your Azure DevOps isn't in the same tenant as the Azure Data Factory.

![Shows an architectural diagram of a connection from Azure Data Factory to Azure DevOps in another tenant.](<../_media/cross_tenant_architecture_diagram_0f3d8f.png>)

## Prerequisites

- You need to have an Azure DevOps organization in another tenant than your Azure Data Factory. 
- You should have a project in the above Azure DevOps tenant. 

## Step-by-step guide

1. Navigate in Azure Data Factory studio to _Manage hub_ &#8594; _Git configuration_ &#8594; _Configure_.

   ![Shows the Azure Data Factory Studio with the Git configuration blade selected.](<../_media/configure_git_08b3c0.png>)   

1. Select the _Cross tenant sign in_ option.

   ![Shows the repository configuration dialog with cross tenant sign in checked.](<../_media/cross_tenant_sign_in_95a472.png>)

1. Select **OK** in the _Cross tenant sign in_ dialog.

   ![Shows the confirmation dialog for cross tenant sign in.](<../_media/cross_tenant_sign_in_confirm_d166ce.png>)

1. Choose a different account to log in to Azure DevOps in the remote tenant.

   ![Shows the account selection dialog for choosing an account to connect to the remote Azure DevOps tenant.](<../_media/use_another_account_e3d956.png>)

1. After signing in, choose the directory.

   ![Shows the repository configuration dialog with the directory selection dropdown highlighted.](<../_media/choose_directory_56ffae.png>)

1. Choose the repository and configure it accordingly.

   ![Shows the repository configuration dialog.](<../_media/configure_repository_568926.png>)

## Appendix

While opening the Azure Data Factory in another tab or a new browser, use the first sign-in to log into to your Azure Data Factory user account.

You should see a dialog with the message _You don't have access to the VSTS repo associated with this factory._  Select **OK** to sign in with the cross-tenant account to gain access to Git through the Azure Data Factory.

![Shows the sign-in prompt to associate a VSTS repo with a cross-tenant Azure Data Factory.](<../_media/sign_in_with_account_with_repository_acc_823408.png>)
