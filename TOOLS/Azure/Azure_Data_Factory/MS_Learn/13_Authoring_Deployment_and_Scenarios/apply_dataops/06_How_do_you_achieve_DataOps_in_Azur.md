---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/apply_dataops/06_How_do_you_achieve_DataOps_in_Azur"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Applying DataOps to Azure Data Factory - How do you achieve DataOps in Azure Data Factory? - Continuous integration and continuous delivery (CI/CD)

[← How do you achieve DataOps in Azure Data Factory? - Setting up GitHub and Azure DevOps integration](<05_How_do_you_achieve_DataOps_in_Azur.md>) · [How do you achieve DataOps in Azure Data Factory? - Selective deployment →](<07_How_do_you_achieve_DataOps_in_Azur.md>) · section 6/11 of [Applying DataOps to Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/11)** - Learn how to apply DataOps to Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops](https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

CI/CD is a paradigm of code development where changes are inspected and tested as they move through various stages - development, test, staging, etc. After being reviewed and tested through each stage they are finally published to live code bases in a production environment.

Continuous integration (CI) is the practice of automatically testing and validating every time a developer makes a change to your codebase. Continuous delivery (CD) means that after Continuous Integration tests succeed, the changes are brought to the next stage continuously.

As discussed briefly previously, “code” in Azure Data Factory takes the form of [Azure Resource Manager template](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/overview) JSON. Hence, the changes going through the continuous integration and delivery (CI/CD) process comprise additions, deletions, and edits to JSON blobs.

#### Pipeline runs in Azure Data Factory

Before talking about CI/CD in Azure Data Factory, we first need to talk about how the service runs a pipeline. Before data factory runs a pipeline, it does following things:

- Pulls the latest published definition of the pipeline, and its associated assets, such as dataset(s), linked service(s), etc.
- Compiles it down to actions; if data factory executed it recently, it retrieves the actions from cached compilations.
- Runs the pipeline.

Running the pipeline entails the following steps:

- The service takes the point in time snapshot of the pipeline definition.
- Throughout the pipeline duration, the definitions don't change.
- Even if your pipelines run for a long time, they are unaffected by subsequent changes made after they were started.  If you publish changes to the linked service, pipelines, etc., during the run, these do not affect in-progress runs.
- When you publish changes, subsequent runs started after publication use the updated definitions.

#### Publishing in Azure Data Factory

Regardless of whether you're deploying pipelines with [Azure Release Pipeline](<../continuous_integration_delivery_automate_azur/_index.md>) to automate publishing, or with [manual deployment](<../continuous_integration_delivery_manual_promot.md>) of Resource Manager templates, in the backend, publishing is a series of create/update operations on [datasets](https://learn.microsoft.com/en-us/rest/api/datafactory/datasets/create-or-update?tabs=HTTP), [linked services](https://learn.microsoft.com/en-us/rest/api/datafactory/linked-services/create-or-update?tabs=HTTP), [pipelines](https://learn.microsoft.com/en-us/rest/api/datafactory/pipelines/create-or-update?tabs=HTTP), and [triggers](https://learn.microsoft.com/en-us/rest/api/datafactory/triggers/create-or-update?tabs=HTTP), for each of the artifacts. The effect is the same as making the underlying Rest API calls directly.

A few things come from the actions here:

- All of these API calls are [synchronous](https://www.techtarget.com/whatis/definition/synchronous-asynchronous-API#:~:text=With%20synchronous%20communications%2C%20the%20parties,not%20respond%20for%20some%20time.), meaning that the call only returns when the publishing succeeds/fails. There won't be a state of partial deployment for the artifact.
- API calls are to a large extent sequential. We try to parallelize the calls, while maintaining the referential dependencies of the artifacts. The order of deployments is linked service -> dataset/integration runtime -> pipeline -> trigger. This order ensures that dependent artifacts can properly reference its dependencies. For example, pipelines depend on datasets and so data factory deploys them after datasets.
- Deployment of linked services, datasets, etc. are independent from the pipelines. There are situations where data factory updates linked services before a pipeline updates. We'll talk about this situation in the section [When to Stop a Trigger](#when-to-stop-a-trigger).
- Deployment won't delete artifacts from the factories. You need to explicitly call delete APIs for each artifact type ([pipeline](https://learn.microsoft.com/en-us/rest/api/datafactory/pipelines/delete?tabs=HTTP), [dataset](https://learn.microsoft.com/en-us/rest/api/datafactory/datasets/delete?tabs=HTTP), [linked service](https://learn.microsoft.com/en-us/rest/api/datafactory/linked-services/delete?tabs=HTTP), etc.) to clean up a factory. Refer to the sample post deployment script from Azure Data Factory for example.
- Even if you haven’t touched a pipeline, dataset, or linked service, it still invokes a quick update API call to the factory.

##### Publishing triggers

- Triggers have states: **started** or **stopped**.
- You can't make changes to a trigger in **started** mode. You need to stop a trigger before publishing any changes.
- You can invoke the [Create or Update Trigger API](https://learn.microsoft.com/en-us/rest/api/datafactory/triggers/create-or-update?tabs=HTTP) on a trigger in **started** mode.
  - If the payload changes, the API fails.
  - If the payload remains unchanged, the API succeeds.
- This behavior has profound impact on when to stop a trigger.

#### When to stop a trigger

When it comes to deployment into a production data factory, with live triggers kicking off pipeline runs all the time, the question becomes “Should we stop them?”.

The short answer is that only in the following few scenarios should you consider stopping the trigger:

- You need to stop the trigger if you're updating the trigger definitions, including fields such as end date, frequency, and pipeline association.
- It's recommended to stop the trigger if you're updating the datasets or linked services referenced in a live pipeline. For example, if you're rotating the credentials for SQL Server.
- You may choose to stop the trigger if the associated pipeline is throwing errors and failing and burdening your servers.

Here are the few points to consider regarding stopping triggers:

- As explained in section [Pipeline Runs in Azure Data Factory](#pipeline-runs-in-azure-data-factory), when a trigger kicks off a pipeline run, it takes a snapshot of the pipeline, dataset, integration runtime, and linked service definitions. If the pipeline runs before the changes populate into the backend, the trigger starts a run with the old version. In most cases, this should be fine.
- As explained in section [Publishing Triggers](#publishing-triggers). When a trigger is in **started** state, it can't be updated. Therefore, if you need to change details about the trigger definition, stop the trigger before publishing the changes.
- As explained in section [Publishing in Azure Data Factory](#publishing-in-azure-data-factory), modifications to the datasets or linked services publish before pipeline changes. To ensure the pipeline runs use the correct credentials and communicate with the right servers, we recommend that you stop the associated trigger too.

#### Preparing "code" changes

We recommend that you follow these best practices for pull requests. 

- Each developer should work on their own individual branches, and at the end of day, create pull requests to the main branch of the repository. See tutorials on pull requests in [GitHub](https://docs.github.com/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) and [DevOps](https://learn.microsoft.com/en-us/azure/devops/repos/git/pull-requests).
- When gate keepers approve the pull requests and merge the changes into the main branch, the CI/CD process can start. There are two suggested methods to promote changes throughout environments: [automated](#automated-deployment-of-changes) and [manual](#manual-deployment-of-changes).
- Once you're ready to kick off CI/CD pipelines, you can do so generally using [Azure Pipeline Release](<../continuous_integration_delivery_improvements/_index.md>) or make deployments of specific individual pipelines using this [open source utility from Azure Player](https://github.com/Azure-Player/azure.datafactory.tools).

#### Automated deployment of changes

To help with automated deployments, we recommend using the Azure Data Factory utilities npm package. Using the npm package helps validate all the resources in a pipeline and generate the ARM templates for the user.

To get started with the [Azure Data Factory utilities npm package](https://www.npmjs.com/package/@microsoft/azure-data-factory-utilities), refer to [Automated publishing for continuous integration and delivery](<../continuous_integration_delivery_improvements/03_Package_overview.md#package-overview>).

#### Manual deployment of changes

After you've merged your branch back to the main collaboration branch in your Git repository, you can manually publish your changes to the live Azure Data Factory service. The service provides UI control over publishing from non-development factories with the **Disable publish (from ADF Studio)** option.

![Screenshot showing the Git repository edit page and the Disable publish (from ADF Studio) button.](<../../_media/disable_publish_option_eac563.png>)
