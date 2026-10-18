---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/domains/04_Create_a_subdomain"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Domains and subdomains - Create a subdomain

[← Create a domain](<03_Create_a_domain.md>) · [Assign assets to a domain →](<05_Assign_assets_to_a_domain.md>) · section 4/8 of [Domains and subdomains](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Create and manage domains and subdomains to organize data assets by business purpose in the Discover page.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Subdomains are built on the same governed-tag primitive as domains, but follow a required `{parentDomainTag}/{subdomainName}` naming pattern.

1. On the **Discover** page, open the parent domain page.
2. Click **Create subdomain** in the top-right corner.
3. In the **Create subdomain** modal, select one of:

   - **Create a tag**: Enter the name you want to give your subdomain. Azure Databricks automatically prefixes the new tag with the parent domain's tag key (for example, entering `Tax` under the *Finance* domain creates the tag `Finance/Tax`). The subdomain name itself cannot contain a slash (`/`); subdomains support only one level of nesting.
   - **Use an existing tag**: Select a governed tag that already matches the `{parentDomainTag}/...` pattern. The picker only shows tags that share the parent's prefix. A tag that is already designated as a domain or a subdomain cannot be reused.

   ![Create subdomain modal](<../../_media/create_subdomain_modal_800e92_b3b702.png>)
4. Optionally, fill out the subdomain fields:

   - **Subtitle**: Appears on the subdomain card.
   - **Description**: The subdomain overview.
   - **Technical owner**: Can differ from the parent domain's technical owner.
   - **Business owner**: Can differ from the parent domain's business owner.
5. Click **Create** to create the subdomain in a draft state.
6. To make the subdomain available to consumers, click **Edit Sections** on the subdomain page, then click **Publish**.

## Edit a domain or subdomain

1. On the **Discover** page, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) overflow menu and select **Manage Domains**.
2. For the domain or subdomain you'd like to edit, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu on the right.
3. Click **Edit domain**.

![Edit domain button](<../../_media/edit_domain_9964af_a520f3.png>)

## Delete a domain or subdomain

1. On the **Discover** page, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) overflow menu and select **Manage Domains**.
2. For the domain or subdomain you'd like to delete, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu on the right.
3. Click **Remove domain**.

![Delete domain button](<../../_media/delete_domain_e2772b_efe6bc.png>)
