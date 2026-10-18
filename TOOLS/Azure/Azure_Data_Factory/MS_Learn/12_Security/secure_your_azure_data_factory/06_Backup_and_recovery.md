---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/secure_your_azure_data_factory/06_Backup_and_recovery"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/secure-your-azure-data-factory"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secure your Azure Data Factory deployment - Backup and recovery

[← Compliance and governance](<05_Compliance_and_governance.md>) · [overview ↑](<_index.md>) · section 6/6 of [Secure your Azure Data Factory deployment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to secure Azure Data Factory, with best practices for network security, identity and access management, data protection, logging, governance, and recovery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/secure-your-azure-data-factory](https://learn.microsoft.com/en-us/azure/data-factory/secure-your-azure-data-factory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Backup and recovery are critical for ensuring that data and configurations in Azure Data Factory are protected and recoverable in case of failures or disasters.

- **Version control your factory with Git integration**: Connect your development data factory to Azure Repos or GitHub to version control pipelines, datasets, and linked services, track changes, and enable collaboration. Configure Git integration on development factories only; promote to test and production with CI/CD rather than Git. For more information, see [Source control in Azure Data Factory](<../../13_Authoring_Deployment_and_Scenarios/source_control/_index.md>).
- **Protect deployments with CI/CD**: Use Azure Resource Manager templates that capture your factory's configuration to promote changes across environments, guard production from accidental changes, and provide a deployable backup. For more information, see [Continuous integration and delivery in Azure Data Factory](<../../13_Authoring_Deployment_and_Scenarios/continuous_integration_delivery/_index.md>).

## Related content

- For scenario-based security considerations, see [Security considerations for data movement in Azure Data Factory](<../data_movement_security_considerations/_index.md>).
