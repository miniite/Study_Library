---
id: "TOOLS/Databricks/MS_Learn/23_Developers/install"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/install"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Install the Databricks IDE extension

**Learn page** · `install-set-up-deploy` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/install)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to install and open the Databricks extension for Visual Studio Code, and then configure a project for the extension to use.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/install](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/install); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to install and open the Databricks IDE extension, and then configure a project for the extension to use. See [Databricks IDE extension](<vscode_ext.md>).

## Requirements

To use the Databricks IDE extension:

- You must have at least one Azure Databricks workspace available, and the workspace must contain at least one Azure Databricks [cluster](<../18_Compute/compute.md>). If you do not have a cluster available, you can create a cluster as part of the Databricks IDE extension installation.

  Note

  Databricks SQL warehouses are not supported by this extension.
- You must have Visual Studio Code version 1.104.0 or above installed. To view your installed version, click **Code > About Visual Studio Code** from the main menu on Linux or macOS and **Help > About** on Windows. To download, install, and configure Visual Studio Code, see [Setting up Visual Studio Code](https://code.visualstudio.com/docs/setup/setup-overview).
- Visual Studio Code must be configured for Python coding, including the availability of a Python interpreter. For details, see [Getting Started with Python in VS Code](https://code.visualstudio.com/docs/python/python-tutorial).

## Install and open the extension

1. In Visual Studio Code, open the **Extensions** view (**View > Extensions** from the main menu).
2. In **Search Extensions in Marketplace**, enter **Databricks**.
3. Click the **Databricks** extension and then click **Install**.

   Note

   Be sure to choose the extension that is **Databricks** verified ownership.

   ![Install the extension from Extensions Marketplace](<../_media/install_ext_6fb70d_58aa80.png>)
4. Click **Reload Required**, or restart Visual Studio Code.
5. (Optional) When prompted, install AI tools so that your coding agents work effectively with Azure Databricks. See [Install and use AI tools](<configure/_index.md>).
6. To open the extension, on the sidebar, click the **Databricks** icon.
7. Configure the Databricks IDE extension to connect to your Azure Databricks workspace. See [Configure your Databricks project](<configure/_index.md>).

## Install a different version of the extension

If you want to install a specific version of the Databricks IDE extension, such as a previous version, or to upgrade to the release version, in Visual Studio Code, in the **Extensions** view (**View > Extensions** from the main menu):

1. Click **Databricks**, then click the **Uninstall** dropdown arrow.
2. Click **Install Another Version** and choose a version.

   ![Install another version of the extension](<../_media/install_another_version_d968ba_b2796b.png>)

   Alternatively, to upgrade to the release version, click **Switch to Release Version**.
3. To apply version change, click **Restart Extensions** or restart Visual Studio Code.

For more information, see the [Visual Studio Code extension documentation](https://code.visualstudio.com/docs/editor/extension-marketplace#_install-an-extension).

## Uninstall the extension

If you must uninstall the Databricks IDE extension, in Visual Studio Code, click **View > Extensions** from the main menu, then:

1. In the list of extensions, select the **Databricks** extension.
2. Click **Uninstall**.
3. Click **Reload Required**, or restart Visual Studio Code.
