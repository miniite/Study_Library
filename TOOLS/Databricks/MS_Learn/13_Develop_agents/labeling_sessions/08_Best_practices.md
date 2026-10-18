---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/labeling_sessions/08_Best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-sessions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage labeling sessions - Best practices

[← Sync to evaluation datasets](<07_Sync_to_evaluation_datasets.md>) · [overview ↑](<_index.md>) · section 8/8 of [Create and manage labeling sessions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - MLflow labeling sessions organize a set of traces for domain experts to review in the Review App, so you can collect expert feedback and curate evaluation datasets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-sessions](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-sessions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Session organization

- Use clear, descriptive, date-stamped names, such as `customer_service_review_march_2024`.
- Keep sessions focused on specific evaluation goals or time periods.
- Aim for 25-100 traces per session to avoid reviewer fatigue.
- Always store the `session.mlflow_run_id` when you create a session. Use the run ID for programmatic access instead of relying on session names, as the session name might not be unique.

  ```python
  import mlflow.genai.labeling as labeling

  # Good: Store run ID for later reference
  session = labeling.create_labeling_session(name="my_session", ...)
  session_run_id = session.mlflow_run_id  # Store this!

  # Later: Use run ID to find session via mlflow.search_runs()
  # rather than searching by name through all sessions
  ```

### User management

- Assign users based on domain expertise and availability.
- Distribute labeling work evenly across multiple experts.
- Remember that users must have access to the Databricks workspace.

## Additional resources

- [Label existing traces](<../label_existing_traces/_index.md>) - Step-by-step guide using labeling sessions
- [Create custom labeling schemas](<../labeling_schemas/_index.md>) - Define structured feedback questions
- [Build evaluation datasets](<../build_eval_dataset/_index.md>) - Convert labeled sessions into test datasets

**Next step:** [Collect structured human feedback with review queues](<../review_queues/_index.md>)
