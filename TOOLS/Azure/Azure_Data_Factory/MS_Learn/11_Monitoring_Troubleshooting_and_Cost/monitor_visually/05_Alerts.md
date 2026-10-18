---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/monitor_visually/05_Alerts"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/monitor-visually"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Visually monitor Azure Data Factory - Alerts

[← Monitor consumption](<04_Monitor_consumption.md>) · [overview ↑](<_index.md>) · section 5/5 of [Visually monitor Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to visually monitor Azure data factories
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/monitor-visually](https://learn.microsoft.com/en-us/azure/data-factory/monitor-visually); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can raise alerts on supported metrics in Data Factory. Select **Monitor** > **Alerts & metrics** on the Data Factory monitoring page to get started.

![Screenshot of the Data factory Monitor page.](<../../_media/start_page_58b919.png>)

For a seven-minute introduction and demonstration of this feature, watch the following video:

> [!VIDEO https://learn.microsoft.com/shows/azure-friday/Monitor-your-Azure-Data-Factory-pipelines-proactively-with-alerts/player]

### Create alerts

1.  Select **New alert rule** to create a new alert.

    ![Screenshot of New Alert Rule button.](<../../_media/new_alerts_9a7933.png>)

1.  Specify the rule name and select the alert severity.

    ![Screenshot of boxes for rule name and severity.](<../../_media/name_and_severity_3e1c4d.png>)

1.  Select the alert criteria.

    ![Screenshot of box for target criteria.](<../../_media/add_criteria_1_7c1740.png>)

    ![Screenshot that shows where you select one metric to set up the alert condition.](<../../_media/add_criteria_2_ec171b.png>)

    ![Screenshot of list of criteria.](<../../_media/add_criteria_3_9539d7.png>)

    You can create alerts on various metrics, including those for ADF entity count/size, activity/pipeline/trigger runs, Integration Runtime (IR) CPU utilization/memory/node count/queue, as well as for SSIS package executions and SSIS IR start/stop operations.

1.  Configure the alert logic. You can create an alert for the selected metric for all pipelines and corresponding activities. You can also select a particular activity type, activity name, pipeline name, or failure type.

    ![Screenshot of options for configuring alert logic.](<../../_media/alert_logic_9bb572.png>)

1.  Configure email, SMS, push, and voice notifications for the alert. Create an action group, or choose an existing one, for the alert notifications.

    ![Screenshot of options for configuring notifications.](<../../_media/configure_notification_1_cd631e.png>)

    ![Screenshot of options for adding a notification.](<../../_media/configure_notification_2_ac22e2.png>)

1.  Create the alert rule.

    ![Screenshot of options for creating an alert rule.](<../../_media/create_alert_rule_b5a30a.png>)

## Related content

To learn about monitoring and managing pipelines, see the [Monitor and manage pipelines programmatically](<../monitor_programmatically.md>) article.
