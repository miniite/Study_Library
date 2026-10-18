---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/scheduled"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/scheduled"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run jobs on a schedule

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/scheduled)

<!-- explainer:start -->
> **From Microsoft Learn** - Run a Lakeflow Job on a time-based schedule using the Scheduled trigger, with a simple interval or an advanced cron schedule.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/scheduled](https://learn.microsoft.com/en-us/azure/databricks/jobs/scheduled); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Configure your job with the **Scheduled** trigger to run it on a time-based schedule.

The scheduled trigger type has two options:

- Define a simple schedule to run a job periodically based on a specified time unit and interval. For example, schedule a job to run every twelve hours, starting when the job first runs.
- Define an advanced schedule that offers more control over the period, time, and time zone to run the job.

Note

You cannot specify the time for the first run for a simple schedule. The scheduler chooses a time when you configure the schedule.

## Add a job schedule

To define a schedule for the job:

1. In your Azure Databricks workspace's sidebar, click **Jobs & Pipelines**.
2. Optionally, select the **Jobs** and **Owned by me** filters.
3. Click your job's **Name** link.
4. In the **Job details** pane, click **Add trigger**.
5. In **Trigger type**, select **Scheduled**.
6. In **Schedule type**, select **Simple** or **Advanced**.
   1. **Simple**: Specify an interval and unit of time to run the job.
   2. **Advanced**: Specify the period, starting time, and time zone. Optionally select the **Show Cron Syntax** checkbox to display and edit the schedule in [Quartz Cron Syntax](http://www.quartz-scheduler.org/documentation/quartz-2.3.0/tutorials/crontrigger.html).
7. Click **Save**.

You can also schedule a notebook job directly in the [notebook UI](<../20_Notebooks/schedule_notebook_jobs.md>).

Note

- Azure Databricks enforces a minimum interval of 10 seconds between subsequent runs triggered by the schedule of a job regardless of the configuration in the cron expression.
- You can choose a time zone that observes daylight saving time or UTC. If you select a time zone that observes daylight saving time, an hourly job is skipped or might appear to be delayed by an hour or two [when daylight saving time begins or ends](https://www.quartz-scheduler.net/documentation/faq.html#daylight-saving-time-and-triggers). To run at every hour (absolute time), choose UTC.
- The job scheduler is not intended for low-latency jobs. Due to network or cloud issues, job runs might occasionally be delayed up to several minutes. In these situations, scheduled jobs run immediately upon service availability.
