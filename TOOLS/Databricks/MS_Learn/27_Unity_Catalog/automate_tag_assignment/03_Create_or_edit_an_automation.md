---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/automate_tag_assignment/03_Create_or_edit_an_automation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/automate-tag-assignment"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate tag assignment - Create or edit an automation

[← Enable tag automations](<02_Enable_tag_automations.md>) · [Limitations →](<04_Limitations.md>) · section 3/4 of [Automate tag assignment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Build a tag automation that assigns governed tags to Unity Catalog tables and volumes at scale, review its matches with a dry run, notify data owners, and monitor its runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/automate-tag-assignment](https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/automate-tag-assignment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends describing the automation you want to Genie in natural language and letting it build the rule for you. Genie sets the scope, conditions, and action, and you can review and adjust everything before you save.

1. In Catalog Explorer, open the **Governed Tags** page and click the **Automations** tab.

   ![The Automations tab of the Governed Tags page, listing automations with their last run, assets targeted, creator, trigger, description, and status.](<../../_media/automations_list_9cf635_6be087.png>)
2. Click **Create automation**.
3. In the prompt field, describe the automation you want, or start from a suggestion from Genie.
4. Review what Genie generated and adjust any part of it.

You can also fill in the form yourself:

1. In the **Scope** section, select a catalog, optionally narrow it to specific schemas, and choose whether the automation targets tables or volumes.
2. In the **Condition** section, add the conditions an asset must match, using **Match all** or **Match any**. See [Conditions reference](#conditions-reference).
3. In the **Action** section, select **Add tag** or **Remove tag**, choose the governed tag key and value, and select **Override existing value** to replace a value an asset already carries. See [Notify users](#notify-users).
4. Continue to the **Schedule and details** step, then select **Manual** to run the automation on demand or **Recurring schedule** to run it automatically.
5. In the **Details** section, enter a name and description, then click **Dry run**.

Saving a new automation creates it and starts a dry run, which records the assets the automation would match without assigning any tags. Review the matched assets, and if they aren't what you expect, adjust the conditions and click **Dry run** again. When you're satisfied, click **Enable automation**.

To edit an existing automation, open it from the **Automations** tab and click **Edit**. You can change its conditions, schedule, name, and description, but not its scope or action. To change either of those, create a new automation.

### Example: certify tables that meet your readiness criteria

To certify tables that pass your quality bar, create an automation that assigns the certification tag to every table that matches:

1. For **Condition**, select **Match all** and add criteria so that only ready tables match:
   - The owner **is one of** the principals responsible for production data.
   - The table has a description.
   - The table had more than 100 read queries in the last 30 days.
2. For **Action**, assign the `system.certification_status` tag with the value `certified`.

### Example: roll up column sensitivity to a table-level sensitivity tier

To keep table-level classification in sync with sensitive columns found by Data Classification, create an automation that tags a table when any of its columns carries a sensitivity tag:

1. For **Condition**, select **Match any** and add **Column tag** criteria so that a table matches if any of its columns carries `class.us_driver_license`, `class.us_passport`, `class.us_ssn`, or `class.us_itin`.
2. For **Action**, assign your table-level sensitivity tier tag with the value `restricted`, and select **Override existing value** so that tables carrying a lower tier are updated.

Build a similar automation for each tier you use, matching the classification tags that warrant it.

### Conditions reference

The following table lists the conditions you can add in the **Condition** section. Conditions that apply to tables only, such as **Column tag** and the query usage conditions, are not offered when an automation's scope targets volumes:

| Condition | What it matches | Examples |
| --- | --- | --- |
| **Tag** and **Tag value** | Existing governed tags on the asset. Select from the governed tags in your account. | `cost_center` equals `finance`. To match a family of tag keys, such as every `class.` tag, use the **starts with** operator and enter `class.` |
| **Column tag** | Governed tags on the asset's columns. Applies to tables only. | Any column carries `class.email_address` or `class.us_ssn` |
| **Read query count** and **Write query count** | The number of queries against the asset in the last 30 days. Applies to tables only. | Read query count equals `0` to find unused tables, or is greater than `100` to find heavily used ones |
| **Last queried** | The number of days since the asset was last queried. Applies to tables only. | Last queried more than `90` days ago |
| **Created date** and **Last updated** | The number of days since the asset was created or last altered. | Last updated more than `90` days ago, or within the last `30` days |
| **Owner** | The asset's owner, matched against principals you select with **is one of** or **is not one of**. Matching is on the owner itself, so selecting a group matches only assets owned by that group, not assets owned by its members. | Owner **is one of** your data platform admins |
| **Description** | Whether the asset has a description, using **exists** or **does not exist**. | Description **does not exist**, to flag undocumented tables |
| **Name** | Whether the asset's name contains a string, using **contains** or **does not contain**. | Name contains `_staging` |

## Notify users

To notify users when an automation updates assets, turn on **Notify users via email** in the **Action** section, then select who to notify:

- **Asset owners**: Notify each matched asset's owner.
- **Specific users**: Notify a list of users that you provide, regardless of who owns the matched assets. These recipients get one summary covering all matched assets.

Notifications report only on assets that were modified during a run, so a dry run doesn't send any.

## Review run history

The run history on an automation's details page covers both dry runs and live runs. For each run, you can see its state, when it **Started**, how many **Assets** it matched, and its **Duration**. Dry runs are marked so you can tell them apart from runs that assigned tags. Click a run to see the assets it matched.

## Enable or disable an automation

An automation's **Status** is either **Pending review** or **Enabled**:

- **Pending review**: The automation does not assign or remove tags. You can dry run it as often as you like.
- **Enabled**: The automation runs on its schedule, assigning and removing tags on matched assets.

Open an automation and click **Enable automation** to enable it, or **Disable automation** to return it to **Pending review**. Disabling stops the automation's schedule and prevents manual runs, but does not stop a run that is already in progress. To run an enabled automation immediately, click **Run**.
