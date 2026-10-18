---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/access_control/07_MLflow_experiment_ACLs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access control lists - MLflow experiment ACLs

[← Job ACLs](<06_Job_ACLs.md>) · [MLflow model ACLs →](<08_MLflow_model_ACLs.md>) · section 7/9 of [Access control lists](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Learn how to manage access to Azure Databricks securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/](https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

MLflow experiment ACLs are different for notebook experiments and workspace experiments. Notebook experiments cannot be managed independently of the notebook that created them, so the permissions are similar to notebook permissions.

To learn more about the two types of experiments, see [Organize training runs with MLflow experiments](<../../15_Machine_learning/experiments/_index.md>).

### ACLs for notebook experiments

Changing these permissions also modifies the permissions on the notebook that corresponds to the experiment.

| Ability | NO PERMISSIONS | CAN READ | CAN RUN | CAN EDIT | CAN MANAGE |
| --- | --- | --- | --- | --- | --- |
| View notebook |  | ✓ | ✓ | ✓ | ✓ |
| Comment on notebook |  | ✓ | ✓ | ✓ | ✓ |
| Attach/detach notebook to compute |  |  | ✓ | ✓ | ✓ |
| Run commands in the notebook |  |  | ✓ | ✓ | ✓ |
| Edit notebook |  |  |  | ✓ | ✓ |
| Modify permissions |  |  |  |  | ✓ |

### ACLs for workspace experiments

| Ability | NO PERMISSIONS | CAN READ | CAN EDIT | CAN MANAGE |
| --- | --- | --- | --- | --- |
| View experiment |  | ✓ | ✓ | ✓ |
| Log runs to the experiment |  |  | ✓ | ✓ |
| Edit the experiment |  |  | ✓ | ✓ |
| Delete the experiment |  |  |  | ✓ |
| Modify permissions |  |  |  | ✓ |
