---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/de_agent/04_Migrate_from_other_ETL_frameworks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/de-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Genie Code for pipeline development - Migrate from other ETL frameworks to Lakeflow pipelines

[← Capabilities](<03_Capabilities.md>) · [overview ↑](<_index.md>) · section 4/4 of [Use Genie Code for pipeline development](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Genie Code in the Lakeflow Pipelines Editor builds a pipeline end to end: it edits source files, runs updates, and fixes errors from one prompt.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/de-agent](https://learn.microsoft.com/en-us/azure/databricks/ldp/de-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Genie Code can migrate an existing data transformation project into a Lakeflow pipeline. You point it at your uploaded project, and it plans and runs the migration end-to-end. This migration capability is part of [Lakebridge](https://databrickslabs.github.io/lakebridge/) and is also available through the Lakebridge [Switch](https://databrickslabs.github.io/lakebridge/docs/transpile/pluggable_transpilers/switch) transpiler.

Note

Migration currently supports dbt and Informatica projects only. Support for additional sources is planned.

### Migrate a project

1. **Upload the project to Databricks.** Use one of the following:

   - **Catalog**: open a Volume, then **Upload to this Volume**.
   - **Workspace**: open a directory, then click ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) > **Import**.
2. **Create an empty Lakeflow pipeline.** Go to **Jobs & Pipelines** and create an **ETL pipeline**.
3. **Ask Genie Code to migrate it.** Open Genie Code and prompt it with the path to your uploaded project, for example:

   Tip

   Migrate the project at /Volumes/my\_catalog/my\_schema/my\_volume/my\_project

### How the migration works

After you start the migration, Genie Code generates a plan and then executes it:

1. **Read the source.** It reads the source project to understand its models, transformations, and dependencies.
2. **Gather inputs.** It pauses to ask for any required inputs, such as whether to generate SQL or Python pipeline source.
3. **Research and generate an intermediate representation (IR).** It analyzes the project and builds an intermediate representation that captures the pipeline's logic independent of the source tool.
4. **Convert, validate, and repair.** It converts the IR into pipeline source, validates the result, and iterates in a repair loop until the pipeline is correct.

Note

Review the migrated pipeline source and run the pipeline to confirm the results match the original project before relying on it in production.

## Examples

Try the following prompts to get started:

- "Build and run a medallion architecture pipeline for fraud detection using the table transactions and customers in my\_catalog.my\_schema."
- "Explain every step of this pipeline."
- "Fix the failure in this pipeline."

## Additional resources

- Learn more about [Databricks AI assistive features](<../../11_Genie/databricks_ai.md>)
- Get tips to [Tips to improve Genie Code responses](<../../11_Genie/tips.md>)
- Use [Genie Code for data science](<../../11_Genie/ds_agent.md>), for data discovery and exploration
- Use [Genie Code for dashboard authoring](<../../11_Genie/dashboard_agent.md>)
- Use [Use Genie Code for intelligent document processing](<../../13_Develop_agents/genie_code_document_processing.md>), to build document processing pipelines
- Explore the [Lakeflow Pipelines Editor](<../multi_file_editor/_index.md>)
