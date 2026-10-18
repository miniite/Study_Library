---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/secure_your_azure_data_factory/05_Compliance_and_governance"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/secure-your-azure-data-factory"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secure your Azure Data Factory deployment - Compliance and governance

[← Logging and monitoring](<04_Logging_and_monitoring.md>) · [Backup and recovery →](<06_Backup_and_recovery.md>) · section 5/6 of [Secure your Azure Data Factory deployment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to secure Azure Data Factory, with best practices for network security, identity and access management, data protection, logging, governance, and recovery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/secure-your-azure-data-factory](https://learn.microsoft.com/en-us/azure/data-factory/secure-your-azure-data-factory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Governance controls help you enforce organizational standards consistently across your Data Factory deployments and keep your estate auditable.

- **Enforce standards with Azure Policy**: Assign built-in Azure Policy definitions for Data Factory to audit and enforce controls such as requiring customer-managed key encryption, using Key Vault to store linked-service secrets, and disabling public network access in favor of private links, so that noncompliant factories are flagged or blocked. For more information, see [Azure Policy built-in definitions for Data Factory](<../../14_Reference/policy_reference.md>).
- **Protect factories from accidental deletion with resource locks**: Apply a CanNotDelete or ReadOnly lock to production data factories and their resource groups so that pipelines, linked services, and integration runtimes can't be removed or altered inadvertently. For more information, see [Lock your resources to protect your infrastructure](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/management/lock-resources).
- **Organize and track factories with tags**: Apply resource tags to your data factories to support cost management, ownership, and governance reporting across environments. For more information, see [Use tags to organize your Azure resources](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/management/tag-resources).
