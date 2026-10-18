---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_office_365/02_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-office-365"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy from Microsoft 365 (Office 365) into Azure using Azure Data Factory or Synapse Analytics - Prerequisites

[← Supported capabilities](<01_Supported_capabilities.md>) · [Getting started →](<03_Getting_started.md>) · section 2/7 of [Copy from Microsoft 365 (Office 365) into Azure using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn how to copy and transform data from Microsoft 365 (Office 365) to supported sink data stores by using copy and mapping data flow activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-office-365](https://learn.microsoft.com/en-us/azure/data-factory/connector-office-365); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To copy and transform data from Microsoft 365 (Office 365) into Azure, you need to complete the following prerequisite steps:

- Your Microsoft 365 (Office 365) tenant admin must complete on-boarding actions as described [here](https://learn.microsoft.com/en-us/graph/data-connect-quickstart).
- Create and configure a Microsoft Entra web application in Microsoft Entra ID.  For instructions, see [Create a Microsoft Entra application](https://learn.microsoft.com/en-us/azure/data-factory/../active-directory/develop/howto-create-service-principal-portal#register-an-application-with-azure-ad-and-create-a-service-principal).
- Make note of the following values, which you use to define the linked service for Microsoft 365 (Office 365):
  - Tenant ID. For instructions, see [Get tenant ID](https://learn.microsoft.com/en-us/azure/data-factory/../active-directory/develop/howto-create-service-principal-portal#sign-in-to-the-application).
  - Application ID and Application key.  For instructions, see [Get application ID and authentication key](https://learn.microsoft.com/en-us/azure/data-factory/../active-directory/develop/howto-create-service-principal-portal#sign-in-to-the-application).
- Add the user identity who is making the data access request as the owner of the Microsoft Entra web application (from the Microsoft Entra web application > Settings > Owners > Add owner).
  - The user identity must be in the Microsoft 365 (Office 365) organization you're getting data from and must not be a Guest user.

## Approving new data access requests

If this is the first time you're requesting data for this context (a combination of which data table is being access, which destination account is the data being loaded into, and which user identity is making the data access request), you'll see the copy activity status as "In Progress", and only when you click into ["Details" link under Actions](<../copy_activity_overview/03_Configuration.md#monitoring>) will you see the status as "RequestingConsent".  A member of the data access approver group needs to approve the request in the Privileged Access Management before the data extraction can proceed.

Refer [here](https://learn.microsoft.com/en-us/graph/data-connect-faq#how-can-i-approve-pam-requests-via-microsoft-365-admin-portal) on how the approver can approve the data access request.
