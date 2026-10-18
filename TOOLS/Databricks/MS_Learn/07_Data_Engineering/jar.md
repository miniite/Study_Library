---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/jar"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/jar"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# JAR task for jobs

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/jar)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure a JAR task in a Lakeflow Job to deploy Scala or Java code compiled into a JAR.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/jar](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/jar); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the JAR task to deploy Scala or Java code compiled into a JAR (Java ARchive). Before you create a JAR task, see [Create a Databricks compatible JAR](<jar_create/_index.md>) for build requirements and limitations.

## Requirements

- Choose a compute configuration that supports your workload.
- Upload your JAR file to a location or Maven repository compatible with your compute. See [JAR library support](<../18_Compute/libraries/_index.md>).
- **For standard access mode:** An admin must add Maven coordinates and JAR paths to an [allowlist](<../18_Compute/allowlist.md>). See [standard access limitations](<../18_Compute/standard_limitations/_index.md>).

## Configure a JAR task

Add a `JAR` task from the **Tasks** tab in the Jobs UI by doing the following:

1. Click ![Plus icon.](<../_media/plusicon_83f045_936c65.svg>) **Add task**.
2. Enter a name into the **Task name** field.
3. In the **Type** drop-down menu, select `JAR`.
4. Specify the **Main class**.

   - This is the full name of the class containing the main method to be executed. This class must be included in a JAR configured as a **Dependent library**.
5. Click **Compute** to select or configure compute. Choose a classic or serverless compute.
6. Configure your environment and add dependencies:

   - For classic compute, click ![Plus icon.](<../_media/plusicon_83f045_936c65.svg>) **Add** under **Dependent libraries**. The **Add dependent library** dialog appears.

     - You can select an existing JAR file or upload a new JAR file.
     - Not all locations support JAR files.
     - Not all compute configurations support JAR files in all supported locations.
     - Each **Library Source** has a different flow for selecting or uploading a JAR file. See [Install libraries](<../18_Compute/libraries/_index.md>).
   - For serverless compute, choose an environment then click ![Pencil icon.](<../_media/pencilicon_117838_43d742.svg>) edit to configure it.

     - You must select **4** or higher for the **Environment version**.
     - Add your JAR file.
     - Add any other dependencies that you have. Don't include Spark dependencies, because these are already provided in the environment by Databricks Connect. For more information on dependencies in JARs, see [Create an Azure Databricks compatible JAR](<jar_create/_index.md>).
7. (Optional) Configure **Parameters** as a list of strings passed as arguments to the main class. See [Configure task parameters](<task_parameters.md>).
8. (Optional) To configure retries, run-duration or streaming-backlog thresholds, or notifications, see  [Advanced task settings](<configure_task/_index.md>).
9. Click **Save task**.

To edit, clone, disable, or delete this task, see [Configure and edit tasks in Lakeflow Jobs](<configure_task/_index.md>).

## Additional resources

- [JAR task](<../23_Developers/job_task_types.md#jar>): Define a JAR task as code with Declarative Automation Bundles.
- [Create an Azure Databricks compatible JAR](<jar_create/_index.md>): Create a Azure Databricks compatible JAR.
- [Install libraries](<../18_Compute/libraries/_index.md>): Manage dependent libraries.
