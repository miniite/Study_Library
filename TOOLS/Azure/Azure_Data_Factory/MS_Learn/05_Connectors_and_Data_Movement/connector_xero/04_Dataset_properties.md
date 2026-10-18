---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_xero/04_Dataset_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-xero"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Xero using Azure Data Factory or Synapse Analytics - Dataset properties

[← Linked service properties](<03_Linked_service_properties.md>) · [Copy activity properties →](<05_Copy_activity_properties.md>) · section 4/7 of [Copy data from Xero using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how to copy data from Xero to supported sink data stores using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-xero](https://learn.microsoft.com/en-us/azure/data-factory/connector-xero); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For a full list of sections and properties available for defining datasets, see the [datasets](<../../04_Core_Concepts/concepts_datasets_linked_services/_index.md>) article. This section provides a list of properties supported by Xero dataset.

To copy data from Xero, set the type property of the dataset to **XeroObject**. The following properties are supported:

| Property | Description | Required |
|:--- |:--- |:--- |
| type | The type property of the dataset must be set to: **XeroObject** | Yes |
| table | Name of the table. Table names use the object name, for example: `Accounts`. This property is only supported in version 2.0. | Yes |
| tableName | Name of the table. Table names use object names with prefix, for example, `"Global"."Accounts"`. This property is only supported in version 1.0. | No (if "query" in activity source is specified) |

**Example**

```json
{
    "name": "XeroDataset",
    "properties": {
        "type": "XeroObject",
        "typeProperties": {},
        "schema": [],
        "linkedServiceName": {
            "referenceName": "<Xero linked service name>",
            "type": "LinkedServiceReference"
        }
    }
}
```

The connector version 2.0 supports the following Xero tables:

- Accounts
- Bank_Transaction_Line_Items
- Bank_Transfers
- Budgets
- Contacts_Addresses
- Contact_Group_Contacts
- Contacts_Phones
- Credit_Note_Line_Items
- Credit_Notes_Line_Items_Tracking
- Currencies
- Invoice_Line_Items
- Invoice_Line_Items_Tracking
- Items
- Journals
- Journal_Lines
- Journal_Line_Tracking_Categories
- Manual_Journals
- Manual_Journal_Lines
- Organisations
- Prepayment_Line_Items
- Projects
- ProjectUsers
- Purchase_Order_Line_Items
- Tax_Rates
- Tracking_Categories
- Tracking_Categories_Options
- Users
