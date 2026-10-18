---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/domains/03_Create_a_domain"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Domains and subdomains - Create a domain

[← Curator permissions](<02_Curator_permissions.md>) · [Create a subdomain →](<04_Create_a_subdomain.md>) · section 3/8 of [Domains and subdomains](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Create and manage domains and subdomains to organize data assets by business purpose in the Discover page.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Domains are built on governed tags. To create a domain, you can either map it to an existing tag or create a governed tag with the same name. For example, to create a "Marketing" domain, you must create a "Marketing" governed tag. Tags that contain a slash (`/`) can't be used to create a top-level domain; the slash is reserved for the subdomain naming convention. See [Create a subdomain](#create-subdomain).

Warning

Tag data is stored as plain text and is replicated globally. Do not use tag names, values, or descriptors that can compromise the security of your resources. For example, do not use tag names, values, or descriptors that contain personal or sensitive information.

Domain metadata is also replicated globally. Do not use domain IDs, descriptions, subtitles, or other metadata that can compromise the security of your resources. For example, do not use domain IDs, descriptions, or subtitles that contain personal or sensitive information.

1. In the top-right corner of the **Discover** page, click **Create domain**.

   ![Create domain button on the Discover page](<../../_media/create_domain_button_6b4342_48cbb2.png>)
2. In the **Create domain** modal, select an existing governed tag or create a new one, then fill out the following fields:

   - **Subtitle**: Appears on the domain card.
   - **Description**: The domain overview.
   - **Technical owner** (optional): Who is responsible for technical aspects of the domain.
   - **Business owner** (optional): Who is responsible for business aspects of the domain.

   ![Create domain modal with fields to edit](<../../_media/create_domain_modal_80587b_307990.png>)
3. Click **Create** to create the domain and add a corresponding draft domain card on the **Discover** page.

   When you create a domain, it is in the draft state. The draft state is indicated by an icon next to the title. Draft domains are only visible to curators.
4. Optionally, click **Edit Sections** to add assets and customize the domain layout.
5. To make the domain available to consumers, click **Edit Sections** on the domain page, then click **Publish**. After publishing, users can use the domain as a filter in the search experience.
