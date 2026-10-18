---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/transform_data_synapse_notebook/04_Run_another_Synapse_notebook"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data-synapse-notebook"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data by running a Synapse Notebook - Run another Synapse notebook

[← Azure Synapse Analytics Notebook activity definition](<03_Azure_Synapse_Analytics_Notebook_a.md>) · [overview ↑](<_index.md>) · section 4/4 of [Transform data by running a Synapse Notebook](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to process or transform data by running a Synapse notebook in Azure Data Factory and Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data-synapse-notebook](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-synapse-notebook); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can reference other notebooks in a Synapse notebook activity via calling [%run magic](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/spark/apache-spark-development-using-notebooks#notebook-reference) or [mssparkutils notebook utilities](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/spark/microsoft-spark-utilities#notebook-utilities). Both support nesting function calls. The key differences of these two methods that you should consider based on your scenario are:

- [%run magic](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/spark/apache-spark-development-using-notebooks#notebook-reference) copies all cells from the referenced notebook to the %run cell and shares the variable context. When notebook1 references notebook2 via `%run notebook2` and notebook2 calls a [mssparkutils.notebook.exit](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/spark/microsoft-spark-utilities#exit-a-notebook) function, the cell execution in notebook1 will be stopped. We recommend you use %run magic when you want to "include" a notebook file.
- [mssparkutils notebook utilities](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/spark/microsoft-spark-utilities#notebook-utilities) calls the referenced notebook as a method or a function. The variable context isn't shared. When notebook1 references notebook2 via `mssparkutils.notebook.run("notebook2")` and notebook2 calls a [mssparkutils.notebook.exit](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/spark/microsoft-spark-utilities#exit-a-notebook) function, the cell execution in notebook1 will continue. We recommend you use mssparkutils notebook utilities when you want to  "import" a notebook.

## See Azure Synapse Analytics Notebook activity run history

Go to Pipeline runs under the **Monitor** tab, you'll see the pipeline you have triggered. Open the pipeline that contains notebook activity to see the run history.

![Screenshot of the input and output for a Notebook activity.](<../../_media/input_output_history_notebook_49018d.png>)

For Open notebook snapshot, this feature is not currently supported.

You can see the notebook activity input or output by selecting the input or Output button. If your pipeline failed with a user error, select the output to check the result field to see the detailed user error traceback.

![Screenshot of the output user error for a Notebook activity.](<../../_media/notebook_output_user_error_edb994.png>)
