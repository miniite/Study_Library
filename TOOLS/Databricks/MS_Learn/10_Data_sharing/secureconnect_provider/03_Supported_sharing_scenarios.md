---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/secureconnect_provider/03_Supported_sharing_scenarios"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/secureconnect-provider"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Share data behind a firewall with SecureConnect - Supported sharing scenarios

[← Set up SecureConnect as a provider](<02_Set_up_SecureConnect_as_a_provider.md>) · [Billing →](<04_Billing.md>) · section 3/4 of [Share data behind a firewall with SecureConnect](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Use SecureConnect to share data behind a firewall or private endpoint with OpenSharing recipients without manually allowlisting recipient IPs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/secureconnect-provider](https://learn.microsoft.com/en-us/azure/databricks/opensharing/secureconnect-provider); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Any unsupported feature falls back to direct access from the recipient compute to the storage. The provider must manually grant access to recipient IPs in their storage firewall. See [What is the OpenSharing Databricks-to-Databricks protocol?](<../share_data_databricks.md>) or [What is the Databricks-to-Open sharing protocol?](<../share_data_open.md>).

SecureConnect supports sharing to recipients regardless of the cloud they run on, for both Databricks-to-Databricks and Databricks-to-open sharing.

mTLS to SecureConnect is supported for only Azure Databricks recipients using serverless compute to access the shared data.

### Feature support

| Feature | D2O (token) | D2O (OIDC)\* | D2O (Iceberg) | D2D (serverless) | D2D (classic) |
| --- | --- | --- | --- | --- | --- |
| Tables with history and without partitions | ✓ | ✓ | ✗ | ✓ \*\* | ✓ \*\* |
| Tables without history or with partitions | ✓ | ✓ | ✗ | ✓ | ✓ |
| Views | ✓ | ✓ | ✗ | ✓ \*\*\* | ✓ |
| Foreign tables | ✓ | ✓ | ✗ | ✓ | ✓ |
| Materialized views | ✓ | ✓ | ✗ | ✓ \*\*\* | ✓ |
| Streaming tables | ✓ | ✓ | ✗ | ✓ \*\*\* | ✓ |
| Volumes | ✗ | ✗ | ✗ | ✗ | ✗ |
| Notebooks | ✗ | ✗ | ✗ | ✗ | ✗ |
| AI models | ✗ | ✗ | ✗ | ✗ | ✗ |

\* OIDC sharing does not currently work when the recipient is also on Azure Databricks.

\*\* Cloud token optimization is not available for SecureConnect.

\*\*\* These assets are materialized and filtered on the provider side. See [Do recipients have direct access to the underlying data in shared views, materialized views, and streaming tables?](<../opensharing/_index.md>).

## Limitations

- Your assets can't be backed by Cloudflare R2 storage.
- SecureConnect can't be used with recipients that read shared data using SAP HANA, because SAP HANA does not support the Azure Databricks pre-signed URLs that SecureConnect uses to deliver shared data.

For recipient-side limitations, such as mTLS support and Databricks-to-Open sharing restrictions, see [Limitations](<../secureconnect_recipient.md#limitations>).

### Unsupported regions

SecureConnect is not available in Azure China, Azure Government, or the following Azure regions:

- `australiacentral`
- `australiacentral2`
- `japanwest`
- `qatarcentral`
- `southindia`
- `switzerlandwest`
- `ukwest`
- `westindia`
