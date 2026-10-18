---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/domains/02_Curator_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Domains and subdomains - Curator permissions

[← What are domains? + What are subdomains?](<01_What_are_domains_What_are_subdomai.md>) · [Create a domain →](<03_Create_a_domain.md>) · section 2/8 of [Domains and subdomains](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Create and manage domains and subdomains to organize data assets by business purpose in the Discover page.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Users interact with the **Discover** page as one of two personas: [curators](<../data_discovery.md#personas>), who create and populate domains, manage [Pages](<../pages/_index.md>), and customize the **Discover** page, and [consumers](<../data_discovery.md#personas>), who browse the results to search for the data they need.

Customizing the **Discover** page and managing domains and the Pages within them require curator permissions: `MANAGE DISCOVER` at the account level, or `MANAGE` on a specific domain or subdomain. Account admins and workspace admins have account-level `MANAGE DISCOVER` by default. Account admins can grant these permissions to other users.

Domains let consumers browse data in a way that's aligned with how they understand your business within your organization. Each domain page also allows curators to create custom collections on that page to further guide and emphasize the best assets in that domain.

### Grant curator permissions

Account admins can grant users curator permissions. You can grant the permission at three scopes, from broadest to narrowest:

| Scope | Permission | A curator with this grant can manage |
| --- | --- | --- |
| Account | `MANAGE DISCOVER` | Every domain and subdomain in the account, and their Pages. |
| Domain | `MANAGE` | A specific domain, all of its subdomains, and their Pages. |
| Subdomain | `MANAGE` | A specific subdomain and its Pages. |

Account admins and workspace admins hold account-level `MANAGE DISCOVER` by default.

To grant `MANAGE DISCOVER` at the account level:

1. On the **Discover** page, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) overflow menu and select **Manage Domains**.
2. Click the **Permissions** tab.
3. Click **Grant Permissions** to grant the permission to the corresponding principal.

![Permissions tab of the Manage Discover page](<../../_media/manage_discovery_9024ad_0773fd.png>)

To grant `MANAGE` on a domain or subdomain:

1. On the **Discover** page, open the domain. To scope the grant to a subdomain, open the subdomain from the domain page.
2. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) overflow menu and select **Domain permissions**.
3. Click **Grant Permissions** to grant the permission to the corresponding principal.

![Grant the MANAGE permission on a domain or subdomain](<../../_media/grant_permissions_per_domain_386f39_93c960.png>)
