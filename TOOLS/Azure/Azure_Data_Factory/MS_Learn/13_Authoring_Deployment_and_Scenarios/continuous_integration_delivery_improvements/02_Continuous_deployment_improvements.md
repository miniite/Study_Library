---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/continuous_integration_delivery_improvements/02_Continuous_deployment_improvements"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery-improvements"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automated publishing for continuous integration and delivery (CI/CD) - Continuous deployment improvements

[← Overview](<01_Overview.md>) · [Package overview →](<03_Package_overview.md>) · section 2/4 of [Automated publishing for continuous integration and delivery (CI/CD)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to publish for continuous integration and delivery automatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery-improvements](https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery-improvements); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The automated publish feature takes the **Validate all** and **Export ARM template** features from the Data Factory user experience and makes the logic consumable via a publicly available npm package [@microsoft/azure-data-factory-utilities](https://www.npmjs.com/package/@microsoft/azure-data-factory-utilities). For this reason, you can programmatically trigger these actions instead of having to go to the Data Factory UI and select a button manually. This capability gives your CI/CD pipelines a truer continuous integration experience.

> **Note**
> Be sure to use Node.js version 20.x and its compatible version to avoid errors that can occur due to package incompatibility with older versions.

### Current CI/CD flow

1. Each user makes changes in their private branches.
1. Push to main isn't allowed. Users must create a pull request to make changes.
1. Users must load the Data Factory UI and select **Publish** to deploy changes to Data Factory and generate the ARM templates in the publish branch.
1. The DevOps Release pipeline is configured to create a new release and deploy the ARM template each time a new change is pushed to the publish branch.

![Diagram that shows the current CI/CD flow.](<../../_media/current_ci_cd_flow_c0f9a5.png>)

### Manual step

In the current CI/CD flow, the user experience is the intermediary to create the ARM template. As a result, a user must go to the Data Factory UI and manually select **Publish** to start the ARM template generation and drop it in the publish branch.

### The new CI/CD flow

1. Each user makes changes in their private branches.
1. Push to main isn't allowed. Users must create a pull request to make changes.
1. The Azure DevOps pipeline build is triggered every time a new commit is made to main. It validates the resources and generates an ARM template as an artifact if validation succeeds.
1. The DevOps Release pipeline is configured to create a new release and deploy the ARM template each time a new build is available.

![Diagram that shows the new CI/CD flow.](<../../_media/new_ci_cd_flow_c5ad1d.png>)

### What changed?

- You now have a build process that uses a DevOps build pipeline.
- The build pipeline uses the ADFUtilities (`@microsoft/azure-data-factory-utilities`) npm package, which validates all the resources and generates the ARM templates. These templates can be single and linked.
- The build pipeline validates Data Factory resources and generates the ARM template instead of the Data Factory UI (**Publish** button).
- The DevOps release definition now consumes this new build pipeline instead of the Git artifact.

> **Note**
> You can continue to use the existing mechanism, which is the `adf_publish` branch, or you can use the new flow. Both are supported.
