---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_hubspot/04_Dataset_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-hubspot"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from HubSpot using Azure Data Factory or Synapse Analytics - Dataset properties

[← Linked service properties](<03_Linked_service_properties.md>) · [Copy activity properties →](<05_Copy_activity_properties.md>) · section 4/7 of [Copy data from HubSpot using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how to copy data from HubSpot to supported sink data stores by using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-hubspot](https://learn.microsoft.com/en-us/azure/data-factory/connector-hubspot); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For a full list of sections and properties available for defining datasets, see the [datasets](<../../04_Core_Concepts/concepts_datasets_linked_services/_index.md>) article. This section provides a list of properties supported by HubSpot dataset.

To copy data from HubSpot, set the type property of the dataset to **HubspotObject**. The following properties are supported:

| Property | Description | Required |
|:--- |:--- |:--- |
| type | The type property of the dataset must be set to: **HubspotObject** | Yes |
| tableName | Name of the table. For version 2.0, the name of the table is `<HubSpot Category>.<Sub Category>.<Object Name>`, for example: `CRM.Commerce.Discounts`. | 	Yes for version 2.0.<br>No for version 1.0 (if "query" in activity source is specified) |

**Example**

```json
{
    "name": "HubSpotDataset",
    "properties": {
        "type": "HubspotObject",
        "typeProperties": {},
        "schema": [],        
        "linkedServiceName": {
            "referenceName": "<HubSpot linked service name>",
            "type": "LinkedServiceReference"
        }
    }
}
```

The connector version 2.0 supports the following HubSpot tables:

- Marketing.Campaigns
- Marketing.Emails.Marketing_Emails
- Marketing.Subscriptions
- Conversations.Inbox___Messages
- CMS.Authors
- CMS.Blog_Settings
- CMS.Content_Audit
- CMS.Domains
- CMS.Hubdb
- CMS.Pages
- CMS.Posts
- CMS.Site_Search
- CMS.Tags
- CMS.Url_Redirects
- CRM.Commerce.Carts
- CRM.Commerce.Discounts
- CRM.Commerce.Fees
- CRM.Commerce.Invoices
- CRM.Commerce.Orders
- CRM.Commerce.Quotes
- CRM.Commerce.Subscriptions
- CRM.Commerce.Taxes
- CRM.Engagements.Calls
- CRM.Engagements.Communications
- CRM.Engagements.Emails
- CRM.Engagements.Meetings
- CRM.Engagements.Notes
- CRM.Engagements.Postal_Mail
- CRM.Engagements.Tasks
- CRM.Objects.Companies
- CRM.Objects.Contacts
- CRM.Objects.Deals
- CRM.Objects.Feedback_Submissions
- CRM.Objects.Goal_Targets
- CRM.Objects.Leads
- CRM.Objects.Line_Items
- CRM.Objects.Products
- CRM.Objects.Tickets
- CRM.Owners
