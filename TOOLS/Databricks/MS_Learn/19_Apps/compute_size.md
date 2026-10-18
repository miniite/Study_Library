---
id: "TOOLS/Databricks/MS_Learn/19_Apps/compute_size"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/compute-size"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure compute resources for a Databricks app

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/compute-size)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure instance size for your Databricks app to control CPU, memory, and cost for different workload requirements.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/compute-size](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/compute-size); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each Databricks app runs on compute resources that determine its processing power and memory. Choose an instance size when you create or edit an app to match your workload requirements.

To run an app across multiple instances for higher availability and concurrency, see [Horizontal scaling for Databricks apps](<horizontal_scaling.md>).

## Available instance sizes

The following instance sizes are available for Databricks apps:

| Size | CPU | Memory | Cost per hour | When to use |
| --- | --- | --- | --- | --- |
| `Medium` | Up to 2 vCPUs | 6 GB | 0.5 DBU | Standard apps with moderate resource needs, such as dashboards, simple data visualizations, and forms. Most apps work well with this size. |
| `Large` | Up to 4 vCPUs | 12 GB | 1 DBU | Apps that process large datasets in memory, handle high concurrency, or perform more intensive computations. |
| `XLarge` | Up to 12 vCPUs | 48 GB | 3 DBU | Memory-intensive or highly concurrent apps that exceed the `Large` size's capacity. |

If you don't specify an instance size, Azure Databricks assigns the `Medium` size by default.

## Configure instance size

Configure the instance size when you create or edit an app.

### Create app

To set the instance size when you create a new app:

1. In your Databricks workspace, click the ![App icon.](<../_media/appicon_0c97af_b070cd.svg>) app switcher and select **Databricks Apps**.
2. Click **+ Create app**.
3. In the **Configure** step, select an **Instance size** from the drop-down menu.
4. Complete the remaining configuration steps and click **Create app**.

### Edit app

To change the instance size for an existing app:

1. In your Databricks workspace, click the ![App icon.](<../_media/appicon_0c97af_b070cd.svg>) app switcher and select **Databricks Apps**.
2. Click the app name.
3. Click the **Settings** tab.
4. Under **Compute**, select a different **Instance size** from the drop-down menu.
5. Click **Save**.

After you change the instance size, the app continues to run on the previous instance size until the update to the new instance size finishes. After the update finishes, the app switches over to the new size.

## Best practices for instance sizing

When you choose an instance size for your app, consider the following best practices:

- Most apps work well with the default `Medium` size. Only choose `Large` or `XLarge` if you encounter performance issues or know your app has high resource requirements.
- Test your app with the selected instance size in a development or staging workspace before you deploy it to production.
- Consider cost implications. The `Large` and `XLarge` instance sizes cost more per hour.
