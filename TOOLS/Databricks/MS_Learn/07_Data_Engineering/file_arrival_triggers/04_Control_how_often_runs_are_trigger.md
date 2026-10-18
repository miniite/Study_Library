---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/file_arrival_triggers/04_Control_how_often_runs_are_trigger"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/file-arrival-triggers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Trigger jobs when new files arrive - Control how often runs are triggered

[← Add a file arrival trigger](<03_Add_a_file_arrival_trigger.md>) · [Discover and process files on arrival →](<05_Discover_and_process_files_on_arri.md>) · section 4/6 of [Trigger jobs when new files arrive](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Trigger a Lakeflow Job run when new files arrive in a Unity Catalog external location or volume, useful when data arrives on an irregular schedule.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/file-arrival-triggers](https://learn.microsoft.com/en-us/azure/databricks/jobs/file-arrival-triggers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Two advanced options on a file arrival trigger control how file arrivals translate into job runs. These options apply two common rate-control patterns, a **cooldown** and **debouncing**:

- **Minimum time between triggers in seconds**: Limits the job to at most one run per this interval (a cooldown between runs). After a run completes, files that arrive during the cooldown don't start a new run until the interval elapses. Use this option to cap how frequently runs are created so that frequent arrivals don't create back-to-back runs.
- **Wait after last change in seconds**: Waits this long after the most recent file arrives before starting a run, and each new arrival resets the timer (debouncing). Use this option when files arrive in batches and you want to process the whole batch in a single run after all the files have landed.

You can set either option on its own, or set both together. See the following examples.

### Run at most every 15 minutes

To create runs as files arrive, but no more frequently than every 15 minutes, set the following advanced option:

- **Minimum time between triggers in seconds**: `900`

After each run completes, the trigger waits 900 seconds (15 minutes) before it starts another run, even if files keep arriving. This limits run creation to at most one run per 15 minutes.

### Wait for a complete batch to arrive

When files arrive in batches and you want to process each batch in a single run, set **Wait after last change in seconds** to a value shorter than the gap between batches but longer than the gap between files within a batch. For example, if a new batch starts about every 5 minutes, set the following advanced option:

- **Wait after last change in seconds**: `60`

Each new file resets the timer, so the trigger starts a run only after 60 seconds pass with no new arrivals. This setup assumes that files within a batch arrive within 60 seconds of each other, so the timer doesn't expire in the middle of a batch, and that batches are more than 60 seconds apart, so consecutive batches don't merge into a single run.

### Cap frequency and wait for complete batches

You can combine both options when you want to cap how often runs are created and also avoid starting a run in the middle of a batch. For example:

- **Minimum time between triggers in seconds**: `900`
- **Wait after last change in seconds**: `60`

With this configuration, the trigger waits until a batch finishes landing (60 seconds with no new files) before starting a run, and it does not start more than one run per 15 minutes.
