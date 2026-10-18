---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/external_locations_r2/01_Requirements_Step_1_Configure_an_R"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-r2"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to a Cloudflare R2 external location - Requirements + Step 1: Configure an R2 bucket

[← overview](<_index.md>) · [Step 2: Create the storage credential →](<02_Step_2_Create_the_storage_credenti.md>) · section 1/3 of [Connect to a Cloudflare R2 external location](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to use Unity Catalog to connect to a Cloudflare R2 external location from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-r2](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-r2); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- Databricks workspace enabled for Unity Catalog.
- Databricks Runtime 14.3 or above, or SQL warehouse 2024.15 or above.

  If you encounter the error message `No FileSystem for scheme "r2”`, your compute is probably on an unsupported version.
- A Cloudflare account. See <https://dash.cloudflare.com/sign-up>.
- A Cloudflare R2 Admin role. See the [Cloudflare roles documentation](https://developers.cloudflare.com/fundamentals/setup/manage-members/roles/#account-scoped-roles).
- `CREATE STORAGE CREDENTIAL` and `CREATE EXTERNAL LOCATION` privileges on the Unity Catalog metastore attached to the workspace. Account admins and metastore admins have these privileges by default.

1. Create a Cloudflare R2 bucket.

   You can use the Cloudflare dashboard or the Cloudflare Wrangler tool.

   See the [Cloudflare R2 “Get started” documentation](https://developers.cloudflare.com/r2/get-started/) or the [Wrangler documentation](https://developers.cloudflare.com/r2/buckets/create-buckets/).
2. Create an R2 API Token and apply it to the bucket.

   See the [Cloudflare R2 API authentication documentation](https://developers.cloudflare.com/r2/api/s3/tokens/).

   Set the following token properties:

   - **Permissions**: Object Read & Write.

     This permission grants read and write access, which is required when you use R2 storage as a replication target, as described in [Use Cloudflare R2 replicas or migrate storage to R2](<../../10_Data_sharing/manage_egress.md#r2>).

     If you want to enforce read-only access from Azure Databricks to the R2 bucket, you can instead create a token that grants read access only. However, this may be unnecessary, because you can mark the storage credential as read-only, and any write access granted by this permission will be ignored.
   - **(Optional) TTL**: The length of time that you want to share the bucket data with the data recipients.
   - **(Optional) Client IP Address Filtering**: Select if you want to limit network access to specified recipient IP addresses. If this option is enabled, you must specify your recipients' IP addresses and you must allowlist the Databricks control plane NAT IP address for the workspace region.

   See [IP addresses and domains for Azure Databricks services and assets](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region).
3. Copy the R2 API token values:

   - Access Key ID
   - Secret Access Key

   Important

   Token values are shown only once.
4. On the R2 homepage, go to **Account details** and copy the R2 account ID.
