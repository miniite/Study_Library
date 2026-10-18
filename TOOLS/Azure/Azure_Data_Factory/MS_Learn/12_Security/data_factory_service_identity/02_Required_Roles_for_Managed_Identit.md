---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/data_factory_service_identity/02_Required_Roles_for_Managed_Identit"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-factory-service-identity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managed identity for Azure Data Factory - Required Roles for Managed Identities

[← Overview](<01_Overview.md>) · [System-assigned managed identity →](<03_System_assigned_managed_identity.md>) · section 2/5 of [Managed identity for Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about using managed identities in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-factory-service-identity](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-service-identity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To effectively use managed identities in Azure Data Factory, specific roles must be assigned to ensure proper access and functionality. Below are the roles required:

- **System-Assigned Managed Identity**
   - **Reader Role**: This role is necessary to read the metadata of the resources.
   - **Contributor Role**: This role is required to manage the resources that the managed identity needs to access.

- **User-Assigned Managed Identity**
   - **Managed Identity Operator Role**: This role allows the management of the user-assigned managed identity.
   - **Reader Role**: This role is necessary to read the metadata of the resources.
   - **Contributor Role**: This role is required to manage the resources that the managed identity needs to access.

> **Note**
> - Users with the Data Factory Contributor role can create and run pipelines that use both the System‑assigned Managed Identity (SAMI) and any User‑assigned Managed Identities (UAMI) attached to the data factory. Those identities inherit all permissions already granted to them on external resources (for example, storage accounts, SQL databases, Key Vault, Fabric Lakehouse).
> - Please assign the Contributor role only to trusted principals and on the narrowest scope possible. Review and limit the permissions granted to the data factory’s managed identities, use least‑privilege RBAC on downstream resources, and regularly audit role assignments and activity logs.
