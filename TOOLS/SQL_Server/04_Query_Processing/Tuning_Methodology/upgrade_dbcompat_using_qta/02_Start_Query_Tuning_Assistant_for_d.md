---
id: "TOOLS/SQL_Server/04_Query_Processing/Tuning_Methodology/upgrade_dbcompat_using_qta/02_Start_Query_Tuning_Assistant_for_d"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Tuning_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/upgrade-dbcompat-using-qta"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade databases using the Query Tuning Assistant - Start Query Tuning Assistant for database upgrades

[← The Query Tuning Assistant workflow](<01_The_Query_Tuning_Assistant_workflo.md>) · [Permissions →](<03_Permissions.md>) · section 2/4 of [Upgrade databases using the Query Tuning Assistant](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how the Query Tuning Assistant guides you through the recommended workflow to keep performance stability during upgrades to newer SQL Server versions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/upgrade-dbcompat-using-qta](https://learn.microsoft.com/en-us/sql/relational-databases/performance/upgrade-dbcompat-using-qta); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

QTA is a session-based feature that stores session state in the `msqta` schema of the user database where a session is created for the first time. Multiple tuning sessions can be created on a single database over time, but only one active session can exist for any given database.

### Create a database upgrade session

1. In SQL Server Management Studio, open the Object Explorer and connect to Database Engine.

1. For the database that is intended to upgrade the database compatibility level, right-click the database name, select **Tasks**, select **Database Upgrade**, and select **New Database Upgrade Session**.

1. In the QTA Wizard window, two steps are required to configure a session:

   1. In the **Setup** window, configure Query Store to capture the equivalent of one full business cycle of workload data to analyze and tune.

      - Enter the expected workload duration in days (minimum is 1 day). This is used to propose recommended Query Store settings to tentatively allow the entire baseline to be collected. Capturing a good baseline is important to ensure any regressed queries found after changing the database compatibility level are able to be analyzed.

      - Set the intended target database compatibility level that the user database should be at, after the QTA workflow has completed.

      Once complete, select **Next**.

      ![Screenshot of New database upgrade session setup window.](<../../../_media/qta_new_session_setup_4a4eb2.png>)

   1. In the **Settings** window, two columns show the **Current** state of Query Store in the targeted database, and the **Recommended** settings.

      - The Recommended settings are selected by default, but selecting the radio button over the Current column accepts current settings, and also allows fine-tuning the current Query Store configuration.

      - The proposed *Stale Query Threshold* setting is twice the expected workload duration value, in days. This is because Query Store needs to hold information on the baseline workload and the post-database upgrade workload.

      Once complete, select **Next**.

      ![Screenshot of New database upgrade settings window.](<../../../_media/qta_new_session_settings_8edd97.png>)

      > **Important**
      > The proposed *Max Size* is an arbitrary value that might be suited for a short timed workload. However, it might be insufficient to hold information on the baseline and post-database upgrade workloads for intensive workloads, namely when many different plans might be generated. If you anticipate this will be the case, enter a higher value that is appropriate.

1. The **Tuning** window concludes the session configuration, and instructs on next steps to open and proceed with the session. Once complete, select **Finish**.

   ![Screenshot of New database upgrade tuning window.](<../../../_media/qta_new_session_tuning_d7e7c2.png>)

### Execute the database upgrade workflow

1. For the database that is intended to upgrade the database compatibility level, right-click the database name, select **Tasks**, select **Database Upgrade**, and select **Monitor Sessions**.

1. The **session management** page lists current and past sessions for the database in scope. Select the desired session, and select **Details**.

   > **Note**
   > If the current session isn't present, select the **Refresh** button.

   The list contains the following information:

   - **Session ID**

   - **Session Name**: System-generated name comprised of the database name, date, and time of session creation.

   - **Status**: Status of the session (Active or Closed).

   - **Description**: System-generated comprised of the user-selected target database compatibility level and number of days for business cycle workload.

   - **Time Started**: Date and time of when the session was created.

   ![Screenshot of QTA Session Management page.](<../../../_media/qta_session_management_13ae0f.png>)

   > **Note**
   > **Delete Session** deletes any data stored for the selected session. However, deleting a closed session does **not** delete any previously deployed plan guides. If you delete a session that deployed plan guides, then you can't use QTA to roll back. Instead, search for plan guides using the [sys.plan_guides](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-plan-guides-transact-sql) system table, and delete manually using [sp_control_plan_guide](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-control-plan-guide-transact-sql).

1. The entry point for a new session is the **Data Collection** step.

   > **Note**
   > The **Sessions** button returns to the **session management** page, leaving the active session as-is.

   This step has three substeps:

   1. **Baseline Data Collection** requests the user to run the representative workload cycle, so that Query Store can collect a baseline. Once that workload completes, check the **Done with workload run** and select **Next**.

      > **Note**
      > The QTA window can be closed while the workload runs. Returning to the session that remains in active state at a later time resumes from the same step where it was left off.

      ![Screenshot of QTA Step 2 Substep 1.](<../../../_media/qta_step2_substep1_d72b28.png>)

   1. **Upgrade Database** prompts for permission to upgrade the database compatibility level to the desired target. To proceed to the next substep, select **Yes**.

      ![Screenshot of QTA Step 2 Substep 2 - Upgrade database compatibility level.](<../../../_media/qta_step2_substep2_prompt_d7a0b5.png>)

      The following page confirms that the database compatibility level was successfully upgraded.

      ![Screenshot of QTA Step 2 Substep 2.](<../../../_media/qta_step2_substep2_e8cfed.png>)

   1. **Observed Data Collection** requests the user to run the representative workload cycle again, so that Query Store can collect a comparative baseline that is used to search for optimization opportunities. As the workload executes, use the **Refresh** button to keep updating the list of regressed queries, if any were found. Change the **Queries to show** value to limit the number of queries displayed. The order of the list is affected by the **Metric** (Duration or CpuTime) and the **Aggregation** (Average is default). Also select how many **Queries to show**. Once that workload completes, check the **Done with workload run** and select **Next**.

      ![Screenshot of QTA Step 2 Substep 3.](<../../../_media/qta_step2_substep3_5328bd.png>)

      The list contains the following information:

      - **Query ID**

      - **Query Text**: Transact-SQL statement that can be expanded by selecting the **...** button.

      - **Runs**: Displays the number of executions of that query for the entire workload collection.

      - **Baseline Metric**: The selected metric (Duration or CpuTime) in ms for the baseline data collection before the database compatibility upgrade.

      - **Observed Metric**: The selected metric (Duration or CpuTime) in ms for the data collection after the database compatibility upgrade.

      - **% Change**: Percent change for the selected metric between the before and after database compatibility upgrade state. A negative number represents the amount of measured regression for the query.

      - **Tunable**: *True* or *False* depending on whether the query is eligible for experimentation.

1. **View Analysis** allows selection of which queries to experiment and find optimization opportunities. The **Queries to show** value becomes the scope of eligible queries to experiment on. Once the desired queries are checked, select **Next** to start experimentation.

    Queries with **Tunable** set to *False* can't be selected for experimentation.

    > **Important**
    > A prompt advises that once QTA moves to the experimentation phase, returning to the View Analysis page isn't possible. If you don't select all eligible queries before moving to the experimentation phase, you need to create a new session at a later time, and repeat the workflow. This requires reset of database compatibility level to the previous value.

    ![Screenshot of QTA Step 3.](<../../../_media/qta_step3_3738d6.png>)

1. **View Findings** allows selection of which queries to deploy the proposed optimization as a plan guide.

   The list contains the following information:

   - **Query ID**

   - **Query Text**: Transact-SQL statement that can be expanded by selecting the **...** button.

   - **Status**: Displays the current experimentation state for the query.

   - **Baseline Metric**: The selected metric (Duration or CpuTime) in ms for the query as executed in **Step 2 Substep 3**, representing the regressed query after the database compatibility upgrade.

   - **Observed Metric**: The selected metric (Duration or CpuTime) in ms for the query after experimentation, for a good enough proposed optimization.

   - **% Change**: Specifies the percent change for the selected metric between the before and after experimentation state, representing the amount of measured improvement for the query with the proposed optimization.

   - **Query Option**: Link to the proposed hint that improves query execution metric.

   - **Can Deploy**: *True* or *False* depending on whether the proposed query optimization can be deployed as a plan guide.

   ![Screenshot of QTA Step 4.](<../../../_media/qta_step4_1c8fc2.png>)

1. **Verification** shows the deployment status of previously selected queries for this session. The list in this page differs from the previous page by changing the **Can Deploy** column to **Can Rollback**. This column can be *True* or *False* depending on whether the deployed query optimization can be rolled back and its plan guide removed.

   ![Screenshot of QTA Step 5.](<../../../_media/qta_step5_87dd46.png>)

   If at a later date there's a need to roll back on a proposed optimization, then select the relevant query and select **Rollback**. That query plan guide is removed and the list updated to remove the rolled back query. Note in the picture below that query 8 was removed.

   ![Screenshot of QTA Step 5 - Rollback.](<../../../_media/qta_step5_rollback_e0ffe3.png>)

   > **Note**
   > Deleting a closed session does **not** delete any previously deployed plan guides. If you delete a session that deployed plan guides, then you can't use QTA to roll back. Instead, search for plan guides using the [sys.plan_guides](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-plan-guides-transact-sql) system table, and delete manually using [sp_control_plan_guide](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-control-plan-guide-transact-sql).
