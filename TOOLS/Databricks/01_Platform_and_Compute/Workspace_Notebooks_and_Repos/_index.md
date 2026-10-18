---
id: "TOOLS/Databricks/01_Platform_and_Compute/Workspace_Notebooks_and_Repos"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Workspace, Notebooks and Git Folders

**L4 Advanced** · [↑ Databricks Platform, Workspace and Compute](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** The workspace is where Databricks users build — notebooks for interactive code, Repos/Git folders for version control, widgets and `dbutils` for parameters and utilities — and production code belongs in Git, not in personal notebook folders.

### 1. The big picture
Notebooks are the main authoring surface: cells in Python, SQL, Scala or R, run on an attached cluster, with rich output and collaboration. They are great for exploration, but production needs version control, review, testing and repeatable deployment. Git folders (Repos) connect the workspace to GitHub, Azure DevOps, GitLab or Bitbucket so notebooks and plain files follow normal software practice.

### 2. Core concepts and vocabulary
- **Notebook** — ordered cells with a default language; magics (`%sql`, `%python`, `%md`, `%sh`, `%run`) switch behaviour.
- **Workspace folders** — Shared, Users/<you>, and Git folders.
- **Git folder (Repo)** — a clone of a remote repository in the workspace; supports branch, commit, pull, push.
- **Widgets** — notebook parameters (`dbutils.widgets.text/dropdown`).
- **`dbutils`** — utilities for fs, secrets, widgets, notebook workflows.
- **`%run`** — include another notebook inline (shared state).
- **`dbutils.notebook.run`** — run another notebook as a separate job-like call with parameters.
- **Secrets scope** — protected key/value store accessed via `dbutils.secrets.get`.
- **Notebook versioning** — built-in revision history; weaker than Git.
- **Files in repos / modules** — `.py` files imported as ordinary modules.
- **Databricks Asset Bundles** — YAML-defined deployment of jobs, notebooks and pipelines from Git.

### 3. How it works, step by step
1. Create a notebook and attach it to a cluster or serverless compute.
2. Write cells; each runs on the driver (Spark commands distribute to workers); outputs persist with the notebook.
3. Parameterise with widgets so the same notebook runs in dev/prod or from a job.
4. Put code in a Git folder: clone the remote, create a feature branch, edit, commit and push from the UI or CLI.
5. Open a pull request in the Git provider; CI runs tests; merge to main.
6. Jobs reference the notebook or file **in the Git repo/branch** (or deploy via bundles), so what runs is what was reviewed.
7. Share reusable logic as Python modules in the repo rather than copy-pasted notebooks.

### 4. Worked example
```python
# widgets for parameters
dbutils.widgets.text("run_date", "2026-10-17")
run_date = dbutils.widgets.get("run_date")

api_key = dbutils.secrets.get("prod-scope", "api-key")     # never hard-code

from etl.transforms import clean_orders                    # module in the repo
df = clean_orders(spark.table("main.bronze.orders").where(f"order_date='{run_date}'"))
df.write.mode("overwrite").option("replaceWhere", f"order_date='{run_date}'") \
  .saveAsTable("main.silver.orders")

# chaining notebooks
result = dbutils.notebook.run("./validate", 600, {"run_date": run_date})
dbutils.notebook.exit("OK")
```
Reading it: the notebook is parameterised, secrets come from a scope (the value is redacted in output), core logic is imported from a tested module, and the write is idempotent for the day. A job passes `run_date` as a parameter.

### 5. Under the hood
Notebook source is stored in the control plane; Git folders keep a working copy in workspace storage and sync with the remote via the provider's API using a personal access token or linked credentials. Notebooks can be exported as `.py`/`.sql` source files with cell markers (`# COMMAND ----------`), which makes diffs readable. `%run` executes in the same session (shared variables), while `dbutils.notebook.run` starts an ephemeral run with its own context and returns a string. Output (results, plots) is saved with the notebook unless cleared, so avoid committing sensitive output.

### 6. Performance and design implications
- Keep notebooks thin: orchestration in notebooks, logic in modules that can be unit-tested.
- Avoid `collect()` and huge `display()` calls on the driver.
- One notebook per job task; avoid very long monolith notebooks.
- Clear outputs before commit; never print secrets.
- Use bundles/CI for deployment; promote by branch, not by copying notebooks.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `%sql`, `%python`, `%sh`, `%md`, `%run` | language and include magics | mixed notebooks |
| `dbutils.widgets.*` | parameters | jobs, reusable notebooks |
| `dbutils.secrets.get` | read secrets | credentials |
| `dbutils.notebook.run/exit` | orchestrate notebooks | simple workflows |
| Git folders (commit/pull/push) | version control | all production code |
| Databricks Asset Bundles | deploy from Git | CI/CD |
| Repo `.py` modules + `sys.path` | reusable code | testing, reuse |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Notebooks — exploration, reporting, quick pipelines | Complex logic needing unit tests (use modules) |
| `%run` — shared helper definitions | You need isolation or parameters returning values (use `notebook.run`) |
| Git folders + bundles — team production | One-off personal analysis |

### 9. Common mistakes
- Running production from `Users/<name>` notebooks → no review or reproducibility → run from Git.
- Hard-coded secrets or tokens → leaks → secret scopes.
- Committing notebooks with sensitive outputs → exposure → clear outputs.
- Copy-pasting notebooks across projects → drift → shared modules.
- Editing on main directly → no review → branch and PR.

### 10. 🎯 Interview kit
**30-second answer:** Notebooks are the interactive surface with multi-language cells and widgets; Git folders connect the workspace to a remote repo so production jobs run reviewed code. Use secrets for credentials, modules for reusable logic, and bundles/CI to deploy.

**Structure a longer answer:** clarify (explore vs production) → workspace layout → Git workflow → parameterisation and secrets → CI/CD.

**Likely follow-ups:**
- *`%run` vs `notebook.run`?* → shared context vs separate run.
- *How do you test notebook code?* → move logic to modules, run tests in CI.
- *How are secrets protected?* → scopes, redaction, ACLs.

**Signals interviewers look for:** software-engineering discipline around notebooks.

### 11. Check yourself
- [ ] Parameterise a notebook and call it from a job.
- [ ] Describe a branch → PR → deploy workflow.
- [ ] Explain `%run` vs `dbutils.notebook.run`.
- [ ] Show how to use a secret without exposing it.
<!-- explainer:end -->

## References

- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › Versioning with Git
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › Option 2: DBC files
- *Databricks Lakehouse Platform Cookbook* — Alan L. Dennis — CHAPTER 6Extracting from Source and Loading to Bronze(#contents.xhtml_ch06a) (cont.)
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › Creating Git Folders
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › Committing and Pushing Changes
- *Databricks Lakehouse Platform Cookbook* — Alan L. Dennis — CHAPTER 15Tips, Tricks, Troubleshooting, and Best Practices › CHAPTER 15Tips, Tricks, Troubleshooting, and Best Practices(#contents.xhtmlch15a)
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › Pulling changes
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › Magic Commands
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › FS magic command
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Getting Started with Databricks › Managing Git Branches

