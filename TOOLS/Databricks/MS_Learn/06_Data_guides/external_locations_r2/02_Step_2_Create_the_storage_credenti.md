---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/external_locations_r2/02_Step_2_Create_the_storage_credenti"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-r2"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to a Cloudflare R2 external location - Step 2: Create the storage credential

[← Requirements + Step 1: Configure an R2 bucket](<01_Requirements_Step_1_Configure_an_R.md>) · [Step 3: Create the external location →](<03_Step_3_Create_the_external_locatio.md>) · section 2/3 of [Connect to a Cloudflare R2 external location](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to use Unity Catalog to connect to a Cloudflare R2 external location from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-r2](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-r2); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In Azure Databricks, log in to your workspace.
2. Click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. Click the **External data >** button, go to the **Credentials** tab, and select **Create credential**.
4. Select **Storage credential**.
5. Select a **Credential Type** of **Cloudflare API Token**.
6. Enter a name for the credential and the following values that you copied when you configured the R2 bucket:

   - **Account ID**
   - **Access key ID**
   - **Secret access key**
7. (Optional) If you want users to have read-only access to the external locations that use this storage credential, in **Advanced options** select **Read only**.

   Do not select this option if you want to use the storage credential to access R2 storage that you are using as a replication target, as described in [Use Cloudflare R2 replicas or migrate storage to R2](<../../10_Data_sharing/manage_egress.md#r2>).

   For more information, see [Mark a storage credential as read-only](<../manage_storage_credentials/_index.md>).
8. Click **Create**.
9. In the **Storage credential created** dialog, copy the **External ID**.
10. (Optional) Bind the storage credential to specific workspaces.

    By default, a storage credential can be used by any privileged user on any workspace attached to the metastore. If you want to allow access only from specific workspaces, go to the **Workspaces** tab and assign workspaces. See [Assign a storage credential to specific workspaces](<../manage_storage_credentials/_index.md>).
