---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/source_control/07_Troubleshooting_Git_integration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/source-control"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Source control in Azure Data Factory - Troubleshooting Git integration

[← Best practices for Git integration](<06_Best_practices_for_Git_integration.md>) · [Switch to a different Git repository →](<08_Switch_to_a_different_Git_reposito.md>) · section 7/8 of [Source control in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Learn how to configure source control in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/source-control](https://learn.microsoft.com/en-us/azure/data-factory/source-control); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Stale publish branch

Below are some examples of situations that can cause a stale publish branch:

- A user has multiple branches. In one feature branch, they deleted a linked service that isn't associated with Azure Key Vault (AKV) (non-AKV linked services are published immediately regardless of whether they're in Git) and never merged the feature branch into the collaboration branch.
- A user modified the data factory using the SDK or PowerShell
- A user moved all resources to a new branch and tried to publish for the first time. Linked services should be created manually when importing resources.
- A user uploads a non-AKV linked service or an Integration Runtime JSON manually. They reference that resource from another resource such as a dataset, linked service, or pipeline. A non-AKV linked service created through the user interface is published immediately because the credentials need to be encrypted. If you upload a dataset referencing that linked service and try to publish, the user interface allows it because it exists in the Git environment. It will be rejected at publish time since it doesn't exist in the data factory service.

If the publish branch is out of sync with the main branch and contains out-of-date resources despite a recent publish, you can use either of the below solutions:

#### Option 1: Use Overwrite live mode functionality

It publishes or overwrites the code from your collaboration branch into the live mode. It considers the code in your repository as the source of truth. 

<u>*Code flow:*</u> ***Collaboration branch -> Live mode***

![force publish code from collaboration branch](<../../_media/force_publish_changes_from_collaboration_90fe25.png>)

#### Option 2: Disconnect and reconnect Git repository

It imports the code from live mode into collaboration branch. It considers the code in live mode as source of truth. 

<u>*Code flow:*</u> ***Live mode -> Collaboration branch***  

1. Remove your current Git repository
1. Reconfigure Git with the same settings, but make sure **Import existing Data Factory resources to repository** is selected and choose **Collaboration branch (same branch)**
1. Create a pull request to merge the changes to the collaboration branch.

> **Note**
> It's only necessary to create and merge a pull request if you're working in a repository that doesn't allow direct commits.  In most organizations, submissions into the repository require review before merging so the best practice is usually to use this approach.  But in some cases no review is required, in which case it isn't necessary to create and merge a pull request, but changes can be directly committed to the collaboration branch.

Choose either method appropriately as needed. 

### All resources showing as new on publish

While publishing, all resources might show as new even if they were previously published. This can happen if the *lastCommitId* property is reset on the factory’s *repoConfiguration* property either by re-deploying a factory ARM template or updating the factory *repoConfiguration* property  through PowerShell or the REST API. Continuing to publish the resources can resolve the issue, but to prevent it from occurring again, avoid updating the factory *repoConfiguration* property.
