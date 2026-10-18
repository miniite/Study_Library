---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/privileges_e21d18/04_Best_practices_for_jobs_governance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/privileges"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage identities, permissions, and privileges for Lakeflow Jobs - Best practices for jobs governance

[← How jobs interact with Unity Catalog permissions](<03_How_jobs_interact_with_Unity_Catal.md>) · [Control access to a job →](<05_Control_access_to_a_job.md>) · section 4/5 of [Manage identities, permissions, and privileges for Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Manage identities, permissions, and privileges for Lakeflow Jobs: job privileges, the Run as user, Unity Catalog access, and governance best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/privileges](https://learn.microsoft.com/en-us/azure/databricks/jobs/privileges); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends the following for all production jobs:

- **Run production jobs using a service principal**

  Jobs **Run as** the job creator by default. If the **Run as** user leaves your organization, the job might fail.

  If you assign the **Run as** user to a service principal, job runs use the permissions of the service principal, and do not change when users leave or have changed privileges.

  By default, workspace admins can manage job permissions and reassign ownership if necessary.

  Using service principals for production jobs also allows you to restrict write permissions on production data. If you run jobs using a user's permissions, that user needs the same permissions to edit the production data required by the job.
- **Always use Unity Catalog-compatible compute configurations**

  Unity Catalog data governance requires that you use a supported compute configuration.

  Serverless compute for jobs and SQL warehouses always use Unity Catalog.

  For jobs with classic compute, Databricks recommends standard access mode for supported workloads. Use dedicated access mode when required.

  Lakeflow pipelines configured with Unity Catalog have some limitations. See [Limitations](<../unity_catalog/_index.md>).
- **Restrict job privileges on production jobs**

  Job privileges control who can view, run, or manage jobs.

  - Users that view the job configuration or monitor runs need the **Can View** permission.
  - Users that trigger, stop, or restart job runs need the **Can Manage Run** permission.
  - Only grant **Can Manage** or **Is Owner** privileges to users trusted to modify production code.
