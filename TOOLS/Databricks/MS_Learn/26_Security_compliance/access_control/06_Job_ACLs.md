---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/access_control/06_Job_ACLs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access control lists - Job ACLs

[← Feature tables ACLs](<05_Feature_tables_ACLs.md>) · [MLflow experiment ACLs →](<07_MLflow_experiment_ACLs.md>) · section 6/9 of [Access control lists](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Learn how to manage access to Azure Databricks securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/](https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Ability | NO PERMISSIONS | CAN VIEW | CAN MANAGE RUN | IS OWNER | CAN MANAGE |
| --- | --- | --- | --- | --- | --- |
| View job details and settings |  | ✓ | ✓ | ✓ | ✓ |
| View results |  | ✓ | ✓ | ✓ | ✓ |
| View Spark UI, logs of a job run |  |  | ✓ | ✓ | ✓ |
| Run now |  |  | ✓ | ✓ | ✓ |
| Run now with different parameters |  |  | ✓ | ✓ | ✓ |
| Cancel run |  |  | ✓ | ✓ | ✓ |
| Edit job settings |  |  |  | ✓ | ✓ |
| Delete job |  |  |  | ✓ | ✓ |
| Modify permissions |  |  |  | ✓ | ✓ |

Note

- The creator of a job has the IS OWNER permission by default.
- A job cannot have more than one owner.
- A group cannot be assigned the Is Owner permission as an owner.
- Jobs triggered through **Run Now** assume the permissions of the job owner and not the user who issued **Run Now**.
- Jobs access control applies to jobs displayed in the Lakeflow Jobs UI and their runs. It doesn't apply to:
  - [Notebook workflows](<../../20_Notebooks/notebook_workflows/_index.md>) that run modular or linked code. These use the permissions of the notebook itself. If the notebook comes from Git, a new copy is created and its files inherit the permissions of the user who triggered the run.
  - [Jobs submitted by API](https://docs.databricks.com/api/workspace/jobs). These use the notebook's default permissions unless you explicitly set the `access_control_list` in the API request.
