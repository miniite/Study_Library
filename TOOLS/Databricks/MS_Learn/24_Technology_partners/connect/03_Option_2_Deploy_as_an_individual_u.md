---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/connect/03_Option_2_Deploy_as_an_individual_u"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up the Azure Databricks Excel Add-in - Option 2: Deploy as an individual user

[← Option 1: Deploy from Microsoft 365 admin center](<02_Option_1_Deploy_from_Microsoft_365.md>) · [Sign in to the add-in →](<04_Sign_in_to_the_add_in.md>) · section 3/5 of [Set up the Azure Databricks Excel Add-in](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Set up the Databricks Excel Add-in, deploy it for your organization, and sign in with SSO to connect workspaces to Excel for the web, Windows, or macOS.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/connect](https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Installation steps vary depending on your Excel platform. Download and set up the add-in file provided in the [Prerequisites](#xml-prereqs).

### Excel for the web

To install and connect to the Excel Add-in in Excel for the web do the following:

1. Open Excel for the web and create or open a workbook.
2. Under the Home tab, click **Add-ins** > **Advanced**.
3. Click **Upload My Add-in**.
4. Upload the add-in file.
5. Click **Upload**.
6. Find and click the Azure Databricks Add-in from the **Add-ins** menu.
7. Sign in to your Azure Databricks account. If there is an error, make sure to enable pop-up dialogs.
8. If you configured multiple workspace URLs, select the desired Azure Databricks account name. You only need to select a specific workspace if the URLs are within the same account. For more information on account names, see [Locate your account ID](<../../25_Administration/account_settings.md#account-id>).

### Excel Desktop (Windows)

Don't install the add-in from the **Store** tab. An add-in installed this way doesn't connect to your workspace. Install the Excel Add-in in Excel Desktop for Windows from the **Shared Folder** tab:

1. Create a folder named `Manifest` on your local drive (for example, `C:\Manifest`).
2. Copy the add-in file to the `C:\Manifest` folder.
3. Open the folder properties and share the folder:
   1. Right-click the `Manifest` folder and select **Properties**.
   2. Click **Sharing** > **Share** and add yourself as a user with read and write permissions.
4. Open Excel Desktop.
5. Configure Excel to trust the manifest folder:
   1. Click **File** > **Options** > **Trust Center** > **Trust Center Settings**.
   2. In the sidebar, click **Trusted Add-in Catalogs**.
   3. In **Catalog Url**, enter the path to the shared folder where the add-in file is located (for example, `\\YourComputerName\Manifest`).
   4. Click **Add catalog**.
   5. Select the **Show in Menu** checkbox.
   6. Click **OK** to save your changes.
6. Restart Excel Desktop.
7. Under the Home tab, click **Add-ins** > **More Add-ins**.
8. Under **Shared Folder**, select **Azure Databricks Add-in for Excel**.
9. Complete the sign-in process to your Azure Databricks account.
10. If you configured multiple workspace URLs, select the desired Azure Databricks account name. You only need to select a specific workspace if the URLs are within the same account. For more information on account names, see [Locate your account ID](<../../25_Administration/account_settings.md#account-id>).

### Excel Desktop (macOS)

To install the Excel Add-in in Excel Desktop for macOS do the following:

1. Copy the add-in file to your Microsoft Office Add-ins folder. If the `wef` folder doesn't exist, create it.

   ```
   /Users/<your-username>/Library/Containers/com.microsoft.Excel/Data/Documents/wef
   ```
2. Open or restart Excel Desktop.
3. In the navigation bar, click **Add-ins** > **My Add-ins**.
4. Click the Azure Databricks Add-in.
5. Complete the sign-in process to your Azure Databricks account.
6. If you configured multiple workspace URLs, select the desired Azure Databricks account name. You only need to select a specific workspace if the URLs are within the same account. For more information on account names, see [Locate your account ID](<../../25_Administration/account_settings.md#account-id>).
