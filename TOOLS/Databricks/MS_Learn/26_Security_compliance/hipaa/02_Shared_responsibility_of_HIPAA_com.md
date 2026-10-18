---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/hipaa/02_Shared_responsibility_of_HIPAA_com"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/hipaa"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# HIPAA - Shared responsibility of HIPAA compliance

[← HIPAA overview](<01_HIPAA_overview.md>) · [Regional support for features →](<03_Regional_support_for_features.md>) · section 2/3 of [HIPAA](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn about HIPAA compliance controls, including the compliance security profile, BAA requirements, and responsibilities for processing PHI data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/hipaa](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/hipaa); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

HIPAA compliance spans three major areas, each with different responsibilities. Although every party has numerous responsibilities, the following sections list the key responsibilities you share with Azure Databricks.

This section use the terminology *control plane* and *compute plane*, which are two main parts of Azure Databricks architecture:

- The Azure Databricks control plane includes the backend services that Azure Databricks manages in its own Azure account.
- The compute plane is where your data lake is processed. The classic compute plane includes a VNet in your Azure account, and clusters of compute resources to process your notebooks, jobs, and pro or classic SQL warehouses.

For more information, see [High-level architecture](<../../17_Architecture/high_level_architecture.md>).

You are solely responsible for verifying that sensitive information is never entered in customer-defined input fields, such as workspace names, compute resource names, tags, job names, job run names, network names, credential names, storage account names, and Git repository IDs or URLs. These fields might be stored, processed, or accessed outside the compliance boundary.

Important

- You are wholly responsible for ensuring your own compliance with all applicable laws and regulations. Information provided in Azure Databricks online documentation does not constitute legal advice, and you must consult your legal advisor for any questions regarding regulatory compliance.
- Azure Databricks does not support the use of preview features for the processing of PHI on the HIPAA on Azure platform, with the exception of the features listed in [Regional support for features](<03_Regional_support_for_features.md#regional-support-for-features>).

Key responsibilities of Microsoft include:

- Perform its obligations as a business associate under your BAA with Microsoft.
- Provide you VMs under your contract with Microsoft that support HIPAA compliance.

- Delete encryption keys and data when Azure Databricks releases the VM instances.

Key responsibilities of Azure Databricks include:

- Encrypt in-transit PHI data sent to or from the control plane.
- Encrypt PHI data at rest in the control plane.
- Use only instance types that are supported using the compliance security profile. Azure Databricks enforces this in both the workspace and API.
- Deprovision VM instances when you indicate in Azure Databricks (for example, through auto-termination or manual termination) so Azure can wipe them.

Key responsibilities of yours:

- Enable the compliance security profile on every workspace that processes PHI data.
- Configure your workspace to use either [customer-managed keys for managed services](<../customer_managed_keys.md>) or the [Store interactive notebook results in customer account](<../../25_Administration/notebook_results.md>) feature.
- Do not use preview features in Azure Databricks to process PHI, except those listed in [Regional support for features](<03_Regional_support_for_features.md#regional-support-for-features>).
- Follow security best practices, such as disabling unnecessary egress from the compute plane and using Azure Databricks [secrets](<../secrets/_index.md>) to store access keys for PHI.
- Enter into a business associate agreement with Microsoft to cover all data processed within the VNet where VM instances are deployed.
- Do not perform actions within a virtual machine that would violate HIPAA. For example, do not direct Azure Databricks to send unencrypted PHI to an endpoint.
- Verify all data that may contain PHI is encrypted at rest in any storage location the Azure Databricks platform interacts with. This includes setting encryption on workspace storage accounts during workspace creation. You are responsible for encryption and backups of this storage and all other data sources.
- Verify all data that may contain PHI is encrypted in transit between Azure Databricks and any connected data storage or external systems. For example, APIs used in notebooks must use encryption for all outbound connections.
