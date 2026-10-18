---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/cloud_services"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-services/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to external cloud services using Unity Catalog

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-services/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Unity Catalog to govern access to cloud services from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-services/](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-services/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how Unity Catalog governs access to non-storage cloud services and provides links to pages that explain how to enable access to cloud services from Azure Databricks.

To enable and govern access to external services:

1. You create a *service credential* object in Unity Catalog. A service credential encapsulates a long-term cloud credential that grants access to such services.
2. You control access to the service credential using Unity Catalog privileges.
3. Privileged users or service principals reference that service credential in code that calls the external service.

This is preferable to passing credentials directly in your code, attaching credentials directly to a compute resource, or using Databricks secrets, because it allows you to restrict and track access using Unity Catalog privilege management and audit logging.

Service credentials are not intended for governing access to cloud storage that is used as a Unity Catalog managed storage location or external storage location. For those use cases, use a storage credential. See [Connect to cloud object storage using Unity Catalog](<cloud_storage/_index.md>).

## Additional resources

- [Create service credentials](<service_credentials.md>)
- [Manage service credentials](<manage_service_credentials.md>)
- [Use Unity Catalog service credentials to connect to external cloud services](<use_service_credentials.md>)
