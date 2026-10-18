---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/secureconnect_provider/01_How_SecureConnect_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/secureconnect-provider"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Share data behind a firewall with SecureConnect - How SecureConnect works

[← overview](<_index.md>) · [Set up SecureConnect as a provider →](<02_Set_up_SecureConnect_as_a_provider.md>) · section 1/4 of [Share data behind a firewall with SecureConnect](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Use SecureConnect to share data behind a firewall or private endpoint with OpenSharing recipients without manually allowlisting recipient IPs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/secureconnect-provider](https://learn.microsoft.com/en-us/azure/databricks/opensharing/secureconnect-provider); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use SecureConnect, a provider makes a one-time configuration that allows Azure Databricks recipients to access the provider's storage behind a firewall or private endpoint. Azure Databricks then routes recipient requests through a managed proxy, so the provider does not need to update their storage firewall when adding a new recipient.

Recipients access shared data using their existing OpenSharing setup:

- Azure Databricks recipients on serverless compute access shares with no per-provider firewall changes.
- Azure Databricks recipients on classic compute and open recipients allowlist a single set of Azure Databricks control plane IPs for the provider's region.

To optimize performance, recipients on serverless compute in the same region as the provider's storage read from the storage directly, rather than through the managed proxy. Cross-region and cross-cloud recipients, and recipients on classic compute, read through the managed proxy. This difference affects how networking usage is billed. See [Billing](#billing).

Without SecureConnect, a provider must add each recipient's network identifier to their storage firewall, coordinating with the recipient and a cloud platform administrator for every new recipient.

SecureConnect also applies to data products shared through [Databricks Marketplace](<../marketplace.md>) and to data shared into [clean rooms](<../clean_rooms/_index.md>), because both are built on OpenSharing.

![SecureConnect routes recipient requests through a Databricks-managed proxy to provider storage, so the provider allowlists Databricks once instead of each recipient.](<../../_media/secureconnect_architecture_b1fabd_866737.png>)
