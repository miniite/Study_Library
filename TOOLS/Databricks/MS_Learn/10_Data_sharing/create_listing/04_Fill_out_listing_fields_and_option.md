---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_listing/04_Fill_out_listing_fields_and_option"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/marketplace/create-listing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a Marketplace listing - Fill out listing fields and options

[← Create a listing](<03_Create_a_listing.md>) · [MCP server listing fields →](<05_MCP_server_listing_fields.md>) · section 4/5 of [Create a Marketplace listing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to create shares and Databricks Marketplace listings for your data products, including datasets, MCP server, and Git repository listings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/marketplace/create-listing](https://learn.microsoft.com/en-us/azure/databricks/marketplace/create-listing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The listing wizard guides you through publishing a Marketplace listing. This section describes the fields and options on each page, along with recommendations for creating an effective listing. During each step, you can save your progress as a draft and view a preview before you publish.

After you fill out all the fields, click **Publish**.

### Step 1: General

Specify the basic information about your listing, such as the name and the provider profile to publish the listing under.

| **Field name** | **Description** |
| --- | --- |
| Listing name | Each listing should have a unique name that helps consumers understand what it offers. Recommendations:   - Fewer than 100 characters. - Title case (capitalize primary words). |
| Provider profile | Your organization or company name. Select from the drop-down menu. Azure Databricks creates your profile as part of the partner organization approval process. |
| How can consumers access data assets in the listing? | This field cannot be changed after the listing is saved as a draft or published. Choose how your consumers gain access to the listing:   - Data assets are instantly accessible: Allow consumers to gain access to the shared data directly from the Marketplace, without requiring your approval (but requiring acceptance of terms of service). - Consumers must request access to the listing: Select this option to require your approval before a consumer can access the shared data. Use this option if you require a business agreement before you make the data product available to consumers. You must manage the business agreement with consumers outside of Databricks Marketplace. You can initiate communications using the consumer email address.   View and handle consumer requests on the **Provider Console > Consumer requests** tab. See [Manage requests for your data product in Databricks Marketplace](<../manage_requests_provider.md>). |
| Publish to | Choose one of the following:   - Public Marketplace   - All consumers can browse and view the listing in the public Databricks Marketplace. - Private exchange   - Only consumers who are members of a private exchange, created by you or another Marketplace admin, can browse, view, and request the listing. See [Create and manage private exchanges in Databricks Marketplace](<../private_exchange.md>). You must select at least one private exchange from the drop-down list. |

### Step 2: Data assets

Select which types of data assets to include in your listing.

| **Field name** | **Description** |
| --- | --- |
| Tables | Include structured tabular data from your share. |
| Files | Volumes that contain a variety of data, such as images, audio, video, and more. |
| Models | AI models that consumers can deploy for inference. |
| Notebooks | Interactive notebooks for data science and machine learning workflows. For more information, see [Notebook example: Sample notebook](#notebooks). |
| MCP server | Model Context Protocol (MCP) servers are tools and APIs that agents can use to interact with external systems. Only other users using Azure Databricks can install MCP servers listed on the Marketplace. For more details on the setup process, see [MCP server listing fields](#mcp-listings). When you select this option, fill in the required fields, and advance to the next step, the listing is saved automatically. |
| Select share | If you selected to include tables, files, models, or notebooks in your listing, select the share that contains the data assets for your listing. You can create a new share if needed. For more information, see [Create shares](#create-shares). |

### Step 3: Attributes

Add attributes and categories to make your listing more discoverable.

| **Field name** | **Description** |
| --- | --- |
| Categories | Select the categories that consumers can use to filter listings. Categories also appear as tags on listing tiles and detail pages. |
| Update frequency (optional) | Specify how often the data asset in your listing is updated on Azure Databricks. |
| Advanced attributes | Advanced data attributes are optional. They include fields such as geographic coverage, collection granularity, and time range. Adding attributes helps consumers understand more about your data product. Select as many attributes as you like. |

### Step 4: Details

Provide a short description and a detailed description to help consumers understand what data assets are included in your listing. You can also add resources such as sample notebooks, documentation links, and policy URLs.

| **Field name** | **Description** |
| --- | --- |
| Short description | A short, informative explanation of the dataset that expands on the listing name. This field appears in listing tiles and consumer search results. Recommendations:   - Fewer than 100 characters. Cannot exceed 160 characters. - Sentence case (capitalize only the first word and any proper nouns or acronyms). |
| Description | The detailed description of your data should include a summary of the data and assets being offered in the listing. Basic rich text formatting is supported (that is, bold, italics, bullets, and numbered lists), using Markdown syntax. Recommendations:   - Include benefits and use cases. - Provide brief guidance about how to use the data and sample use cases. - Include sample datasets and field names. - Specify schemas, tables, and columns. - Use consistent punctuation and syntax. - Add an extra line break between paragraphs. - Don't repeat the attributes that you defined under **Add Attribute**. |
| Add notebook | Databricks recommends that you share sample notebooks to demonstrate how best to use the data and to increase listing downloads. Add up to 10 notebooks. For more information about creating notebooks, see [Notebook example: Sample notebook](#notebooks) and [Databricks notebooks](<../../20_Notebooks/notebooks.md>). Clicking **Add notebook** automatically saves the listing. |
| Documentation | A URL that links to documentation that can help consumers use or understand your dataset (for example, a dataset dictionary). |
| Privacy policy | A URL that links to your privacy policy. The privacy policy must be publicly accessible and require no login. |
| License | A URL that links to your license. |
| Terms of service | A URL that links to your terms of service for the appropriate use of the shared data assets. Terms of service must be publicly accessible and require no login. |
