---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/runs/03_Download_runs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/runs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View training results with MLflow runs - Download runs

[← Filter runs](<02_Filter_runs.md>) · [Delete runs →](<04_Delete_runs.md>) · section 3/6 of [View training results with MLflow runs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to use MLflow runs to view and analyze the results of a model training experiment, and how to manage and organize runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/runs](https://learn.microsoft.com/en-us/azure/databricks/mlflow/runs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can download runs from the Experiment details page as follows:

1. Click ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) to open the kebab menu.

   ![Kebab menu with download options on Experiments page.](<../../_media/download_runs_d15851_33ac45.png>)
2. To download a file in CSV format containing all runs shown (up to a maximum of 100), select **Download `<n>` runs**. MLflow creates and downloads a file with one run per row, containing the following fields for each run:

   ```
   Start Time, Duration, Run ID, Name, Source Type, Source Name, User, Status, <parameter1>, <parameter2>, ..., <metric1>, <metric2>, ...
   ```
3. If you want to download more than 100 runs or want to download runs programmatically, select **Download all runs**. A dialog opens showing a code snippet that you can copy or open in a notebook. After you run this code in a notebook cell, select **Download all rows** from the cell output.
