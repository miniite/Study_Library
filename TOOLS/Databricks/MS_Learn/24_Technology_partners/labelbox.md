---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/labelbox"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/ml/labelbox"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Labelbox

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/ml/labelbox)

<!-- explainer:start -->
> **From Microsoft Learn** - Connect a Azure Databricks cluster to Labelbox, a training data platform for labeling images, video, audio, text, and tiled imagery to build ML datasets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/ml/labelbox](https://learn.microsoft.com/en-us/azure/databricks/partners/ml/labelbox); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Labelbox is a training data platform used to create training data from images, video, audio, text, and tiled imagery. Using Labelbox, AI teams can customize a workflow to operate, manage and improve data labeling, data cataloging, and model debugging in a single, unified platform. Labelbox is designed to help AI teams build and operate production-grade machine learning systems.

You can connect your Azure Databricks clusters that have the Machine Learning version of the Databricks Runtime to Labelbox.

Important

Labelbox is not a Partner Connect partner, so you must connect to Labelbox manually.

## Connect to Labelbox manually

The steps in this section describe how to connect Labelbox to an Azure Databricks cluster.

### Requirements

You must have an available cluster running Databricks Runtime for Machine Learning. To check this for an existing cluster, look for **ML** in the **Runtime** column when you [display the cluster](<../18_Compute/clusters_manage/_index.md>) in your workspace. If you do not have an available Databricks Runtime ML cluster, [create a cluster](<../18_Compute/configure/_index.md>) and for **Databricks Runtime Version**, choose a version from the **ML** list.

### Steps to connect

To connect to Labelbox manually, do the following:

1. Go to the [Labelbox](https://app.labelbox.com/signin) page to **Sign Up** for a new Labelbox account or to **Log In** to your existing Labelbox account.
2. [Create a Labelbox API key](https://docs.labelbox.com/reference/create-api-key) for your Labelbox account, if you do not have one. Copy the API key and save it in a secure location, as the key will eventually be hidden from view, and you will need this key later.
3. Check for a Labelbox starter notebook in your workspace:
   1. In the sidebar, click **Workspace > Shared**.
   2. If a folder named **labelbox\_demo** does not already exist, create it:
      1. Click the down arrow next to **Shared**.
      2. Click **Create > Folder**.
      3. Enter `labelbox_demo`,
      4. Click **Create Folder**.
   3. Click the **labelbox\_demo** folder. If a starter notebook named **labelbox\_databricks\_example.ipynb** does not exist in the folder, import it:
      1. Click the down arrow next to **labelbox\_demo**.
      2. Click **Import**.
      3. Click **URL**.
      4. Enter `https://github.com/Labelbox/labelspark/blob/master/notebooks/full-demo.ipynb` and click **Import**.
4. Continue to set up the ML cluster and Labelbox starter notebook.

## Set up the ML cluster and Labelbox starter notebook

1. Check that the required Labelbox libraries are installed in your ML cluster:

   1. In the sidebar, click **Compute**.
   2. Click your ML cluster. Use the **Filter** box to find it, if necessary.
   3. Click the **Libraries** tab.
   4. If the **labelbox** package is not listed, install it:
      i. Click **Install New**.
      ii. Click **PyPI**.
      iii. For **Package**, enter **labelbox**.
      iv. Click **Install**.
   5. If the **labelspark** package is not listed, install it:
      i. Click **Install New**.
      ii. Click **PyPI**.
      iii. For **Package**, enter **labelspark**.
      iv. Click **Install**.
2. Attach your ML cluster to the starter notebook:

   1. In the sidebar, click **Workspace > Shared > labelbox\_demo > labelbox\_databricks\_example.ipynb**.
   2. [Attach your ML cluster](<../20_Notebooks/notebook_compute.md#attach>) to the notebook.
3. Browse through the notebook to learn how to automate Labelbox.

## Additional resources

- [Labelbox connector notebook tutorial](https://github.com/Labelbox/labelspark/blob/master/notebooks/intro.ipynb) in GitHub for the starter notebook
- [Labelbox Docs](https://docs.labelbox.com/)
- [Labelbox customer support](https://docs.labelbox.com/docs/contacting-customer-support)
