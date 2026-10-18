---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/multi_file_editor/13_FAQ"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop and debug ETL pipelines with the Lakeflow Pipelines Editor - FAQ

[← Limitations and known issues](<12_Limitations_and_known_issues.md>) · [overview ↑](<_index.md>) · section 13/13 of [Develop and debug ETL pipelines with the Lakeflow Pipelines Editor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/13)** - Develop and debug pipelines in the Lakeflow Pipelines Editor, an IDE with a multi-file code editor, pipeline graph, data previews, and selective execution.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor](https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. **Why use files and not notebooks for source code?**

   The cell-based execution of notebooks is not compatible with pipelines. Standard features of notebooks are either disabled or changed when working with pipelines, which leads to confusion for users familiar with notebook behavior.

   In the Lakeflow Pipelines Editor, the file editor is used as a foundation for a first-class editor for pipelines. Features are targeted explicitly to pipelines, like **Run table** ![Run Table Icon](<../../_media/refreshplayicon_47f93f_418851.svg>), rather than overloading familiar features with different behavior.
2. **Can I still use notebooks as source code?**

   Yes, you can. However, some features, such as **Run table** ![Run Table Icon](<../../_media/refreshplayicon_47f93f_418851.svg>) or **Run file**, are not present.

   If you have an existing pipeline using notebooks, it still works in the new editor. However, Databricks recommends switching to files for new pipelines.
3. **How can I add existing code to a newly created Pipeline?**

   You can add existing source code files to a new pipeline. To add a folder with existing files, follow these steps:

   1. Click **Settings**.
   2. Under **Source code** click **Configure paths**.
   3. Click **Add path** and choose the folder for the existing files.
   4. Click **Save**.

   You can also add individual files:

   1. Click **All files** in the pipeline asset browser.
   2. Navigate to your file, click ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>), and click **Include in pipeline**.

   Consider moving these files to the pipeline root folder. If left outside the pipeline root folder, they are shown in the **External files** section.
4. **Can I manage the Pipeline source code in Git?**

   You can manage your pipeline source in Git by choosing a Git folder when you initially create the pipeline.

   Note

   Managing your source in a Git folder adds version control for your source code. However, to version control your configuration, Databricks recommends using Declarative Automation Bundles to define the pipeline configuration in bundle configuration files that can be stored in Git (or another version control system). For more information, see [What are Declarative Automation Bundles?](<../../23_Developers/bundles_ac2b9f.md>).

   If you didn't create the pipeline in a Git folder initially, you can move your source to a Git folder. Databricks recommends using the editor action to move the entire root folder to a Git folder. This updates all settings accordingly. See [Root folder](#root-folder).

   To move the root folder to a Git folder in the pipeline asset browser:

   1. Click ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) for the root folder.
   2. Click **Move root folder**.
   3. Choose a new location for your root folder and click **Move**.

   See the [Root folder](#root-folder) section for more information.

   After the move, you see the familiar Git icon next to your root folder's name.

   Important

   To move the pipeline root folder, use the pipeline asset browser and the above steps. Moving it any other way breaks the pipeline configurations, and you must manually configure the correct folder path in **Settings**.
5. **Can I have multiple Pipelines in the same root folder?**

   You can, but Databricks recommends only having a single Pipeline per root folder.
6. **When should I run a dry run?**

   Click **Dry run** to check your code without updating the tables.
7. **When should I use temporary Views, and when should I use materialized views in my code?**

   Use temporary views when you do not want to materialize the data. For example, this is a step in a sequence of steps to prepare the data before it is ready to materialize using a streaming table or materialized view registered in the Catalog.
