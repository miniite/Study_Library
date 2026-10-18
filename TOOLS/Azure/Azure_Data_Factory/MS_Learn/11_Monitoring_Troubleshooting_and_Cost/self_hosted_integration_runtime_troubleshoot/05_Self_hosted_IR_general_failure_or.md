---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/self_hosted_integration_runtime_troubleshoot/05_Self_hosted_IR_general_failure_or"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot self-hosted integration runtime - Self-hosted IR general failure or error - Self-hosted IR could not load file or assembly

[← Self-hosted IR general failure or error - Self-hosted IR high availability (HA) SSL certificate issue](<04_Self_hosted_IR_general_failure_or.md>) · [Self-hosted IR general failure or error - Self-hosted integration runtime Authentication Key is missing →](<06_Self_hosted_IR_general_failure_or.md>) · section 5/18 of [Troubleshoot self-hosted integration runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/18)** - Learn how to troubleshoot self-hosted integration runtime issues in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Symptoms**  

    You get the following error message:
    
    "Could not load file or assembly 'XXXXXXXXXXXXXXXX, Version=4.0.2.0, Culture=neutral, PublicKeyToken=XXXXXXXXX' or one of its dependencies. The system cannot find the file specified. Activity ID: 92693b45-b4bf-4fc8-89da-2d3dc56f27c3"
     
    Here is a more specific error message: 
    
    "Could not load file or assembly 'System.ValueTuple, Version=4.0.2.0, Culture=neutral, PublicKeyToken=XXXXXXXXX' or one of its dependencies. The system cannot find the file specified. Activity ID: 92693b45-b4bf-4fc8-89da-2d3dc56f27c3"

- **Cause**  

    In Process Monitor, you can view the following result:
    
    ![Screenshot of the Paths list in Process Monitor.](<../../_media/process_monitor_06a3ad.png>)

    > **Tip**
    > In Process Monitor, you can set filters as shown in following screenshot.
    >
    > The preceding error message says that the DLL System.ValueTuple is not located in the related *Global Assembly Cache (GAC)* folder, in the *C:\Program Files\Microsoft Integration Runtime\4.0\Gateway* folder, or in the *C:\Program Files\Microsoft Integration Runtime\4.0\Shared* folder.
    >
    > Basically, the process loads the DLL first from the *GAC* folder, then from the *Shared* folder, and finally from the *Gateway* folder. Therefore, you can load the DLL from any path that's helpful.
    
    
    
    ![Screenshot of the &quot;Process Monitor Filter&quot; page, listing the filters for the DLL.](<../../_media/set_filters_a38fc7.png>)
    
- **Resolution**  

    You'll find the *System.ValueTuple.dll* file in the *C:\Program Files\Microsoft Integration Runtime\4.0\Gateway\DataScan* folder. To resolve the issue, copy the *System.ValueTuple.dll* file to the *C:\Program Files\Microsoft Integration Runtime\4.0\Gateway* folder.

    You can use the same method to resolve other missing file or assembly issues.

- **More information about this issue**  

    The reason why you see the *System.ValueTuple.dll* under *%windir%\Microsoft.NET\assembly* and *%windir%\assembly* is that this is a .NET behavior. 
    
    In the following error, you can clearly see that the *System.ValueTuple* assembly is missing. This issue arises when the application tries to check the *System.ValueTuple.dll* assembly.
     
    > "\<LogProperties>\<ErrorInfo>[{"Code":0,"Message":"The type initializer for 'Npgsql.PoolManager' threw an exception.","EventType":0,"Category":5,"Data":{},"MsgId":null,"ExceptionType":"System.TypeInitializationException","Source":"Npgsql","StackTrace":"","InnerEventInfos":[{"Code":0,"Message":"Could not load file or assembly 'System.ValueTuple, Version=4.0.2.0, Culture=neutral, PublicKeyToken=XXXXXXXXX' or one of its dependencies. The system cannot find the file specified.","EventType":0,"Category":5,"Data":{},"MsgId":null,"ExceptionType":"System.IO.FileNotFoundException","Source":"Npgsql","StackTrace":"","InnerEventInfos":[]}]}]\</ErrorInfo>\</LogProperties>"
     
    For more information about GAC, see [Global Assembly Cache](https://learn.microsoft.com/en-us/dotnet/framework/app-domains/gac).
