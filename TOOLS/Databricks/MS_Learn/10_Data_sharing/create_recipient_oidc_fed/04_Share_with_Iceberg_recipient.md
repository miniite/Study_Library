---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_recipient_oidc_fed/04_Share_with_Iceberg_recipient"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-oidc-fed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable Open ID Connect (OIDC) federation for OpenSharing recipients - Share with Iceberg recipient

[← Create a recipient that uses an OIDC federation policy](<03_Create_a_recipient_that_uses_an_OI.md>) · [overview ↑](<_index.md>) · section 4/4 of [Enable Open ID Connect (OIDC) federation for OpenSharing recipients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to use OIDC federation to enable non-Databricks recipients to authenticate to Azure Databricks to access OpenSharing shares.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-oidc-fed](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-oidc-fed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your OIDC recipient is reading shared data assets using an Iceberg REST catalog, share the **Iceberg OIDC profile generation portal** link.

Send the link after creating a recipient that uses an OIDC federation policy:

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, click **Recipients**.
4. Find and select the OIDC recipient.
5. On the right side of the page, under **OIDC federation policies**, click **Default OIDC policy**.
6. Copy the **Iceberg OIDC profile generation portal** link and share it with your recipient using a secure method.
7. The link also includes the names of the shares, which the recipient needs to read shared data.

## Recipient workflow

To learn about how recipients authenticate and access shares using OIDC token federation, see:

- [Read data shared using Open ID Connect (OIDC) federation in a U2M flow](<../sharing_over_oidc_u2m/_index.md>)
- [Read data shared using Open ID Connect (OIDC) federation in an M2M flow](<../sharing_over_oidc_m2m.md>)
