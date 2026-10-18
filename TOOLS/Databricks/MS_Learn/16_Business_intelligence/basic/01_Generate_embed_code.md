---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/basic/01_Generate_embed_code"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/basic"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Basic dashboard embedding - Generate embed code

[← overview](<_index.md>) · [Examples →](<02_Examples.md>) · section 1/3 of [Basic dashboard embedding](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn about basic embedding to control access and manage permissions for embedded dashboards directly from an external application.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/basic](https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/basic); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To generate embed code that you can paste into external applications:

1. Open a published dashboard that you want to embed. See [Author dashboards](<../manage/_index.md>) to learn how to view and access dashboards in your workspace.
2. Click **Share** in the upper-right corner.
3. Click **Embed dashboard** in the **Sharing** dialog.
4. A **Copy embed code** dialog opens. If a list of allowed embedding domains exists, the domains are listed. Click ![Copy icon](<../../_media/embed_copy_button_39d96c_097064.png>) the copy button to copy the code snippet.

   ![Copy embed code dialog shows the generated iframe code and domains that published dashboards can be embedded in.](<../../_media/copy_embed_modal_934967_7677c7.png>)
5. Insert the embed code into any platform or application that supports HTML embedding and can render iframe content. See [Examples](#examples).

Note

- If your **Copy embed code** dialog includes a list of allowed domains that does not include your target domain, a workspace admin can add it. See [Manage dashboard and Genie access](<../admin/_index.md>).
- Embedded dashboards always display using light mode. See  [Dark mode isn't displaying](<../embedding.md#theme>).
