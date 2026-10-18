---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_web_table/06_Get_index_of_a_table_in_an_HTML_pa"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-web-table"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Web table by using Azure Data Factory or Synapse Analytics - Get index of a table in an HTML page

[← Copy activity properties](<05_Copy_activity_properties.md>) · [overview ↑](<_index.md>) · section 6/6 of [Copy data from Web table by using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn about Web Table Connector that lets you copy data from a web table to data stores supported as sinks by Azure Data Factory and Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-web-table](https://learn.microsoft.com/en-us/azure/data-factory/connector-web-table); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To get the index of a table which you need to configure in [dataset properties](#dataset-properties), you can use e.g. Excel 2016 as the tool as follows:

1. Launch **Excel 2016** and switch to the **Data** tab.
2. Select **New Query** on the toolbar, point to **From Other Sources** and select **From Web**.

    ![Power Query menu](<../../_media/PowerQuery_Menu_297a42.png>)
3. In the **From Web** dialog box, enter **URL** that you would use in linked service JSON (for example: https://en.wikipedia.org/wiki/) along with path you would specify for the dataset (for example: AFI%27s_100_Years...100_Movies), and select **OK**.

    ![From Web dialog](<../../_media/FromWeb_DialogBox_e87fc7.png>)

    URL used in this example: https://en.wikipedia.org/wiki/AFI%27s_100_Years...100_Movies
4. If you see **Access Web content** dialog box, select the right **URL**, **authentication**, and select **Connect**.

   ![Access Web content dialog box](<../../_media/AccessWebContentDialog_787614.png>)
5. Select a **table** item in the tree view to see content from the table and then select **Edit** button at the bottom.  

   ![Navigator dialog](<../../_media/Navigator_DialogBox_b02217.png>)
6. In the **Query Editor** window, select **Advanced Editor** button on the toolbar.

    ![Advanced Editor button](<../../_media/QueryEditor_AdvancedEditorButton_623dc8.png>)
7. In the Advanced Editor dialog box, the number next to "Source" is the index.

    ![Advanced Editor - Index](<../../_media/AdvancedEditor_Index_fdde48.png>)

If you're using Excel 2013, use [Connect to a web page](https://support.office.com/article/Connect-to-a-web-page-Power-Query-b2725d67-c9e8-43e6-a590-c0a175bd64d8) article for details. The steps are similar if you're using [Microsoft Power BI for Desktop](https://powerbi.microsoft.com/desktop/).

## Lookup activity properties

To learn details about the properties, check [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).

## Related content

For a list of data stores supported as sources and sinks by the copy activity, see [supported data stores](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).
