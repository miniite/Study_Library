---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/become_provider/02_Sign_up_to_be_a_Databricks_Marketp"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/marketplace/become-provider"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Become a Databricks Marketplace provider - Sign up to be a Databricks Marketplace provider

[← Requirements](<01_Requirements.md>) · [Assign the Marketplace admin role →](<03_Assign_the_Marketplace_admin_role.md>) · section 2/4 of [Become a Databricks Marketplace provider](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to sign up as a Databricks Marketplace provider, assign admin roles, and create your provider profile.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/marketplace/become-provider](https://learn.microsoft.com/en-us/azure/databricks/marketplace/become-provider); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The way you sign up to be a Databricks Marketplace provider depends on whether you intend to create listings in the public marketplace or only through private exchanges. In private exchanges, only consumers who are members of the exchange can browse, view, and request access to a listing. See [Create and manage private exchanges in Databricks Marketplace](<../private_exchange.md>).

To be a private-exchange-only provider, you can sign up using the provider console. To create public listings, you apply through the Databricks Data Partner Program.

### Apply to be a provider that can create public listings

Note

If your organization is already in the Databricks Partner Program and you're interested in becoming a Marketplace provider, skip the following instructions and contact `partnerops@databricks.com` instead.

1. On the [Databricks Data Partner Program page](https://www.databricks.com/company/partners/data-partner-program), click **Apply Now**.
2. On the next page, click **Apply here** as a new provider.
3. Enter your email address and click **Apply Now**.
4. Fill out the application form.

   Toward the bottom of the application form, you're asked which Databricks Partner program interests you. Select **Databricks Data Provider**.

The Databricks Partner team reaches out to you to complete the application process. When you're approved, the Provider console becomes available in your Unity Catalog-enabled Azure Databricks workspaces. To access the Provider console, a user must have the Marketplace admin role.

### Sign up as a private exchange provider

To sign up as a private-exchange-only provider, use the **Get started as a provider** page in the provider console.

![Marketplace home page](<../../_media/get_started_provider_private_551399_58133d.png>)

To sign up as a private exchange provider:

1. As an Azure Databricks account admin, sign in to your Azure Databricks workspace.
2. In the sidebar, click ![Marketplace icon](<../../_media/marketplace_7a0066_c4e1d7.png>) **Marketplace**.
3. In the upper-right corner of the Marketplace page, click **Provider console**.
4. If your account isn't onboarded as a provider, the provider console displays the **Get started as a provider** page. Follow the steps to enable your account as a private exchange provider.
5. After a few minutes, the **Assign Marketplace admin** button appears. Click it to open your user page in the account console. On the **Roles** tab, enable **Marketplace admin**.

   You can assign the Marketplace admin role to other users. Those users can continue the process after you finish signing up as a private exchange provider.
6. Return to the **Provider console** in the workspace and click **Refresh page**. Don't use your browser's refresh button.
7. After a few minutes, the **Create provider profile** button appears. Click it to open the **Create Profile** page.

   Note

   It might take a few minutes for the system to finish assigning the Marketplace admin role. If you proceed to create a provider profile and see an error indicating that you don't have the Marketplace admin role, wait a few more minutes, refresh the page, and retry.
8. To create your provider profile, follow the instructions in [Create your Marketplace provider profile](#profile), starting at step 5.
9. Create your first private exchange. See [Create and manage private exchanges in Databricks Marketplace](<../private_exchange.md>).
