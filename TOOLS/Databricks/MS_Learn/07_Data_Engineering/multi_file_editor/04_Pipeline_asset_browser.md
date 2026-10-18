---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/multi_file_editor/04_Pipeline_asset_browser"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop and debug ETL pipelines with the Lakeflow Pipelines Editor - Pipeline asset browser

[← Open an existing ETL pipeline](<03_Open_an_existing_ETL_pipeline.md>) · [Edit pipeline source files →](<05_Edit_pipeline_source_files.md>) · section 4/13 of [Develop and debug ETL pipelines with the Lakeflow Pipelines Editor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/13)** - Develop and debug pipelines in the Lakeflow Pipelines Editor, an IDE with a multi-file code editor, pipeline graph, data previews, and selective execution.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor](https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you are editing a pipeline, the left workspace sidebar uses a special mode called the *pipeline asset browser*. By default, the pipeline asset browser focuses on the pipeline root, and folders and files within the root. You can also choose to view **All files** to see files outside the root of the pipeline. The tabs opened in the pipeline editor while editing a specific pipeline are remembered, and when you switch to another pipeline, the tabs open the last time you edited that pipeline are restored.

Note

The editor also has contexts for editing SQL files (called the *Databricks SQL Editor*) and a general context for editing workspace files that are not SQL files or pipeline files. Each of these contexts remembers and restores the tabs that you had open the last time that you used that context. You can switch context from the top of the left sidebar. Click the header to choose between Workspace, SQL Editor, or recently edited pipelines.

![Switching editor contexts](<../../_media/context_switcher_a073d5_eac3a3.gif>)

When you open a file from the Workspace browser page, it opens in the corresponding editor for that file. If the file is associated with a pipeline, that is the Lakeflow Pipelines Editor.

To open a file that isn't part of the pipeline, but retain the pipeline context, open the file from the asset browser's **All files** tab.

The pipeline asset browser has two tabs:

- **Pipeline**: This is where you can find all files associated with the pipeline. You can create, delete, rename, and organize them into folders. This tab also includes shortcuts for pipeline configuration, and a graphical view of recent runs.
- **All files**: All other workspace assets are available here. This can be useful for finding files to add to the pipeline, or viewing other files related to the pipeline, such as a YAML file that defines a Declarative Automation Bundles.

![Pipeline asset browser](<../../_media/dlt_multi_file_editor_pipeline_asset_bro_d770f6.png>)

You can have the following types of files in your pipeline:

- [**Source code files**](#source-code-files): These files are part of the pipeline's source code definition, which can be seen in **Settings**. Databricks recommends always storing source code files inside the [pipeline root folder](#root-folder); otherwise, they are shown in an [external file](#external-files) section at the bottom of the browser and have a less rich feature set.
- [**Non-source code files**](#non-source-code-files): These files are stored inside the pipeline root folder but are not part of the pipeline source code definition.

Important

You must use the pipeline asset browser under the **Pipeline** tab to manage files and folders for your pipeline. This updates the pipeline settings correctly. Moving or renaming files and folders from your workspace browser or the **All files** tab breaks the pipeline configuration, and you must then resolve this manually in **Settings**.

### Root folder

The pipeline asset browser is anchored in a pipeline root folder. When you create a new pipeline, the pipeline root folder is created in your user home folder.

You can change the root folder in the pipeline asset browser. This is useful if you created a pipeline in a folder and later want to move everything to a different folder. For example, you created the pipeline in a normal folder and want to move the source code to a Git folder for version control.

1. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) overflow menu for the root folder.
2. Click **Configure new root folder**.
3. Under **Pipeline root folder** click ![Folder Icon](<../../_media/folder_3e4819_932b92.png>) and choose another folder as the pipeline root folder.
4. Click **Save**.

![Change pipeline root folder](<../../_media/dlt_multi_file_editor_change_root_folder_99d2e9.png>)

In the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) for the root folder, you can also click **Rename root folder** to rename the folder name. Here, you can also click **Move root folder** to move the root folder, for example, into a Git folder.

You can also change the pipeline root folder in settings:

1. Click **Settings**.
2. Under **Code assets** click **Configure paths**.
3. Click ![Folder Icon](<../../_media/folder_3e4819_932b92.png>) to change the folder under **Pipeline root folder**.
4. Click **Save**.

Note

If you change the pipeline root folder, the file list displayed by the pipeline asset browser is affected, as the files in the previous root folder are shown as external files.

#### Existing pipeline with no root folder

An existing pipeline created using the [legacy notebook editing experience](<../notebook_devex.md>) won't have a root folder configured. When you open a pipeline that doesn't have a root folder configured, if you wish to configure the root folder for your pipeline, follow these steps:

1. In the pipeline asset browser, click **Configure**.
2. Click ![Folder Icon](<../../_media/folder_3e4819_932b92.png>) to select the root folder under **Pipeline root folder**.
3. Click **Save**.

![No pipeline root folder](<../../_media/dlt_multi_file_editor_no_root_folder_d3c_d02cc5.png>)

### Default folder structure

When you create a new pipeline, a default folder structure is created. This is the recommended structure for organizing your pipeline source and non-source code files, as described below.

A small number of sample code files are created in this folder structure.

| Folder name | Recommended location for these types of files |
| --- | --- |
| `<pipeline_root_folder>` | Root folder that contains all folders and files for your pipeline. |
| `transformations` | Source code files, such as Python or SQL code files with table definitions. |
| `explorations` | Non-source code files, such as notebooks, queries, and code files used for explorative data analysis. |
| `utilities` | Non-source code files with Python modules that can be imported from other code files. If you choose SQL as your language for sample code, this folder is not created. |

You can rename the folder names or change the structure to fit your workflow. To add a new source code folder, follow these steps:

1. Click **Add** in the pipeline asset browser.
2. Click **Create pipeline source code folder**.
3. Enter a folder name and click **Create**.

### Source code files

Source code files are part of the pipeline's source code definition. When you run the pipeline, these files are evaluated. Files and folders part of the source code definition have a special icon with a mini Pipeline icon superimposed.

To add a new source code file:

1. Click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) next to the root folder.
2. Click **Transformation**.
3. Enter a **Name** for the file and select **Python** or **SQL** as the **Language**.
4. Click **Create**.

Use the in-line helpers to start writing code using ![Sparkle genie code icon.](<../../_media/sparklegeniecodeicon_28f1d3_d802db.svg>) Genie Code or generate short code snippets for the desired dataset type (for example, materialized view or streaming table).

A `transformations` folder for source code is created by default when you create a new pipeline. This folder is the recommended location for pipeline source code, such as Python or SQL code files with pipeline table definitions.

### Non-source code files

Non-source code files are stored inside the pipeline root folder but are not part of the pipeline source code definition. These files are not evaluated when you run the pipeline. Non-source code files cannot be [external files](#external-files).

You can use this for files related to your work on the pipeline that you'd like to store together with the source code. For example:

- Notebooks that you use for ad hoc explorations executed on compute outside the lifecycle of a pipeline.
- Python modules that are not to be evaluated with your source code unless you explicitly import these modules inside your source code files.

To add a new non-source code file:

1. Click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) next to the root folder.
2. Click **Exploration** or **Utility**.
3. Enter a **Name** for the file.
4. Click **Create**.

When you create a new pipeline, the following folders for non-source code files are created by default:

| Folder name | Description |
| --- | --- |
| `explorations` | This folder is the recommended location for notebooks, queries, dashboards, and other files and then run them on compute, as you would normally do outside of a pipeline's execution lifecycle. |
| `utilities` | This folder is the recommended location for Python modules that can be imported from other files via direct imports expressed as `from <filename> import`, as long as their parent folder is hierarchically under the root folder. |

You can also import Python modules located outside the root folder, but in that case, you must append the folder path to `sys.path` in your Python code:

```python
import sys, os
sys.path.append(os.path.abspath('<alternate_path_for_utilities>/utilities'))
from utils import *
```

### External files

The pipeline browser's **External files** section shows source code files outside the root folder.

To move an external file to the root folder, such as the `transformations` folder, follow these steps:

1. Click ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) for the file in the assets browser and click **Move**.
2. Choose the folder to which you want to move the file and click **Move**.

### Files associated with multiple pipelines

A badge is shown in the file's header if a file is associated with more than one pipeline. It has a count of associated pipelines and allows switching to the other ones.

### All files section

In addition to the **Pipeline** section, there is an **All files** section, where you can open any file in your workspace. Here you can:

- Open files outside the root folder in a tab without leaving the Lakeflow Pipelines Editor.
- Navigate to another pipeline's source code files and open them. This opens the file in the editor, and give you a banner with the option to switch focus in the editor to this second pipeline.
- Move files to the pipeline's root folder.
- Include files outside the root folder in the pipeline source code definition.
