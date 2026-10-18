---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/volumes/02_Managed_versus_external_volumes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/volumes/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are Unity Catalog volumes? - Managed versus external volumes

[← Use cases for volumes](<01_Use_cases_for_volumes.md>) · [Path for accessing files in a volume →](<03_Path_for_accessing_files_in_a_volu.md>) · section 2/5 of [What are Unity Catalog volumes?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how Unity Catalog volumes govern access to non-tabular data, with managed and external options for different storage needs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/volumes/](https://learn.microsoft.com/en-us/azure/databricks/volumes/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Managed and external volumes provide nearly identical experiences when using Azure Databricks tools, UIs, and APIs. The main differences relate to storage location, lifecycle, and control:

| Feature | Managed volumes | External volumes |
| --- | --- | --- |
| Storage location | Created inside the UC-managed storage for the schema | Registered against an existing cloud object storage path |
| Data lifecycle | UC manages layout and deletion (7-day retention on delete) | Data remains in cloud storage when you drop the volume |
| Access control | All access goes through UC | UC governs access, but external tools can use direct URIs |
| Migration needed? | No | No—use existing storage paths as-is |
| Typical use case | Simplest option for Databricks-only workloads | Mixed Databricks and external system access |

### Why use managed volumes?

Managed volumes have the following benefits:

- Default choice for Databricks workloads.
- No need to manage cloud credentials or storage paths manually.
- Simplest option for creating governed storage locations quickly.

### Why use external volumes?

External volumes allow you to add Unity Catalog data governance to existing cloud object storage directories. Some use cases for external volumes include the following:

- Adding governance where data already resides, without requiring a data copy.
- Governing files produced by other systems that must be ingested or accessed by Azure Databricks.
- Governing data produced by Azure Databricks that must be accessed directly from cloud object storage by other systems.

Databricks recommends using external volumes to store non-tabular data files that are read or written by external systems in addition to Azure Databricks. Unity Catalog doesn't govern reads and writes performed directly against cloud object storage from external systems, so you must apply additional governance outside Azure Databricks using one of the following approaches:

- **Vend short-lived credentials from Unity Catalog**: Configure external engines to request short-lived credentials from Unity Catalog. The vended credentials inherit the Unity Catalog privileges of the requesting principal, which keeps Unity Catalog as the source of truth for authorization. See [Unity Catalog credential vending for external system access](<../credential_vending.md>).
- **Configure cloud-native access controls**: Use your cloud provider's IAM policies, bucket policies, or access control lists on the underlying storage location to restrict direct access. Align these controls with the Unity Catalog privileges you have granted on the volume so that external system access matches Unity Catalog access. For background on how Unity Catalog connects to cloud storage, see [Connect to cloud object storage using Unity Catalog](<../cloud_storage/_index.md>).
