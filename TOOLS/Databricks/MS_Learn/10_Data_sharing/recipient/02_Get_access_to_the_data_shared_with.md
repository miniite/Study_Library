---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/recipient/02_Get_access_to_the_data_shared_with"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/recipient"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access data shared with you using OpenSharing (for recipients) - Get access to the data shared with you

[← OpenSharing and data recipients](<01_OpenSharing_and_data_recipients.md>) · [Read the shared data →](<03_Read_the_shared_data.md>) · section 2/3 of [Access data shared with you using OpenSharing (for recipients)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - This page shows how to access data that has been shared with you using OpenSharing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/recipient](https://learn.microsoft.com/en-us/azure/databricks/opensharing/recipient); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

How you access the data depends on which sharing protocol your provider used.

### Get access in the Databricks-to-Databricks model

In the Databricks-to-Databricks model, you access data differently depending on how your provider shared data with you.

After you have access to the data, you or someone on your team can configure granular data access on that data for your users. See [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<../read_data_databricks/_index.md>).

#### Access using email

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

If your provider shared data using email, Databricks sends you an email with the subject "<Organization> has shared data with you". The email includes a secure activation link. If your provider allowed both Azure Databricks and open sharing, you can choose how to access the data.

To accept these shares:

1. Open the email and click **Use an existing Databricks account** or **Create a free Databricks account**.
2. Log in to or create your Azure Databricks account using the same email address that received the OpenSharing email.
3. You must have the CREATE PROVIDER privilege at the metastore level on Azure Databricks. Request permission if needed and wait for a metastore admin to grant you the privilege.
4. Specify the metastore the shares should be in.

#### Access using sharing identifier

If a provider asks to share data with you using a *sharing identifier*, you must find the identifier for a Unity Catalog metastore attached to the workspace of your choice. Send it to your provider so they can create a recipient object that represents you. After they create shares and grant you access, you automatically gain read-only access to the data.

The sharing identifier is a string consisting of the metastore's cloud, region, and UUID (the unique identifier for the metastore), in the format `<cloud>:<region>:<uuid>`.

For example, in the following screenshot, the complete sharing identifier is `aws:us-west-2:19a84bee-54bc-43a2-87de-023d0ec16016`.

![example of a sharing identifier in Catalog Explorer](<../../_media/share_metastore_cc387a_54c613.png>)

Find your sharing identifier using Catalog Explorer, the Databricks Unity Catalog CLI, or the `CURRENT_METASTORE` SQL function in a Databricks notebook or Databricks SQL query.

##### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared with me** tab, click your Databricks sharing organization name in the upper right, and select **Copy sharing identifier**.

##### SQL

Your notebook or query must run on [standard or dedicated access mode](<../../18_Compute/configure/_index.md>) compute in the workspace you intend to use to access the shared data.

Run the following command in a notebook or the Databricks SQL query editor:

```sql
SELECT CURRENT_METASTORE();
```

##### CLI

Run the following command using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/). The sharing identifier is returned as the `global_metastore_id`.

```bash
databricks metastores summary
```

### Get access in the Databricks-to-Open sharing model

In the Databricks-to-Open sharing model:

1. The data provider sends you an activation URL or a portal URL over a secure channel, or Databricks sends you an email. An email invitation can't be forwarded. Follow the link to download a credential file or to access the data shared with you.

   Both bearer tokens and OAuth Client Credentials are supported.

   Important

   Don't share the activation link with anyone. You can download a credential file only once. If you visit the activation link again after the credential file has already downloaded, the **Download Credential File** button is disabled.

   If you lose the activation link before you use it, contact the data provider.
2. Store the credential file in a secure location.

   Don't share the credential file with anyone outside the group of users who should have access to the shared data. If you need to share it with someone in your organization, Databricks recommends using a password manager.

### Get access in the Open-to-Databricks model

In the Open-to-Databricks model:

1. The data provider uses the [open-source OpenSharing protocol](https://opensharing.io/) to create shares and add assets to the share.
2. The data provider sends you either an activation URL (over a secure channel) or a portal URL. You follow it to download a credential file or a URL that lets you access the data shared with you.

   Both bearer tokens and OAuth Client Credentials are supported.

   Important

   Don't share the activation link with anyone. You can download a credential file only once. If you visit the activation link again after the credential file has already downloaded, the **Download Credential File** button is disabled.

   If you lose the activation link before you use it, contact the data provider.
3. Store the credential file on your Azure Databricks workspace.

   Don't share the credential file with anyone outside the group of users who should have access to the shared data.
