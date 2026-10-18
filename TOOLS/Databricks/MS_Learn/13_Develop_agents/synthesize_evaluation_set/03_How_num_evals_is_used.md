---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/synthesize_evaluation_set/03_How_num_evals_is_used"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-evaluation/synthesize-evaluation-set"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Synthesize evaluation sets - How `num_evals` is used

[← Example](<02_Example.md>) · [Information about the models powering synthetic data →](<04_Information_about_the_models_power.md>) · section 3/4 of [Synthesize evaluation sets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn about how to synthesize evaluation sets from documents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-evaluation/synthesize-evaluation-set](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-evaluation/synthesize-evaluation-set); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`num_evals` is the total number of evaluations generated for the set of documents. The function distributes these evaluations across the documents while trying to account for differences in document size. That is, it tries to maintain approximately the same number of questions per page across the document set.

If `num_evals` is less than the number of documents, some documents will not have any evaluations generated. The DataFrame returned by the function includes a column with the `source_doc_ids` that were used to generate evaluations. You can use this column to join back to your original DataFrame to generate evals for the documents that were skipped.

To help estimate the `num_evals` for a desired coverage, we provide the `estimate_synthetic_num_evals` method:

```python
from databricks.agents.evals import estimate_synthetic_num_evals

num_evals = estimate_synthetic_num_evals(
  docs, # Same docs as before.
  eval_per_x_tokens = 1000 # Generate 1 eval for every x tokens to control the coverage level.
)
```

## Create a synthetic evaluation set — example notebook

See the following notebook for example code to create a synthetic evaluation set.

#### Synthetic evaluations example notebook

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/synthetic-evals-notebook.html)
