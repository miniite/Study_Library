---
id: "TOOLS/Databricks/MS_Learn/11_Genie/genie_one/01_Open_Genie_One"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Genie One - Open Genie One

[← overview](<_index.md>) · [Interact with data assets →](<02_Interact_with_data_assets.md>) · section 1/3 of [Use Genie One](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Genie One is the simplified Azure Databricks UI for business users to view AI/BI dashboards, ask questions in natural language, and run Azure Databricks Apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/](https://learn.microsoft.com/en-us/azure/databricks/genie-one/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Account-level Genie One

You can access account-level Genie One in several ways:

- **Account landing page**: From the account console, click **Genie** to open the account-level view.
- **Direct URL**: Navigate directly to your account-level Genie One URL using the `/one` vanity URL:

  `https://accounts.azuredatabricks.net/one`
- **Workspace switcher**: Use the workspace switcher in Genie One and select **Account-level**.

  ![Switch to account-level Genie](<../../_media/account_level_db1_switcher_7cdfdf_e828e7.png>)

### Workspace-level Genie One

If a user's only entitlement is **Consumer access**, they land on the Genie One homepage after log in.

If a user has other entitlements, they can use the app switcher ![App icon.](<../../_media/appicon_0c97af_b070cd.svg>) in the upper-right corner of the workspace to move between the two UIs.

![Switch to Genie One](<../../_media/switch_to_genie_a2447a_112243.png>)

Alternatively, users can navigate to the Genie One UI by adding `/one` to their workspace URL, for example:

`https://<WORKSPACE_URL>/one?o=<WORKSPACE_ID>`

## Customize the Genie One homepage

Workspace admins can customize the Genie One homepage appearance for all users in the workspace, including branding colors, a logo, a markdown welcome message, and pinned content. See [Customize the Genie One homepage](<../customize_genie_homepage.md>).
