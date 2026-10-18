---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_f37fab/08_Modify_resources_defined_in_YAML_o"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Bundle configuration in Python - Modify resources defined in YAML or Python

[← Access bundle variables](<07_Access_bundle_variables.md>) · [overview ↑](<_index.md>) · section 8/8 of [Bundle configuration in Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn how to work with Python support for Declarative Automation Bundles
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To modify resources, you can reference mutator functions in `databricks.yml`, similar to functions loading resources. This feature can be used independently of loading resources defined in Python and mutates resources defined in both YAML and Python.

First, create `mutators.py` in the bundle root with the following contents:

```python
from dataclasses import replace

from databricks.bundles.core import Bundle, job_mutator
from databricks.bundles.jobs import Job, JobEmailNotifications

@job_mutator
def add_email_notifications(bundle: Bundle, job: Job) -> Job:
    if job.email_notifications:
        return job

    email_notifications = JobEmailNotifications.from_dict(
        {
            "on_failure": ["${workspace.current_user.userName}"],
        }
    )

    return replace(job, email_notifications=email_notifications)
```

Now use the following configuration to execute the `add_email_notifications` function during bundle deployment. This updates every job defined in the bundle with email notifications if they are absent. Mutator functions have to be specified in `databricks.yml`, and are executed in the specified order. Job mutators are executed for every job defined in a bundle and can either return an updated copy or unmodified input. Mutators can also be used for other fields, such as configuring default job clusters or SQL warehouses.

```yaml
python:
  mutators:
    - 'mutators:add_email_notifications'
```

If functions throw an exception during the mutator execution, the bundle deployment is aborted.

Tip

To configure presets for targets (for example, to unpause schedules for the `prod` target), use deployment modes and presets. See [Custom presets](<../deployment_modes.md#presets>).

## Additional resources

- [Bundle configuration examples](<../examples_aa3d9c/_index.md>)
- [Add tasks to jobs in Declarative Automation Bundles](<../job_task_types.md>)
- [Override with target settings](<../overrides/_index.md>)
- [`bundle` command group](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands)
