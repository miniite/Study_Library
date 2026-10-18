---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/source_control/05_Version_control"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/source-control"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Source control in Azure Data Factory - Version control

[← Author with GitHub integration](<04_Author_with_GitHub_integration.md>) · [Best practices for Git integration →](<06_Best_practices_for_Git_integration.md>) · section 5/8 of [Source control in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to configure source control in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/source-control](https://learn.microsoft.com/en-us/azure/data-factory/source-control); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Version control systems (also known as _source control_) let developers collaborate on code and track changes that are made to the code base. Source control is an essential tool for multi-developer projects.

### Creating feature branches

Each Azure Repos Git repository that's associated with a data factory has a collaboration branch. (`main` is the default collaboration branch). Users can also create feature branches by selecting **+ New Branch** in the branch dropdown. 

![Screenshot of creating a new branch.](<../../_media/new_branch_974f24.png>)

Once the new branch pane appears, enter the name of your feature branch and select a branch to base the work off of.

![Screenshot showing how to create a branch based on the private branch.](<../../_media/create_branch_from_private_branch_051735.png>)

When you're ready to merge the changes from your feature branch to your collaboration branch, select on the branch dropdown and select **Create pull request**. This action takes you to Azure Repos Git where you can raise pull requests, do code reviews, and merge changes to your collaboration branch. (`main` is the default). You're only allowed to publish to the Data Factory service from your collaboration branch. 

![Create a new pull request](<../../_media/create_pull_request_14c7de.png>)

### Configure publishing settings

By default, data factory generates the Resource Manager templates of the published factory and saves them into a branch called `adf_publish`. To configure a custom publish branch, add a `publish_config.json` file to the root folder in the collaboration branch. When publishing, ADF reads this file, looks for the field `publishBranch`, and saves all Resource Manager templates to the specified location. If the branch doesn't exist, data factory automatically creates it. An example of what this file looks like is below:

```json
{
    "publishBranch": "factory/adf_publish"
}
```

Azure Data Factory can only have one publish branch at a time. When you specify a new publish branch, Data Factory doesn't delete the previous publish branch. If you want to remove the previous publish branch, delete it manually.

> **Note**
> Data Factory only reads the `publish_config.json` file when it loads the factory. If you already have the factory loaded in the portal, refresh the browser to make your changes take effect.

### Publish code changes

After you have merged changes to the collaboration branch (`main` is the default), select **Publish** to manually publish your code changes in the main branch to the Data Factory service.

![Publish changes to the Data Factory service](<../../_media/publish_changes_0dd9c3.png>)

A side pane will open where you confirm that the publish branch and pending changes are correct. Once you verify your changes, select **OK** to confirm the publish.

![Confirm the correct publish branch](<../../_media/configure_publish_branch_64c95b.png>)

> **Important**
> The main branch isn't representative of what's deployed in the Data Factory service. The main branch *must* be published manually to the Data Factory service.
