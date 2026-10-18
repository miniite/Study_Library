---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration/how_to_upgrade_your_azure_data_factory_pipeli/05_Frequently_asked_questions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-upgrade-your-azure-data-factory-pipelines-to-fabric-data-factory"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade to Fabric Data Factory - Frequently asked questions

[← Known limitations](<04_Known_limitations.md>) · [Related content →](<06_Related_content.md>) · section 5/6 of [Upgrade to Fabric Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Upgrade your Azure Data Factory to Fabric at your own pace. Explore the benefits and get started with View in Fabric (Preview).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-upgrade-your-azure-data-factory-pipelines-to-fabric-data-factory](https://learn.microsoft.com/en-us/azure/data-factory/how-to-upgrade-your-azure-data-factory-pipelines-to-fabric-data-factory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### What is "View in Fabric (Preview)"?

It's the one-click entry point in Azure Data Factory that brings your factory into Fabric. If you don't have a Fabric license, it takes you to sign up for a free one. You choose a Fabric capacity, and Fabric creates a new workspace with the same name as your Azure Data Factory so you can review readiness and upgrade.

### Where does View in Fabric (Preview) put my factory?

It creates a new Fabric workspace with the same name as your Azure Data Factory, assigns it to the capacity you choose, and brings your factory into that workspace.

### Does View in Fabric (Preview) use capacity or a Fabric trial?

During View in Fabric (Preview), you choose a Fabric capacity, such as a Trial capacity. Fabric creates the new workspace on that selected capacity. Viewing the factory doesn't upgrade your pipelines or move pipeline execution and billing to Fabric; that happens only when you explicitly start the upgrade.

### Do I need a Fabric license before I start?

You need a Fabric license, but you don't have to arrange it in advance. If you don't have one, View in Fabric (Preview) takes you to sign up for a free Fabric license and accept the terms and conditions. If your tenant administrator disabled Fabric self-service sign-up, ask them to enable it or to assign you a license. You then choose a Fabric capacity, such as Trial, for the new workspace.

### Does bringing my factory into Fabric change or upgrade it directly?

No. Your factory is surfaced in Fabric so you can work with it, but nothing is copied or moved. No pipelines are upgraded until you explicitly start upgrade by selecting **Start upgrade (Preview)** from your factory in Fabric.

### Does this signal that Azure Data Factory is being deprecated?

No. Azure Data Factory is fully supported. New innovation lands in Fabric Data Factory—you don't have to move, but you'll want to. You can continue to author, manage, monitor, and run pipelines in Fabric exactly as you would in your Azure Data Factory studio using your existing permissions and workflows.

### What if only some of my pipelines are ready?

You see exactly which pipelines are ready and which ones need attention. You can upgrade the ready ones and keep the rest running in Azure Data Factory. A partial upgrade is a supported outcome, not a failure state.

### Can I upgrade without mapping connections?

Yes. Pipelines still upgrade, but activities that depend on unmapped connections are deactivated. Configure the required Fabric connections and re-enable those activities before running the pipelines.

### Where did my datasets go after the upgrade, and how do I keep definitions reusable?

Fabric doesn't use Azure Data Factory datasets. During upgrade, linked services become Fabric connections, and dataset settings are applied directly to the upgraded pipeline activities.

To keep values reusable across pipelines and environments, use Fabric connections for credentials and endpoints, and use variable libraries for values that need to change by environment, such as database names, folder paths, or table names.

### Will my triggers upgrade automatically?

Schedule triggers and Storage event triggers are upgraded automatically. However, they're disabled by design after the upgrade and must be re-enabled once you validate your upgraded pipelines. You must manually reconfigure and enable all other trigger types after validation.

### Do I still need Azure Key Vault for CI/CD?

In Fabric, you manage connections at the tenant level rather than scope them to a single factory, so you don't move connections through CI/CD pipelines the way you did in Azure Data Factory. Pre-create each connection once, then reference it with variable libraries and parameterize on deploy—you don't need Azure Key Vault to promote credentials across Dev, Test, and Prod. Tenant-level connections also support interactive user (OAuth) authentication, which was difficult to flow through ADF-style CI/CD.

### Can I validate before upgrading production workloads?

Yes. Validate in a nonproduction environment—confirming connections, triggers, and end-to-end execution—before you upgrade production pipelines.
