---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/git/02_Sparse_checkout_for_large_reposito"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/git"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Git with Lakeflow Jobs - Sparse checkout for large repositories

[← Git repository source vs. Git folders + Configure a Git provider for a job](<01_Git_repository_source_vs_Git_folde.md>) · [overview ↑](<_index.md>) · section 2/2 of [Use Git with Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Configure Git-backed Lakeflow Jobs tasks: check out source from a remote repository, use sparse checkout for large repos, and optimize checkout caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/git](https://learn.microsoft.com/en-us/azure/databricks/jobs/git); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For large repositories, you can use sparse checkout to import only specific directories rather than the full repository. Sparse checkout reduces checkout time and resource usage per job run.

However, improper configuration can cause cache fragmentation, which degrades execution times across your entire workspace. This section describes trade-offs and issues that might arise when using sparse checkout.

### How Azure Databricks caches repository checkouts

Azure Databricks caches each Git checkout based on four values:

- Workspace
- Repository URL
- Exact commit hash
- Fingerprint of the sparse checkout pattern (the exact set of folder paths)

Any job run that matches all four criteria reuses a cache entry, which remains valid for up to one week. For example, if you have 3 different jobs, and they all have the same criteria, they use the same cache to the repository until there is a new commit (or after 1 week).

Every unique sparse checkout pattern creates a separate fingerprint, and therefore a separate cache entry. If 20 users each add a custom folder to their pattern, the system creates 20 distinct cache keys and imports the shared folder tree 20 times, multiplying load on your workspace. Creating a single sparse checkout pattern that includes all 20 of their folders (for example, is a parent folder), allows a single cache to work more often and have better performance in your jobs. The trade off is a larger number of files in your checkout.

### Decide whether to use sparse checkout

Only enable sparse checkout if your use case meets both of the following criteria:

- **Size**: Your repository is large (for example, it exceeds 2,500 files).
- **Stable targeting**: The target branch is updated infrequently (for example, about one commit per hour or less). Avoid branches that change rapidly due to automated CI/CD workflows.

If you use sparse checkout, your organization should also adopt one or both of the following pattern strategies:

- **Standardization**: Use three or fewer shared checkout patterns across the organization to maximize cache hits.
- **Micro-targeting**: Structure patterns so that each targets a small number of files. For best performance, target fewer than 200 files.

These can help minimize your import rate.

### Calculate your import rate

Before enabling sparse checkout, estimate your projected **Files Per Hour** import rate. Limits apply at the workspace level across all jobs and users.

**Files Per Hour = Job Runs Per Hour × Cache Miss Rate × Files Imported Per Miss**

| Factor | What drives it |
| --- | --- |
| Job Runs Per Hour | Trigger frequency across all users |
| Cache Miss Rate | Commit frequency on the target branch and number of unique sparse patterns |
| Files Imported Per Miss | Total repository size or sparse checkout subset size |

**Example**: 180 runs/hour × 10% miss rate × 6,000 files/miss = 108,000 files/hour

Compare your result against these thresholds:

| Files imported per hour | Expected workspace impact |
| --- | --- |
| Below 150,000 | Normal operation |
| 150,000 – 300,000 | Degraded performance. Some jobs may experience delays or failures. |
| Above 300,000 | Jobs do not complete reliably. |

### Best practices

#### Standardize patterns

- **Do**: Publish three or fewer approved sparse patterns per repository. Shared patterns consolidate load and maximize cache hits.
- **Don't**: Allow custom per-team patterns. Even one extra folder creates a new cache entry and triggers a full re-import.

#### Manage commit churn

- **Do**: Point jobs at a stable release branch. Batch merges into scheduled release windows so multiple runs share the same cached commit.
- **Don't**: Use sparse checkouts with frequently updated branches like `master` or `main`. Because the cache is based on the exact commit hash, every new commit invalidates the cache and causes a full re-import for each job run.

#### Manage load

- **Do**: Remove large binaries, generated artifacts, and data files from source control to reduce the repository size unconditionally.
- **Don't**: Leave redundant jobs running at high frequency. Lower trigger frequency for jobs that don't require continuous execution, stagger schedules, or consolidate jobs that share the same checkout.

### Manage commit churn with a release branch

When jobs target a fast-moving branch like `master` or `main`, the commit hash changes frequently, causing cache misses on nearly every run. Using a dedicated release branch that updates on a fixed schedule improves cache hit rates.

By pointing all jobs to an hourly release branch, all runs within that hour resolve to the same commit hash and share the same cache entry.

To configure a release branch:

1. Create a long-lived branch (for example, `release-candidate`) in your Git repository.
2. Automate updating this branch to match `master` on a fixed schedule, such as the top of every hour.
3. Configure your Git-backed jobs to use `release-candidate` as their target Git reference.

Review these trade-offs before implementing:

| Consideration | Description |
| --- | --- |
| Commit lag | Jobs run against code up to one hour behind `master`. Acceptable for most batch workloads, but may not suit jobs requiring the latest commit. |
| Failure window | If the release cut job fails, the branch is not updated for that hour and jobs continue running against the previous commit. Databricks recommends alerting on the cut job. |

#### Example: automate with GitHub Actions

The following GitHub Actions workflow automates an hourly release branch cut.

**Step 1**: Commit a `.github/workflows/cut-release-branch.yml` file to your repository:

```yaml
name: Cut Hourly Release Candidate

on:
  schedule:
    - cron: '0 * * * *'
  workflow_dispatch:

jobs:
  update-branch:
    runs-on: ubuntu-latest
    permissions:
      contents: write

    steps:
      - name: Checkout main branch
        uses: actions/checkout@v4
        with:
          ref: main
          fetch-depth: 0

      - name: Update release-candidate branch
        run: |
          git push origin HEAD:release-candidate --force
```

**Step 2**: Manually trigger the GitHub Action to verify that the `release-candidate` branch is created.

**Step 3**: Update your existing jobs to use `release-candidate` as the target Git reference.

### Enable sparse checkout using the Jobs API

To enable sparse checkout, include a `sparse_checkout` block inside `git_source` when creating or updating a job:

```json
{
  "git_source": {
    "git_url": "https://github.com/example/my-repo",
    "git_provider": "gitHub",
    "git_branch": "release-candidate",
    "sparse_checkout": {
      "patterns": ["src/models", "src/utils"]
    }
  }
}
```

Each string in `patterns` is a directory path relative to the repository root. All files within each specified directory are included in the checkout.
