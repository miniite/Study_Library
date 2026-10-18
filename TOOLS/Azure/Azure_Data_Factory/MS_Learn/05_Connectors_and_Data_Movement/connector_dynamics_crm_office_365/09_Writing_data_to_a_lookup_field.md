---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_dynamics_crm_office_365/09_Writing_data_to_a_lookup_field"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-dynamics-crm-office-365"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Dynamics 365 (Microsoft Dataverse) or Dynamics CRM using Azure Data Factory or Azure Synapse Analytics - Writing data to a lookup field

[← Data type mapping for Dynamics](<08_Data_type_mapping_for_Dynamics.md>) · [Writing data to a lookup field via alternative keys →](<10_Writing_data_to_a_lookup_field_via.md>) · section 9/11 of [Copy and transform data in Dynamics 365 (Microsoft Dataverse) or Dynamics CRM using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/11)** - Learn how to copy and transform data in Dynamics 365 (Microsoft Dataverse) or Dynamics CRM using Azure Data Factory or Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-dynamics-crm-office-365](https://learn.microsoft.com/en-us/azure/data-factory/connector-dynamics-crm-office-365); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To write data into a lookup field with multiple targets like Customer and Owner, follow this guidance and example:

**Azure Data Factory**

1. Make your source contains both the field value and the corresponding target entity name.
   - If all records map to the same target entity, ensure one of the following conditions:
      - Your source data has a column that stores the target entity name.
      - You've added an extra column in the copy activity source to define the target entity.
   - If different records map to different target entities, make sure your source data has a column that stores the corresponding target entity name.

1. Map both the value and entity-reference columns from source to sink. The entity-reference column must be mapped to a virtual column with the special naming pattern `{lookup_field_name}@EntityReference`. The column doesn't actually exist in Dynamics. It's used to indicate this column is the metadata column of the given multitarget lookup field.

**Azure Synapse**

1. Make your source contains both the field value and the corresponding target entity schema name.
   - If all records map to the same target entity, ensure one of the following conditions:
      - Your source data has a column that stores the target entity schema name.
      - You've added an additional column in the copy activity source to define the target entity.
   - If different records map to different target entities, make sure your source data has a column that stores the corresponding target entity name.

1. Map both the value and entity-reference columns from source to sink. The entity-reference column must be mapped to a virtual column with the special naming pattern `{lookup_field_name}@EntityReference`. The column doesn't actually exist in Dynamics. It's used to indicate this column is the metadata column of the given multitarget lookup field.

---

### Setting the Owner field

When setting the Owner field in Dynamics 365 (Microsoft Dataverse) or Dynamics CRM, it's important to provide a valid reference. The valid options for the `@EntityReference` are:

- `systemuser`: This refers to an individual user within the system.
- `team`: This refers to a team of users within the organization.

Ensure that the value provided corresponds to one of these options to avoid errors during data transformation.

For example, assume the source has these two columns:

- **CustomerField** column of type **GUID**, which is the primary key value of the target entity in Dynamics.
- **Target** column of type **String**, which is the logical name of the target entity.

Also assume you want to copy such data to the sink Dynamics entity field **CustomerField** of type **Customer**.

In copy-activity column mapping, map the two columns as follows:

- **CustomerField** to **CustomerField**. This mapping is the normal field mapping.
- **Target** to **CustomerField\@EntityReference**. The sink column is a virtual column representing the entity reference. Input such field names in a mapping, as they won't show up by importing schemas.

![Dynamics lookup-field column mapping](<../../_media/connector_dynamics_lookup_field_column_m_e788d7.png>)

If all of your source records map to the same target entity and your source data doesn't contain the target entity schema name, here's a shortcut: in the copy activity source, add another column. Name the new column by using the pattern `{lookup_field_name}@EntityReference`, set the value to the target entity name, then proceed with column mapping as usual. If your source and sink column names are identical, you can also skip explicit column mapping because copy activity by default maps columns by name.

![Dynamics lookup-field adding an entity-reference column](<../../_media/connector_dynamics_add_entity_reference_6f946f.png>)
