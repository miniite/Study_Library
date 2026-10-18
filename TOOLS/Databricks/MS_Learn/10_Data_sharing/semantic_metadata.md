---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/semantic_metadata"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/sap-bdc/semantic-metadata"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SAP BDC semantic metadata

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/opensharing/sap-bdc/semantic-metadata)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the semantic metadata that syncs from SAP Business Data Cloud (BDC) into Unity Catalog, including comments, keys, and governance tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/sap-bdc/semantic-metadata](https://learn.microsoft.com/en-us/azure/databricks/opensharing/sap-bdc/semantic-metadata); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes the semantic metadata that automatically syncs from SAP Business Data Cloud (BDC) into Unity Catalog for mounted SAP BDC shares.

SAP table and column names can be difficult to read. For all mounted SAP BDC shares, semantic metadata is automatically ingested into Unity Catalog at the table level when a table is accessed, making the data more understandable and discoverable. Any changes made in SAP BDC are reflected in Unity Catalog.

SAP BDC is the source of truth for semantic metadata. Metadata synced from SAP BDC is read-only in Azure Databricks. OpenSharing recipients of SAP BDC shares cannot directly access or query the semantic metadata.

Note

If you don't see the latest metadata in Catalog Explorer, click **Refresh Table** to trigger ingestion.

## SAP semantic types ingested

The following semantics from SAP BDC are ingested into Unity Catalog:

| SAP semantic metadata | Description |
| --- | --- |
| Table and column comments | Descriptions of the purpose of each table and column. |
| Primary keys | Primary key defined in SAP BDC, synced as Unity Catalog primary key constraints. |
| Foreign keys | Foreign key relationships between tables within the same share. Foreign keys that reference tables in a different share are not supported. |
| SAP governance tags | System tags in the `sap.PersonalData.*` namespace that classify personal and sensitive data. See [SAP governance tags](#sap-governance-tags). |

## SAP governance tags

SAP BDC syncs governance tags in the `sap.PersonalData` namespace as [system governed tags](<../06_Data_guides/tags/02_Governed_tags.md#system-tags>) on tables in Unity Catalog. These tags classify whether SAP BDC data contains personal or sensitive information.

Important

Do not manually assign, modify, or delete tags in the `sap.*` namespace. These are system-reserved values that are automatically assigned by the Azure Databricks system when SAP BDC shares are mounted. If you assign them manually, Databricks might clear or remove them later.

To govern access based on these tags, create attribute-based access control (ABAC) policies that reference them.

The following tags are synced. For more information about SAP personal data annotations, see the [SAP CSN Interop specification](https://sap.github.io/csn-interop-specification/spec-v1/extensions/personal-data#schema-definitions).

| SAP tag | Unity Catalog system tag | Applied to | Description |
| --- | --- | --- | --- |
| `@PersonalData.entitySemantics` | `sap.PersonalData.entitySemantics` | Tables | Indicates whether the table represents a data subject, such as a person or organization. Allowed values include `DATA_SUBJECT`, `DATA_SUBJECT_DETAILS`, or `OTHER`. |
| `@PersonalData.fieldSemantics` | `sap.PersonalData.fieldSemantics` | Columns | Indicates the role of the column in relation to personal data, such as an identifier, consent ID, or retention date. Allowed values include `DATA_SUBJECT_ID`, `DATA_SUBJECT_ID_TYPE`, `CONSENT_ID`, and more. For a complete list of allowed values and what they mean, see [SAP CSN Interop specification](https://sap.github.io/csn-interop-specification/spec-v1/extensions/personal-data#schema-definitions). |
| `@PersonalData.isPotentiallyPersonal` | `sap.PersonalData.isPotentiallyPersonal` | Columns | Indicates whether the column might contain personal data. Default value is `true`. |
| `@PersonalData.isPotentiallySensitive` | `sap.PersonalData.isPotentiallySensitive` | Columns | Indicates whether the column might contain sensitive personal data. Default value is `true`. |

## Use SAP BDC metadata in Azure Databricks

After you mount an SAP BDC share to a catalog, synced metadata is available across Azure Databricks. Because SAP table and column names are often difficult to interpret, the synced comments, key constraints, and tags help you understand and work with SAP data more effectively.

- **Catalog Explorer**: View comments, key constraints, and tags in the table and column details. You can filter columns by searching for the contents of their comments, making it easier to find relevant columns.
- **SQL**: Use `DESCRIBE TABLE EXTENDED` to view table and column comments and key constraints. Query `INFORMATION_SCHEMA.TABLE_TAGS` to view SAP governance tags.
- **Genie Agents**: In a [Genie Agent](<../11_Genie/set_up/_index.md>) that includes SAP BDC tables, users can ask questions in natural language without needing to understand SAP naming conventions.
- **Governance**: Use synced SAP [governance tags](<../27_Unity_Catalog/governed_tags/_index.md>) in [ABAC policies](<../27_Unity_Catalog/abac.md>) to control access to sensitive data.
- **Audit logs**: Metadata sync events, including tag assignments, comment updates, and constraint changes, are recorded in [audit logs](<../25_Administration/audit_logs_05dc40/_index.md>). Use audit logs to track when SAP BDC metadata was ingested or updated in your catalog.

## Additional resources

- [Create and manage the SAP Business Data Cloud (BDC) connector](<create_connection.md>)
- [Apply tags to Unity Catalog securable objects](<../06_Data_guides/tags/_index.md>)
- [Attribute-based access control in Unity Catalog](<../27_Unity_Catalog/abac.md>)
- [Audit and monitor data sharing](<audit_logs.md>)
