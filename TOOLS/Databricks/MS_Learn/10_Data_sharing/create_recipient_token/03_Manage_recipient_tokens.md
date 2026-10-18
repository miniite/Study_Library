---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_recipient_token/03_Manage_recipient_tokens"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-token"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a recipient object for non-Databricks users using bearer tokens (Databricks-to-Open sharing) - Manage recipient tokens

[← Send the recipient their connection information](<02_Send_the_recipient_their_connectio.md>) · [overview ↑](<_index.md>) · section 3/3 of [Create a recipient object for non-Databricks users using bearer tokens (Databricks-to-Open sharing)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to use Azure Databricks to create OpenSharing recipients who do not have access to a Unity Catalog-enabled Databricks workspace and grant those recipients access to securely shared data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-token](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-recipient-token); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you are sharing data with a recipient using the Databricks-to-Open sharing bearer token flow, you may need to rotate that recipient's token. Rotating a token consists of setting an existing token to expire and replacing it with a new token and activation URL.

You should rotate a recipient's token and generate a new activation URL in the following circumstances:

- When the existing recipient token is about to expire.
- If a recipient loses their activation URL or if it is compromised.
- If the credential is corrupted, lost, or compromised after it is downloaded by a recipient.
- When you modify the recipient token lifetime for a metastore. See [Modify the recipient token lifetime](#modify-recipient-token-lifetime).

### Security considerations for tokens

At any given time, a recipient can have at most two tokens: an active token and a rotated token. The rotated token is one that has been set to expire and be replaced by the active token. Until the rotated token expires, attempting to rotate the token again results in an error.

When you rotate a recipient's token, you can optionally set `--existing-token-expire-in-seconds` to the number of seconds before the existing recipient token (the one being rotated) expires. If you set the value to `0`, the existing recipient token expires immediately.

Databricks recommends that you set `--existing-token-expire-in-seconds` to a relatively short period that gives the recipient organization time to access the new activation URL while minimizing the amount of time that the recipient has two active tokens. If you suspect that the existing recipient token is compromised, Databricks recommends that you force it to expire immediately.

If a recipient's existing activation URL has never been accessed, rotating the existing token invalidates that activation URL and replaces it with a new one.

If all recipient tokens have expired, rotating the token replaces the existing activation URL with a new one. Databricks recommends that you promptly rotate or drop a recipient whose token has expired.

If a recipient activation URL is inadvertently sent to the wrong person or is sent over an insecure channel, Databricks recommends that you:

1. [Revoke the recipient's access to the share](<../grant_access.md#revoke>).
2. Rotate the recipient and set `--existing-token-expire-in-seconds` to `0`.
3. Share the new activation URL with the intended recipient over a secure channel.
4. After the activation URL has been accessed, grant the recipient access to the share again.

In extreme situations, instead of rotating the recipient's token, you can [drop](<../manage_recipients/_index.md>) and re-create the recipient.

### Rotate a recipient's token

To rotate a recipient's token, you can use Catalog Explorer or the Databricks Unity Catalog CLI.

**Permissions required**: Recipient object owner.

Note

After you share the new activation link, the recipient must apply the new credential on their side. If the recipient imported the credential as a provider object in Unity Catalog, they must update the provider object with the Databricks REST API. See [Rotate credentials for open recipients](<../manage_provider/_index.md>).

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. In the left pane, expand the **OpenSharing** menu and select **Shared by me**.
4. On the **Shared by me** tab, click **Recipients**, and select the recipient.
5. In the rightmost column, under **Token management**, next to **Token expiration**, click **Rotate**.
6. On the **Rotate token** dialog, set the token to expire either immediately or for a set period of time. For advice about when to expire existing tokens, see [Security considerations for tokens](#security-considerations).
7. Click **Rotate**.
8. On the **Details** tab, copy the new **Activation link** and share it with the recipient over a secure channel. See [Send the recipient their connection information](#get-activation-link).

#### CLI

1. Run the following command using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/). Replace the placeholder values:

   - `<recipient-name>`: the name of the recipient.
   - `<expiration-seconds>`: The number of seconds until the existing recipient token should expire. During this period, the existing token continues to work. A value of `0` means the existing token expires immediately. For advice about when to expire existing tokens, see [Security considerations for tokens](#security-considerations).

   ```bash
   databricks recipients rotate-token \
   <recipient-name> \
   <expiration-seconds>
   ```
2. Get the recipient's new activation link and share it with the recipient over a secure channel. See [Send the recipient their connection information](#get-activation-link).

### Update recipient token lifetime

To update the lifetime of an existing recipient token, use Catalog Explorer.

**Permissions required**: Recipient object owner.

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. In the left pane, expand the **OpenSharing** menu and select **Shared by me**.
4. On the **Shared by me** tab, click **Recipients**, and select the recipient.
5. In the rightmost column, under **Token management**, next to **Token expiration**, click **Update**.
6. On the **Edit recipient token lifetime** dialog, set the new token lifetime. For advice about when to expire existing tokens, see [Security considerations for tokens](#security-considerations).
7. Click **Save**.

### Modify the recipient token lifetime

If you need to modify the default recipient token lifetime for your Unity Catalog metastore, you can use Catalog Explorer or the Databricks Unity Catalog CLI.

Note

The recipient token lifetime for existing recipients is not updated automatically when you change the default recipient token lifetime for a metastore. In order to apply the new token lifetime to a given recipient, you must rotate their token. See [Manage recipient tokens](#rotate-credential).

**Permissions required**: Account admin.

#### Catalog Explorer

1. Log in to the [account console](https://accounts.azuredatabricks.net).
2. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. Click the metastore name.
4. Under **OpenSharing recipient token lifetime**, click **Edit**.
5. Enable **Set expiration**.
6. Enter a number of seconds, minutes, hours, or days, and select the unit of measure. Tokens are valid for a maximum of one year after creation.
7. Click **Save**.

#### CLI

Run the following command using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/). Replace `12a345b6-7890-1cd2-3456-e789f0a12b34` with the metastore UUID, and replace `86400` with number of seconds before the recipient token expires. Tokens are valid for a maximum of one year after creation.

```bash
databricks metastores update \
12a345b6-7890-1cd2-3456-e789f0a12b34 \
--delta-sharing-recipient-token-lifetime-in-seconds 86400
```

## Additional resources

- [Manage access to OpenSharing data shares (for providers)](<../grant_access.md>)
- [Manage data recipients for OpenSharing](<../manage_recipients/_index.md>)
- [Restrict OpenSharing recipient access using IP access lists (Databricks-to-Open sharing)](<../access_list.md>)
