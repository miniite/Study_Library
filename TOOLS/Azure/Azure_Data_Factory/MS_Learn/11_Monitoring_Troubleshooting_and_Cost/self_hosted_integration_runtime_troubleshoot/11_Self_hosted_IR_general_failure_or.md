---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/self_hosted_integration_runtime_troubleshoot/11_Self_hosted_IR_general_failure_or"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot self-hosted integration runtime - Self-hosted IR general failure or error - UserErrorJreNotFound error message when you run a copy activity to Azure

[← Self-hosted IR general failure or error - Self-hosted integration runtime nodes out of the sync issue](<10_Self_hosted_IR_general_failure_or.md>) · [Self-hosted IR setup →](<12_Self_hosted_IR_setup.md>) · section 11/18 of [Troubleshoot self-hosted integration runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/18)** - Learn how to troubleshoot self-hosted integration runtime issues in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Symptoms**  

    When you try to copy content to Microsoft Azure by using a Java-based tool or program (for example, copying ORC or Parquet format files), you receive an error message that resembles the following:
    
    > ErrorCode=UserErrorJreNotFound,'Type=Microsoft.DataTransfer.Common.Shared.HybridDeliveryException,Message=Java Runtime Environment is not found. Go to `http://go.microsoft.com/fwlink/?LinkId=808605` to download and install on your Integration Runtime (Self-hosted) node machine. Note 64-bit Integration Runtime requires 64-bit JRE and 32-bit Integration Runtime requires 32-bit JRE.,Source=Microsoft.DataTransfer.Common,''Type=System.DllNotFoundException,Message=Unable to load DLL 'jvm.dll': The specified module could not be found. (Exception from HRESULT: 0x8007007E),Source=Microsoft.DataTransfer.Richfile.HiveOrcBridge

- **Cause**  

    This issue occurs for either of the following reasons:
    
    - Java Runtime Environment (JRE) isn't installed correctly on your Integration Runtime server.
    
    - Your Integration Runtime server lacks the required dependency for JRE.
    
    By default, Integration Runtime resolves the JRE path by using registry entries. Those entries should be automatically set during JRE installation.

- **Resolution**  

    Follow the steps in this section carefully. Serious problems might occur if you modify the registry incorrectly. Before you modify it, [back up the registry for restoration](https://support.microsoft.com/topic/how-to-back-up-and-restore-the-registry-in-windows-855140ad-e318-2a13-2829-d428a2ab0692) in case problems occur. 
    
    To fix this issue, follow these steps to verify the status of the JRE installation:
    
    1. Make sure that Integration Runtime (Diahost.exe) and JRE are installed on the same platform. Check the following conditions:
        - 64-bit JRE for 64-bit ADF Integration Runtime should be installed in the folder: `C:\Program Files\Java\`
        
            > **Note**
            > The folder is not `C:\Program Files (x86)\Java\`
        
        - Java Runtime (JRE) is version 11 or greater, from a JRE provider such as [Microsoft OpenJDK 11](https://aka.ms/download-jdk/microsoft-jdk-11.0.19-windows-x64.msi) or [Eclipse Temurin 11](https://adoptium.net/temurin/releases/?version=11). Ensure that the JAVA_HOME system environment variable is set to the JDK folder (not just the JRE folder) you may also need to add the bin folder to your system's PATH environment variable.
    
    2. Check the registry for the appropriate settings. To do this, follow these steps:
    
        1. In the **Run** menu, type **Regedit**, and then press Enter.
        
        1. In the navigation pane, locate the following subkey:
        
             `HKEY_LOCAL_MACHINE\SOFTWARE\JavaSoft\Java Runtime Environment`. 
    
            In the **Details** pane, there should be a Current Version entry that shows the JRE version (for example, 1.8).
        
            ![Screenshot showing the Java Runtime Environment.](<../../_media/java_runtime_environment_image_38f853.png>)
    
        1. In the navigation pane, locate a subkey that is an exact match for the version (for example 1.8) under the JRE folder. In the details pane, there should be a **JavaHome** entry. The value of this entry is the JRE installation path.
        
            ![Screenshot showing a JavaHome entry.](<../../_media/java_home_entry_image_d8f7f5.png>)
    
    3. Locate the bin\server folder in the following path: 
    
        `C:\Program Files\Java\jre1.8.0_74`
        
        ![Screenshot showing the JRE folder.](<../../_media/folder_of_jre_fbc16b.png>)
    
    1. Check whether this folder contains a jvm.dll file. If it does not, check for the file in the `bin\client` folder.
    
        ![Screenshot showing a jvm.dll file location.](<../../_media/file_location_image_5b5ab5.png>)
    
    > **Note**
    > - If any of these configurations are not as described in these steps, use the [JRE windows installer](https://java.com/en/download/manual.jsp) to fix the problems.
    > - If all the configurations in these steps are correct as described, there may be a VC++ runtime library missing in the system. You can fix this problem by installing the VC++ 2010 Redistributable Package.
