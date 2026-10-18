---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/share_code"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/share-code"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Share code between Databricks notebooks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/notebooks/share-code)

<!-- explainer:start -->
> **From Microsoft Learn** - Share code between Databricks notebooks by creating Python files in the workspace and importing them into your notebooks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/share-code](https://learn.microsoft.com/en-us/azure/databricks/notebooks/share-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can modularize your code by creating Python files in the Azure Databricks workspace and importing them into your notebooks.

Databricks also supports multi-task jobs which allow you to combine notebooks into workflows with complex dependencies. For more information, see [Lakeflow Jobs](<../07_Data_Engineering/jobs.md>).

## Modularize your code using files

With Databricks Runtime 11.3 LTS and above, you can create and manage source code files in the Azure Databricks workspace, and then import these files into your notebooks as needed. You can also use a Databricks repo to sync your files with a Git repository. For details, see [Work with Python and R modules](<../06_Data_guides/workspace_modules.md>) and [Azure Databricks Git folders](<../23_Developers/repos.md>).

## Create a Python file

To create a file:

1. In the left sidebar, click **Workspace**.
2. Click **Create > File**. The file will open in an editor window and changes are saved automatically.
3. Enter a name for the file ending in `.py`.

## Import a file into a notebook

You can import a file into a notebook using standard Python import commands:

Suppose you have the following file:

![File that defines functions.](<../_media/functions_3de469_cb480b.png>)

You can import that file into a notebook and call the functions defined in the file:

![Import file into notebook.](<../_media/call_functions_81fd9a_6a74c3.png>)

## Import a file from another folder into a notebook

If a helper file is in another folder, you must use the full file path. To copy the full path, navigate to the file in your workspace and in the kebab menu, click **Copy URL/path > Full path**.

You can import a file from a different folder into a notebook as follows:

![Import file from another folder into a notebook.](<../_media/call_functions2_52df6b_6ca804.png>)

## Run a file

You can run a file from the editor. This is useful for testing. To run a file, place your cursor in the code area and select **Shift + Enter** to run the cell, or highlight code in the cell and press **Shift + Ctrl + Enter** to run only the selected code.

## Delete a file

See [Work with folders and folder objects](<../05_Workspace_UI/workspace_browser.md#folders>) and [Manage workspace objects](<../05_Workspace_UI/workspace_objects.md#objects>) for information about how to access the workspace menu and delete files or other items in the workspace.

## Rename a file

To change the title of an open file, click the title and edit inline or click **File > Rename**.

## Control access to a file

If your Azure Databricks account has the [Premium plan](https://databricks.com/product/pricing/platform-addons), you can use [Workspace access control](<../26_Security_compliance/access_control/_index.md>) to control who has access to a file.
