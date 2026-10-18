---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_real_time_events_processing/05_Run_in_your_local_environment"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-real-time-events-processing"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Process real-time events by using Azure Functions - Run in your local environment

[← Create Azure resources](<04_Create_Azure_resources.md>) · [Review the code (optional) →](<06_Review_the_code_optional.md>) · section 5/6 of [Quickstart: Process real-time events by using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a real-time event processing project to a Flex Consumption plan on Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-real-time-events-processing](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-real-time-events-processing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In a separate terminal window, start the Azurite storage emulator:

    ```console
    azurite
    ```

    The local Functions host process uses the Azurite emulator for the internal storage connection (`AzureWebJobsStorage`) required by the runtime.  
2. To start the function app, run these commands in a terminal or command prompt to navigate to the `src` project folder and start the function app:

    ```console
    cd src
    func start
    ```

2. To start the function app, run this command in a terminal or command prompt:

    ```console
    func start
    ```

2. To build and start the function app, run these commands in a terminal or command prompt:

    ```console
    mvn clean package
    mvn azure-functions:run
    ```

2. To install dependencies and start the function app, run these commands in a terminal or command prompt:
 
    ```console
    npm install
    npm start  
    ```

2. To install dependencies and start the function app, run these commands in a terminal or command prompt:
 
    ```console
    cd src
    npm install
    npm start  
    ```

2. To start the function app, run this command in a terminal or command prompt:

    ```console
    func start
    ```

3. If prompted, allow Core Tools (func.exe) to be called through the firewall.

4. When the Functions host starts in your local project folder, it writes information about your functions to the terminal output. 

    This sample includes a Timer trigger function that automatically generates news articles every 10 seconds and sends them to Event Hubs. The Event Hubs trigger function then processes these events and performs sentiment analysis and engagement tracking.

    You see output similar to this example:

    <pre>
    [2026-03-02T22:37:30.151Z] Executing 'Functions.EventHubsTrigger'
    [2026-03-02T22:37:30.159Z] Trigger Details: PartitionId: 24, OffsetString: 0, EnqueueTimeUtc: 2026-03-02T22:37:29.1790000+00:00, SequenceNumber: 0, Count: 1, Offset: 0, PartionId: 24
    [2026-03-02T22:37:30.169Z] ⭐ High-engagement article NEWS-20260302-0580CB82 (Views: 6123, Sentiment: 0.57) featured!
    [2026-03-02T22:37:30.174Z] 🔥 Viral article: NEWS-20260302-0580CB82 - 6,123 views
    [2026-03-02T22:37:30.181Z] 🌟 Featured article: NEWS-20260302-0580CB82
    [2026-03-02T22:37:30.185Z] ✅ Successfully processed article NEWS-20260302-0580CB82 - 'Technology Breakthrough in Renewable Energy Technology' by Sarah Johnson
    [2026-03-02T22:37:30.191Z] 📰 Processed 1 news articles, 0 failed in batch of 1
    [2026-03-02T22:37:30.196Z] 📊 NEWS BATCH SUMMARY: 1 articles | Total Views: 6,123 | Avg Views: 6,123 | Avg Sentiment: 0.57 | Status: [Featured: 1]
    [2026-03-02T22:37:30.200Z] 📂 Top Categories: [Health: 1] | Top Sources: [Innovation Weekly: 1]
    [2026-03-02T22:37:30.204Z] 🔥 Viral articles in batch: 1
    [2026-03-02T22:37:30.207Z] Executed 'Functions.EventHubsTrigger' (Succeeded, Duration=55ms)
    </pre>

5. When you're done, press Ctrl+C in the terminal window to stop the `func.exe` host process.
6. Close the window in which Azurite is running.
7. Run `deactivate` to shut down the virtual environment.
