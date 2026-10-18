---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/governed_tags/04_System_governed_tags"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Governed tags - System governed tags

[← How governed tags work](<03_How_governed_tags_work.md>) · [overview ↑](<_index.md>) · section 4/4 of [Governed tags](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to create governed tags, which automatically enforce policies that restrict the ability to create, manage, and use tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/](https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

System governed tags are predefined by Azure Databricks and cannot be edited or deleted. Like user-governed tags, each system tag has a tag policy that enforces its rules.

- Only users or groups with the appropriate ASSIGN permission can apply or remove system tags.
- Only predefined values can be used for each system tag key.
- Enforcement is consistent across all workspaces in the account.

System governed tags differ from user-governed tags in the following ways:

- Tag keys and allowed values are defined and maintained by Azure Databricks.
- Users cannot modify the definitions or create new system governed tags.
- System tags are marked in the UI with a wrench ![Wrench icon.](<../../_media/wrenchicon_11c859_b06f6e.svg>) to distinguish them from user-governed tags.

  ![List of system tags.](<../../_media/system_tags_63b681_4bf6d5.png>)

System governed tags support standardized tagging for use cases like classification, ownership, and lifecycle tracking, without requiring admins to define or manage custom governance. For more details, see [System tags](<../../06_Data_guides/tags/02_Governed_tags.md#system-tags>).

### Examples of system governed tags

System tags use reserved prefixes like `system.`, `class.`, `sap.`, and `ai.`. Azure Databricks adds new system tags over time. Frequently used examples include certification status, data classification, SAP personal data classification, and AI asset provenance:

- **`system.certification_status`**: Mark a table or other asset as `certified` or `deprecated` to communicate its trust level to data consumers. Certified assets display a check mark in Catalog Explorer; deprecated assets display a restricted icon. You can [automate tag assignment](<../automate_tag_assignment/_index.md>) to certify or deprecate assets at scale. See [Flag data as certified or deprecated](<../certify_deprecate_data.md>).
- **`class.*`**: A family of system tags that Azure Databricks Data Classification automatically applies to columns containing PII or other sensitive data. Examples include `class.email_address`, `class.us_ssn`, and `class.credit_card`. See [Data Classification](<../data_classification/_index.md>) for an overview, or [Supported classification tags](<../data_classification_tags/_index.md>) for the full list of supported tags.
- **`sap.PersonalData.*`**: A family of system tags that SAP Business Data Cloud (SAP BDC) syncs onto Unity Catalog tables to classify whether the underlying SAP data contains personal or sensitive information. Tags in this family include `sap.PersonalData.entitySemantics`, `sap.PersonalData.fieldSemantics`, `sap.PersonalData.isPotentiallyPersonal`, and `sap.PersonalData.isPotentiallySensitive`. See [SAP governance tags](<../../10_Data_sharing/semantic_metadata.md#sap-governance-tags>) for the full list of tags and allowed values.
- **`ai.*`**: A family of system tags that Azure Databricks applies to the foundation models and model services hosted in `system.ai`. These tags identify properties such as a model provider or model family. Tags in this family include `ai.model_creator` and `ai.model_family`. ABAC GRANT policies can match on these tags to grant privileges without naming each object. See [System tags on foundation models in `system.ai`](<../grant_policies/_index.md>).

## Constraints

- You can create a maximum of 1,000 governed tags per account.
- Each governed tag can have a maximum of 500 allowed values.

The following constraints apply to governed tag keys and values:

| Constraint | Rule |
| --- | --- |
| Maximum length | 256 characters |
| Encoding | UTF-8 (Unicode supported, including international letters, symbols, and emoji) |
| Case sensitivity | Case-sensitive |
| Disallowed characters | `* . / < > % & ? \ =` and control characters (ASCII 0–31) |
| Leading/trailing whitespace | Not allowed |
