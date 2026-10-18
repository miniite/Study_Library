---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_scheduled_tasks/04_Run_in_your_local_environment"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-scheduled-tasks"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Run scheduled tasks using Azure Functions - Run in your local environment

[← Create and activate a virtual environment](<03_Create_and_activate_a_virtual_envi.md>) · [Review the code (optional) →](<05_Review_the_code_optional.md>) · section 4/6 of [Quickstart: Run scheduled tasks using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a scheduled task project to a Flex Consumption plan on Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-scheduled-tasks](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-scheduled-tasks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In a separate terminal window, start the Azurite storage emulator:

    ```console
    azurite
    ```

    The local Functions host process uses the Azurite emulator for the internal storage connection (`AzureWebJobsStorage`) required by the runtime.  
2. Run this command from your app folder in a terminal or command prompt:

    ```console
    func start
    ``` 
2. Run this command from your app folder in a terminal or command prompt:
 
    ```console
    mvn clean package
    mvn azure-functions:run
    ```
2. Run this command from your app folder in a terminal or command prompt:

    ```console
    npm install
    func start  
    ```
2. Run this command from your app folder in a terminal or command prompt:
 
    ```console
    npm install
    npm start  
    ```

3. When the Functions host starts in your local project folder, it writes information about your Timer triggered function to the terminal output. You should see your Timer triggered function execute based on the schedule defined in your code.

    The default schedule is `*/30 * * * * *`, which runs every 30 seconds.

4. When you're done, press Ctrl+C in the terminal window to stop the `func.exe` host process. 
5. Run `deactivate` to shut down the virtual environment.
