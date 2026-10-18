---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/multi_domain/01_Prerequisites_Scenario"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/multi-domain"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Implement multi-domain column masking with sensitivity tiers - Prerequisites + Scenario

[← overview](<_index.md>) · [Step 2: Build sample data →](<02_Step_2_Build_sample_data.md>) · section 1/9 of [Implement multi-domain column masking with sensitivity tiers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Tutorial: implement domain-aware column masking with sensitivity tiers and region-based row filtering using AND conditions in ABAC MATCH COLUMNS.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/multi-domain](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/multi-domain); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

- Databricks Runtime 16.4 or above, or serverless compute.
- Account admin or workspace admin permissions (to create governed tags).
- `MANAGE` permission on the target catalog or schema.
- `EXECUTE` on the UDFs.
- Account groups: `hr_team`, `finance_team`, `marketing_team`, `us_team`, `eu_team`.

To create the required groups, go to **Workspace Settings** > **Identity and access** > **Groups**, click **Add group**, and create each one. Add yourself to at least `hr_team` and `us_team` to follow the HR + US perspective in Step 7.

Your organization maintains a central `employee_records` table shared across HR, Finance, and Marketing. Each team owns certain columns and should see their own data unmasked, but should not see other teams' sensitive data.

The tutorial uses a governed tag called `domain` to represent which team owns each column. The name is arbitrary. You can also use `team`, `department`, or `business_unit`. The key idea is that each column is assigned to exactly one owning group, and a second `sensitivity` tag controls how aggressively the data is masked for users outside that group.

| Column | `domain` tag | `sensitivity` tag | Authorized group |
| --- | --- | --- | --- |
| `employee_name` | `hr` | `internal` | `hr_team` |
| `ssn` | `hr` | `confidential` | `hr_team` |
| `email` | `marketing` | `internal` | `marketing_team` |
| `customer_list` | `marketing` | `confidential` | `marketing_team` |
| `cost_center` | `finance` | `internal` | `finance_team` |
| `salary_band` | `finance` | `confidential` | `finance_team` |

The masking behavior depends on the sensitivity level:

- **Internal**: users outside the owning group see a partial mask (first character + `***`).
- **Confidential**: users outside the owning group see `***REDACTED***`.

Users in multiple domain groups see all of their domains' columns unmasked.

## Step 1: Create governed tags

Create the following governed tags in the Catalog Explorer UI (**Catalog** > **Govern** > **Governed Tags** > **Create governed tag**):

| Tag key | Allowed values |
| --- | --- |
| `region` | *(key-only tag)* |
| `domain` | `hr`, `finance`, `marketing` |
| `sensitivity` | `internal`, `confidential` |

Warning

Tag data is stored as plain text and may be replicated globally. Do not use tag names, values, or descriptors that could compromise the security of your resources. For example, do not use tag names, values or descriptors that contain personal or sensitive information.
