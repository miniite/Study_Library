---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/environment_version_compatibility/02_Compatibility_scan"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/environment-version-compatibility"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Environment version compatibility - Compatibility scan

[← Limitations + Behavior changes](<01_Limitations_Behavior_changes.md>) · [Compatibility events reference →](<03_Compatibility_events_reference.md>) · section 2/4 of [Environment version compatibility](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Limitations, behavior changes, compatibility scan, and event reference for environment versions on Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/environment-version-compatibility](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/environment-version-compatibility); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The compatibility scan finds code patterns in your pipeline that would produce different results under an environment version, so you can fix them before a pipeline is [migrated automatically](<../environment_versions.md#auto-migration>). When the scan is enabled on a pipeline:

- Each update emits one `BehaviorChangeInSparkConnect` `WARN` event in the pipeline event log per detected pattern.
- The pipeline is not migrated to an environment version, and you cannot enable one yourself, until all compatibility warnings from the previous successful update are addressed.

This check doesn't apply to a pipeline that has no previous update, or that already has an environment version set.

### Enable the scan on a pipeline

You can enable the compatibility scan by adding the `pipelines.environmentVersion.enableCompatibilityScan` pipeline configuration. You can add configuration through the pipeline editor UI or by adding an entry to the pipeline configuration JSON.

**Through the UI**:

1. From the pipeline editor, click **Settings**.
2. Find the **Configuration** section in pipeline settings.
3. Click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **Add configuration**.
4. Enter `pipelines.environmentVersion.enableCompatibilityScan` as the key and `true` as the value.
5. Save the pipeline settings.

**In the pipeline JSON**:

Add the following entry to the `configuration` block:

```json
"configuration": {
  "pipelines.environmentVersion.enableCompatibilityScan": "true"
}
```

### Review and resolve compatibility warnings

To find and clear the patterns that block an environment version on your pipeline:

1. Run the pipeline in [dry run](<../updates/_index.md>) mode, then [query the pipeline event log](#find-events) for `BehaviorChangeInSparkConnect` `WARN` events. Each event reports one detected pattern. See [Compatibility events reference](#events) for the full list of issue codes, example patterns, and suggested fixes.
2. Update the pipeline code to remove the detected patterns following the suggested fix, and run the pipeline again.
3. Repeat until a successful update emits no more compatibility events. The pipeline can then be migrated automatically, and you can also [enable an environment version yourself](<../environment_versions.md#enable>).

Enabling an environment version runs the same safety checks whether Databricks migrates the pipeline automatically or you set `environment_version` yourself. A pipeline with unresolved compatibility warnings does not move to an environment version until the warnings are resolved. If the migration can't be completed safely, or fails for any reason, it stops before writing any data and the pipeline continues to run on its previous runtime.

When an update stops for one of these reasons, the pipeline event log and the update error message describe the cause and the steps to resolve it. Follow those steps and run the pipeline again to complete the migration. If you believe a compatibility warning is a false positive, resolve the flagged pattern or contact Azure Databricks support.
