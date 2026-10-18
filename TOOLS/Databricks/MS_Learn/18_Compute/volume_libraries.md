---
id: "TOOLS/Databricks/MS_Learn/18_Compute/volume_libraries"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/libraries/volume-libraries"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Install libraries from a volume

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/libraries/volume-libraries)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to upload libraries to volumes and install them onto clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/libraries/volume-libraries](https://learn.microsoft.com/en-us/azure/databricks/libraries/volume-libraries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article walks you through the steps required to upload libraries or requirements.txt files to volumes and install them onto clusters in Azure Databricks. You can install libraries onto all-purpose compute or job compute.

For more information about volumes, see [What are Unity Catalog volumes?](<../06_Data_guides/volumes/_index.md>). For information about working with Unity Catalog, including controlling access and creating objects, see [What is Unity Catalog?](<../27_Unity_Catalog/unity_catalog.md>).

For full library compatibility details, see [Compute-scoped libraries](<libraries/_index.md>).

## Load libraries to a volume

To load a library to a volume:

1. Click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the left sidebar.
2. In the Catalog Explorer tree, navigate to the volume.
3. Click **+Add**, then select **Upload to this volume**.
4. The **Upload files to volume** dialog appears. Drag and drop or browse to the file(s) you want to upload, and click **Upload**.

## Install libraries from a volume onto a cluster

When you install a library onto a cluster, all notebooks running on that cluster have access to the library.

To install a library from a volume onto a cluster:

1. Click ![compute icon](<../_media/compute_icon_ab0f0a_621374.png>) **Compute** in the left sidebar.
2. Click the name of the cluster in the cluster list.
3. Click the **Libraries** tab.
4. Click **Install new**. The **Install library** dialog appears.
5. For **Library Source**, select **Volumes**.
6. Upload the library or requirements.txt file, browse to the library or requirements.txt file in the Volumes browser, or enter its location in the **Volumes File Path** field, such as the following: `/Volumes/<catalog>/<schema>/<volume>/<path-to-library>/<file-name>.<ext>`.
7. Click **Install**.

## Add dependent libraries to workflow tasks from a volume

To configure a workflow task with a dependent library from a volume:

1. Select an existing task in a workflow or create a new task.
2. Next to **Dependent libraries**, click **+ Add**.
3. In the **Add dependent library** dialog, select Volumes for **Library Source**.
4. Upload the library or requirements.txt file, browse to the library or requirements.txt file in the Volumes browser, or enter its location in the **Volumes File Path** field, such as the following: `/Volumes/<catalog>/<schema>/<volume>/<path-to-library>/<file-name>.<ext>`.
5. Click **Install**.

## Install libraries from a volume to a notebook

You can install Python libraries directly to a notebook to create custom Python environments that are specific to the notebook. For example, you can use a specific version of a library in a notebook, without affecting other users on the cluster who may need a different version of the same library. For more information, see [notebook-scoped libraries](<notebooks_python_libraries/_index.md>).

When you install a library to a notebook, only the current notebook and any jobs associated with that notebook have access to that library. Other notebooks attached to the same cluster are not affected.

The following code shows how to install a Python wheel file from a volume to a notebook as a notebook-scoped library.

```python
%pip install /Volumes/<catalog>/<schema>/<volume>/<path-to-library>/mypackage-0.0.1-py3-none-any.whl
```

or

```python
%pip install /Volumes/<catalog>/<schema>/<volume>/<path-to-project>/requirements.txt
```
