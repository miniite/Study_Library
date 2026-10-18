---
id: "TOOLS/Databricks/MS_Learn/23_Developers/troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/troubleshooting"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot the Databricks IDE extension

**Learn page** · `troubleshooting` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/troubleshooting)

<!-- explainer:start -->
> **From Microsoft Learn** - Troubleshoot common issues with the Databricks extension for Visual Studio Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/troubleshooting](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article provides information about common errors that occur when using the Databricks IDE extension, as well as troubleshooting information. See [Databricks IDE extension](<vscode_ext.md>).

## View Databricks log output

The Databricks extension provides detailed log output in the Visual Studio Code **View > Output** panel when executing any type of command. You can use these logs to confirm success and to see any issues that might have occurred. Depending on the command, these logs are found in the following output channels:

- Databricks Bundle Logs
- Databricks Connect
- Databricks Logs
- Databricks Notebook

To switch output channels, select the dropdown in the top right corner of the Visual Studio Code **Output** view.

The **Output** view shows truncated information if **Logs: Enabled** is checked or `databricks.logs.enabled` is set to `true`. To show more information, change the following settings, as described in [Settings for the Databricks IDE extension](<settings.md>):

- **Logs: Max Array Length** or `databricks.logs.maxArrayLength`
- **Logs: Max Field Length** or `databricks.logs.maxFieldLength`
- **Logs: Truncation Depth** or `databricks.logs.truncationDepth`

## Error when synchronizing through a proxy

**Issue**: When you try to run the Databricks IDE extension to synchronize your local project through a proxy, an error message similar to the following appears, and the synchronization operation is unsuccessful: `Get "https://<workspace-instance>/api/2.0/preview/scim/v2/Me": EOF`.

**Possible cause**: Visual Studio Code does not know how to find the proxy.

**Recommended solution**: Restart Visual Studio Code from your terminal by running the following command, and then try synchronizing again:

```bash
env HTTPS_PROXY=<proxy-url>:<port> code
```

In the preceding command:

- Replace `<proxy-url>` with the full URL to your proxy.
- Replace `<port>` with the correct port on your proxy.

## Error: “spawn unknown system error -86” when you try to synchronize local code

**Issue**: When you try to synchronize local code in a project to a remote Azure Databricks workspace, the **Terminal** shows that synchronization has started but displays only the error message `spawn unknown system error -86`. Also, the **Sync Destination** section of the **Configuration** pane remains in a pending state.

**Possible cause**: The wrong version of the Databricks IDE extension is installed for your development machine's operating system.

**Recommended solution**: [Uninstall the extension](<install.md#uninstall-the-extension>), and then [Install and open the extension](<install.md#install-and-open-the-extension>) for your development machine's operating system from the beginning.

### Send usage logs to Databricks

If you have issues synchronizing local code to a remote Azure Databricks workspace, you can send usage logs and related information to Databricks Support by doing the following:

1. Turn on logging by checking the **Logs: Enabled** setting, or setting `databricks.logs.enabled` to `true`, as described in [Settings for the Databricks IDE extension](<settings.md>). Be sure to restart Visual Studio Code after you turn on logging.
2. Attempt to reproduce your issue.
3. From the **Command Palette** (**View > Command Palette** from the main menu), run the **Databricks: Open full logs** command.
4. Send the `databricks-cli-logs.json` and `sdk-and-extension-logs.json` files that appear to Databricks Support.
5. Also copy the contents of the **Terminal** (**View > Terminal**) in the context of the issue, and send this content to Databricks Support.

To send error logs that are not about code synchronization issues to Databricks Support:

1. From the **Command Palette** (**View > Command Palette**), run the **Databricks: Open full logs** command.
2. Send only the `sdk-and-extension-logs.json` file that appears to Databricks Support.
