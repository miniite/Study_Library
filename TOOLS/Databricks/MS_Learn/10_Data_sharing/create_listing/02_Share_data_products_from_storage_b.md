---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_listing/02_Share_data_products_from_storage_b"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/marketplace/create-listing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a Marketplace listing - Share data products from storage behind a firewall

[← Prerequisites + Create shares](<01_Prerequisites_Create_shares.md>) · [Create a listing →](<03_Create_a_listing.md>) · section 2/5 of [Create a Marketplace listing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to create shares and Databricks Marketplace listings for your data products, including datasets, MCP server, and Git repository listings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/marketplace/create-listing](https://learn.microsoft.com/en-us/azure/databricks/marketplace/create-listing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If the cloud storage backing your data product is protected by a storage firewall or is reachable only through a private endpoint, use OpenSharing SecureConnect so that consumers can access your data without you allowlisting each consumer's network. Because Databricks Marketplace is built on OpenSharing, no Marketplace-specific configuration is required: set up SecureConnect on the provider metastore that hosts your shares, and your listings work normally.

To make your data products available through SecureConnect:

1. Enable SecureConnect on the provider metastore that hosts your shares. Databricks Marketplace creates a recipient for each consumer when they gain access to a listing, so enabling SecureConnect at the metastore level applies it automatically to recipients created afterward. See [Step 2: Enable SecureConnect on a metastore](<../secureconnect_provider/_index.md>). For a consumer who accessed the listing before you turned on the setting, enable SecureConnect on that existing recipient separately. See [Step 3: Enable SecureConnect for individual recipients](<../secureconnect_provider/_index.md>).
2. Configure your storage firewall, or private connectivity through a network connectivity configuration (NCC), to allow access from the Azure Databricks serverless data plane. See [Step 1: Configure your storage firewall](<../secureconnect_provider/_index.md>).

Standard SecureConnect support and limitations apply. For the full feature support matrix and limitations, see [Share data behind a firewall with SecureConnect](<../secureconnect_provider/_index.md>). Consumers who access your listing from third-party platforms can follow the recipient guidance in [OpenSharing recipient firewall configuration for SecureConnect](<../secureconnect_recipient.md>).
