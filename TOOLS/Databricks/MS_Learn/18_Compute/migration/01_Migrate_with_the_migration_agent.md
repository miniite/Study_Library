---
id: "TOOLS/Databricks/MS_Learn/18_Compute/migration/01_Migrate_with_the_migration_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/migration"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate from classic compute to serverless compute - Migrate with the migration agent

[← overview](<_index.md>) · [Migrate to serverless manually →](<02_Migrate_to_serverless_manually.md>) · section 1/6 of [Migrate from classic compute to serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to migrate workloads from classic compute to serverless compute, including prerequisites, code changes, and a phased migration plan.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/migration](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/migration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Workspace administrators can enable it from the **Previews** page by opting into the **Compute Agent** preview. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

You can use a migration agent to migrate a single notebook or job to serverless compute. The agent reviews the workload's environment, libraries, Spark configurations, tags, and code, then proposes each change as an individual suggestion for you to accept or reject. Accepted changes are applied in place and can be rolled back.

### What the agent reviews and changes

| Area | What the agent does |
| --- | --- |
| Environment and libraries | Translates library installs into a serverless environment specification, including `%pip` installs, cluster init scripts, cluster libraries on jobs, and references to a private package index. |
| Environment variables | Translates cluster environment variables to their serverless equivalents, preserving workspace secret references and omitting platform-managed values. |
| Data and storage access | Rewrites serverless-incompatible paths, such as local disk, `dbfs:/`, and mount paths, to Unity Catalog volumes. The agent applies unambiguous rewrites automatically and asks you to choose a volume when the target is ambiguous. |
| Spark configurations | Classifies each Spark configuration, comments out configurations that are safe to drop, and flags and removes configurations that serverless does not support. Covers both cluster-attached and in-notebook configurations. |
| Workload code | Rewrites code that serverless does not support into compatible equivalents, such as RDD operations rewritten to DataFrame operations, and adjusts code for ANSI-mode SQL behavior on serverless. |
| Tags | Translates custom cluster tags, such as a cost-center tag, to their serverless equivalents. |
| Performance mode | Suggests a performance mode based on the cluster's configuration. See [Choose a performance mode](#choose-a-performance-mode). |

### Requirements

- Workspace admin access is recommended to ensure a complete migration. This is because the agent also inspects workspace-level global init scripts beyond the target workload. You might be able to migrate if you have `CAN MANAGE` permission on the workload, but without admin permissions, it can result in missing libraries, environment settings, or tags.
- Confirm you have access to the agent. Type `/compute` in Genie Code. `/compute` should appear in the autocomplete menu. If it doesn't appear, a workspace admin must enable the preview in your workspace.

  ![The Genie Code panel with /compute typed, showing the /compute command in the autocomplete menu with the description Migrate jobs to serverless compute](<../../_media/compute_agent_slash_command_199691_8e65d9.png>)

### Migrate a notebook

1. Open the notebook you want to migrate.
2. Open Genie Code and run `/compute migrate to serverless` from the `/` command palette.
3. Review the agent's findings. The agent scans the notebook's environment, libraries, and code, and proposes a change for each item that needs one, such as moving a library install into an environment specification or rewriting a code cell to run on serverless.
4. Accept or reject each proposed change.
5. Apply the changes you accepted. They are written to the notebook in place.
6. Attach the notebook to serverless and run it to confirm it behaves as you expect. See [Verifying a migrated workload](#agent-verifying).

### Migrate a job

1. Open the job you want to migrate.
2. Open Genie Code and run `/compute migrate to serverless` from the `/` command palette.
3. The agent clones your job and attempts to migrate the cloned job to serverless.
4. Review the agent's findings. For a multi-task job, the agent enumerates every task and its per-task cluster configuration, and proposes changes for each while preserving the job's schedule.
5. Accept or reject each proposed change across the migration surface: environment and libraries, Spark configurations, and any workload code that must change.
6. Apply the changes you accepted. The job's compute is switched to serverless.
7. Run the job on serverless and confirm the results. See [Verifying a migrated workload](#agent-verifying).
8. Optionally, as a final step, the agent promotes the migrated clone. It copies the clone's configuration and notebooks back onto your original job in place (keeping the same job ID, schedule, and permissions), then deletes the clone. If you skip promotion and keep both jobs, pause the schedule on whichever job you are not running, or the same trigger fires both and can duplicate writes or other side effects.

### Verify a migrated workload

The agent proposes and applies changes, but does not run your workload or verify its output. Always run a migrated workload on serverless and confirm the results before you rely on it, especially for workloads that write to production tables. If the agent proposes a change that looks wrong, reject it and send us feedback so we can improve the agent. See [Submit product feedback](https://learn.microsoft.com/en-us/azure/databricks/resources/ideas).

Tip

While you validate a migrated workload, run it in performance-optimized mode. It starts faster than standard mode, so you get quicker feedback as you confirm the results. Switch to the mode that best fits the workload before you run it in production. See [Choose a performance mode](#choose-a-performance-mode).

When the agent finds something it cannot safely migrate, it reports a blocker and stops by default. You can explicitly instruct it to proceed past some compatibility or dependency blockers, but doing so accepts the risk that those dependencies, cost attribution, or runtime behavior will not carry over, and the workload may fail on serverless.

### Roll back migration changes

The changes the agent applies are reversible.

For a notebook, open it and restore the revision from just before the migration. See [Version history in Databricks notebooks](<../../20_Notebooks/notebook_version_history.md>).

For a job, if you did not promote the migrated clone, your original job was never changed: run it as before and delete the clone. If you promoted the clone, restore from the backup the agent wrote before it made any change:

1. Open the backup folder in your workspace home: `/Workspace/Users/<your-username>/serverless-migration/backups/job-<job-id>/<timestamp>/`. The agent showed this path during the migration. If there are several timestamps, pick the one from just before the migration.
2. Open `job.yaml`, which holds your pre-migration job settings, and apply those settings back to the same job with a [`POST /api/2.2/jobs/reset`](https://docs.databricks.com/api/workspace/jobs/reset) request, which overwrites the job's settings with the ones you supply. You can also paste them into the job's JSON definition in the UI. This returns the job to classic compute.
3. Open `mapping.yaml`, which lists each backed-up file and the original path it came from. Copy each backup file back over its original path to undo the code rewrites.
4. Run the job to confirm it behaves as it did before the migration.

The migration never deletes this backup. Tasks the agent did not modify, such as git-sourced, SQL, or dbt tasks, are recorded in `job.yaml` but their files are not copied into the backup, so restore those from your source of truth if needed.

### Known limitations

- The following are reported as blockers: custom images, ML Runtime variants, Databricks Runtime versions earlier than 13, Spark configurations that can't be safely ignored on serverless, and dependencies such as eggs, JARs, and Maven libraries. A blocker means the agent stops instead of migrating that item. You can either resolve it yourself and run the migration again, or tell the agent to migrate anyway, which leaves that item unresolved and may cause the workload to fail on serverless.

- The agent reads init scripts stored in workspace files or Unity Catalog volumes. Init scripts stored in ABFSS or DBFS cannot be read and are reported as blockers.

- The agent does not inspect every classic compute attribute. Cluster log delivery and SSH keys are not modeled, and while it detects many DBFS mount dependencies from workload code, it does not enumerate or resolve every mount.
- Cache and checkpoint APIs, global temporary views, DBFS mount-management calls, and Scala or R code are hard blockers by default. You can instruct the agent to proceed, but the unresolved functionality is left unchanged and may fail on serverless.
- Jobs with more than 10 migratable tasks cannot currently be migrated.
- The agent migrates one workload at a time. There is no fleet-wide discovery, bulk migration, or admin approval workflow.
- The agent proposes changes and applies the ones you accept, but it does not execute your workload or verify output correctness. Verify a migrated workload before relying on it for production data.
- If your workload's source of truth is a Databricks Asset Bundle or a Git folder, the agent applies changes to the workspace object in place. Reconcile those changes with your bundle or repository so that a later deploy does not overwrite the migration.
