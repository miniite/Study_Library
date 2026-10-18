---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/clean_room_jar_task"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/clean-room-jar-task"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run JAR workloads in Azure Databricks clean rooms

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/clean-room-jar-task)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to run JAR workloads in Databricks clean rooms, including JAR analyses and JAR-backed user-defined functions (UDFs) that you call from clean room notebooks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/clean-room-jar-task](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/clean-room-jar-task); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to run custom JAR workloads in a clean room. With JAR support, you can bring compiled Java or Scala code into a clean room and run it over the data that collaborators share, without any collaborator gaining direct access to another collaborator's data or code.

You can use a JAR in a clean room in two ways:

- **JAR analyses**: Run a standalone JAR workload as a clean room analysis, much like a notebook. You specify a main class as the entry point, and all collaborators approve the analysis before it runs.
- **JAR user-defined functions (UDFs)**: Register a custom Java or Scala function from a JAR and call it from a clean room notebook using `CREATE TEMPORARY FUNCTION`.

The following table compares the two approaches:

| Capability | JAR analysis | JAR UDF |
| --- | --- | --- |
| What it runs | A standalone JAR workload, registered as its own analysis | A function from a JAR, called from a clean room notebook |
| Entry point | A main class that you specify | A handler method that you reference in `CREATE TEMPORARY FUNCTION` |
| Serverless environment | `4-scala-preview` | Environment version `4` |
| How it runs | Approved like a notebook, then run on its own | Runs as part of the notebook that calls it |

## Requirements

- On accounts on the Enterprise pricing tier, and on the Premium tier on Azure, JAR support is turned off by default. An account admin can turn on **Clean Room JAR Task** and **Clean Room JAR UDF** on the account console **Previews** page. See  [Manage account-level previews](<../25_Administration/manage_previews.md#account>).
- All collaborators must have the same JAR settings. If JAR support is turned on in some collaborators' accounts and turned off in others, clean room creation fails until every collaborator has the same setting.
- The JAR must be compiled with Java 17 or higher, or Scala 2.13 or higher.
- Serverless compute is required. JAR analyses run on the `4-scala-preview` serverless environment. JAR UDFs require serverless environment version `4`.

## Build and test your JAR

- For JAR analyses, see [JAR task for jobs](<../07_Data_Engineering/jar.md>).
- For JAR UDFs, see [Session-scoped Scala and Java UDFs](<../23_Developers/scala_344b6f/_index.md>).

When the JAR works as expected, upload it to a Unity Catalog volume. You can create a volume that holds only the JARs you want to share. The entire volume is shared with the clean room, so include only the files you intend to share.

## Run a JAR analysis

To run a JAR analysis in a clean room, do the following:

1. Upload your JAR to a Unity Catalog volume.
2. Add the volume to the clean room as a data asset. See [Step 3. Add data assets and notebooks to the clean room](<create_clean_room/_index.md>).
3. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
4. Click the **Clean Rooms >** button.
5. Select the clean room from the list.
6. Click **Add Analysis**.
7. On the **Add Analysis** page, select **JAR Analysis**.
8. Enter the details for the JAR analysis, including the main class to use as the entry point and the path to the JAR in the shared volume.
9. Click **Add JAR** to add the analysis to the clean room.
10. Make sure all collaborators have approved the JAR analysis.

    JAR analyses are approved the same way as clean room notebooks: every collaborator must review the analysis and add an approving review. You can also configure auto-approval rules. See  [Approve a notebook in a clean room](<clean_room_notebook/_index.md>) and [Auto-approval rules](<clean_room_notebook/_index.md>).
11. Select the JAR analysis and click **Run**.
12. Specify the parameters to pass to the main method.

    Clean Rooms automatically injects additional context parameters in `--<key> <value>` format, similar to the parameters that are passed to clean room notebooks. See [Notebook parameters](<clean_room_notebook/04_Run_a_notebook_in_a_clean_room.md#notebook-parameters>).

## Use a JAR UDF in a notebook

To use a JAR UDF in a clean room notebook, do the following:

1. Upload your JAR to a Unity Catalog volume.
2. Add the volume to the clean room as a data asset. See [Step 3. Add data assets and notebooks to the clean room](<create_clean_room/_index.md>).
3. In a clean room notebook, use `CREATE TEMPORARY FUNCTION` to register a function that is backed by the shared JAR, then call it like any other function.

   Use `LANGUAGE JAVA` for a Java JAR or `LANGUAGE SCALA` for a Scala JAR. `ENVIRONMENT_VERSION` must be `4`. In the `DEPENDENCIES` path, use the clean room catalog alias that was assigned when the clean room was created, not the original catalog name.

   The following example registers an email-normalization function from a JAR:

   ```sql
   CREATE TEMPORARY FUNCTION normalize_email(email STRING)
   RETURNS STRING
   LANGUAGE JAVA
   ENVIRONMENT (
     DEPENDENCIES = '["/Volumes/<catalog-alias>/<schema>/<volume>/<path>/<file-name>.jar"]',
     ENVIRONMENT_VERSION = 4
   )
   HANDLER "com.mycompany.utils.EmailNormalizer.normalize"
   ```

   Then call the function in a query:

   ```sql
   SELECT email_address, normalize_email(email_address) AS normalized_email
   FROM my_table
   ```
4. Add the notebook to the clean room, have collaborators approve it, and run it. See [Run notebooks in clean rooms](<clean_room_notebook/_index.md>).

## Limitations

- JAR analysis runs do not emit events in the `clean_room_events` system table. See [Clean room events system table reference](<../25_Administration/clean_rooms/_index.md>).
