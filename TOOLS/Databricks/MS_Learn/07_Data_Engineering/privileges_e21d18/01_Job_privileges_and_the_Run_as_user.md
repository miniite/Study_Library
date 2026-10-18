---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/privileges_e21d18/01_Job_privileges_and_the_Run_as_user"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/privileges"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage identities, permissions, and privileges for Lakeflow Jobs - Job privileges and the Run-as user

[← overview](<_index.md>) · [Default privileges for jobs →](<02_Default_privileges_for_jobs.md>) · section 1/5 of [Manage identities, permissions, and privileges for Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Manage identities, permissions, and privileges for Lakeflow Jobs: job privileges, the Run as user, Unity Catalog access, and governance best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/privileges](https://learn.microsoft.com/en-us/azure/databricks/jobs/privileges); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Jobs are objects in Azure Databricks, and have privileges that let you access or manage those jobs. This page describes these privileges as *job privileges* (or permissions).

Jobs also run and perform tasks on behalf of a user (or principal) who has their own privileges to act upon the resources that the job references. The user the job acts as is called the **Run as** user, and those privileges are referred to on this page as *Run as privileges* (or permissions). The **Run as** user's privileges are used when the job is run.

For example, if *user A* creates a job, and sets the **Run as** user to *user B*, the job runs with user B's privileges. If *user C* runs the job, the job still runs with user B's privileges. This means that it is possible to give someone the ability to run a job to get information from datasets that they do not themselves have access to.
