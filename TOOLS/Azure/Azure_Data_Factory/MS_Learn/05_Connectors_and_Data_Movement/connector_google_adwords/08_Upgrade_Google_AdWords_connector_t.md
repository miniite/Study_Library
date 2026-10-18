---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_google_adwords/08_Upgrade_Google_AdWords_connector_t"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-google-adwords"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Google Ads using Azure Data Factory or Synapse Analytics - Upgrade Google AdWords connector to Google Ads connector

[← Differences between Google Ads using the recommended and the legacy driver version](<07_Differences_between_Google_Ads_usi.md>) · [overview ↑](<_index.md>) · section 8/8 of [Copy data from Google Ads using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn how to copy data from Google Ads to supported sink data stores using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-google-adwords](https://learn.microsoft.com/en-us/azure/data-factory/connector-google-adwords); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Upgrade your Google AdWords linked service to the latest Google Ads linked service following the steps below:

1. Select **Recommended** as driver version to create a new Google Ads linked service and configure it by referring to [Linked service properties](<03_Linked_service_properties.md#linked-service-properties>). 
1. Update your pipelines that refer to the legacy Google AdWords linked service. Considering that the Google Ads linked service only supports using query to copy data, so:
    1. If your pipeline is directly retrieving data from the report of Google AdWords, find the corresponding resource name of Google Ads in the table below and use this [tool](https://developers.google.com/google-ads/api/fields/v15/overview_query_builder) to build the query.
        
        | Google AdWords report| Google Ads resource |
        |---------| --------|
        | ACCOUNT_PERFORMANCE_REPORT | customer |  
        | AD_PERFORMANCE_REPORT | ad_group_ad |  
        | ADGROUP_PERFORMANCE_REPORT | ad_group |  
        | AGE_RANGE_PERFORMANCE_REPORT | age_range_view | 
        | AUDIENCE_PERFORMANCE_REPORT | campaign_audience_view,ad_group_audience_view | 
        | AUTOMATIC_PLACEMENTS_PERFORMANCE_REPORT | group_placement_view |  
        | BID_GOAL_PERFORMANCE_REPORT | bidding_strategy | 
        | BUDGET_PERFORMANCE_REPORT | campaign_budget |  
        | CALL_METRICS_CALL_DETAILS_REPORT | call_view | 
        | CAMPAIGN_AD_SCHEDULE_TARGET_REPORT | ad_schedule_view |  
        | CAMPAIGN_CRITERIA_REPORT | campaign_criterion | 
        | CAMPAIGN_PERFORMANCE_REPORT | campaign | 
        | CAMPAIGN_SHARED_SET_REPORT | campaign_shared_set |  
        | CAMPAIGN_LOCATION_TARGET_REPORT | location_view | 
        | Select_PERFORMANCE_REPORT | select_view | 
        | DISPLAY_KEYWORD_PERFORMANCE_REPORT | display_keyword_view | 
        | DISPLAY_TOPICS_PERFORMANCE_REPORT | topic_view |  
        | GENDER_PERFORMANCE_REPORT | gender_view |  
        | GEO_PERFORMANCE_REPORT | geographic_view,user_location_view |  
        | KEYWORDLESS_QUERY_REPORT | dynamic_search_ads_search_term_view | 
        | KEYWORDS_PERFORMANCE_REPORT | keyword_view |  
        | LABEL_REPORT | label |  
        | LANDING_PAGE_REPORT | landing_page_view,expanded_landing_page_view | 
        | PAID_ORGANIC_QUERY_REPORT | paid_organic_search_term_view |  
        | PARENTAL_STATUS_PERFORMANCE_REPORT | parental_status_view |  
        | PLACEHOLDER_FEED_ITEM_REPORT | feed_item,feed_item_target |  
        | PLACEHOLDER_REPORT | feed_placeholder_view | 
        | PLACEMENT_PERFORMANCE_REPORT | managed_placement_view | 
        | PRODUCT_PARTITION_REPORT | product_group_view | 
        | SEARCH_QUERY_PERFORMANCE_REPORT | search_term_view |  
        | SHARED_SET_CRITERIA_REPORT | shared_criterion |  
        | SHARED_SET_REPORT | shared_set |  
        | SHOPPING_PERFORMANCE_REPORT | shopping_performance_view | 
        | TOP_CONTENT_PERFORMANCE_REPORT | No longer available in the Google Ads API. | 
        | URL_PERFORMANCE_REPORT | detail_placement_view |  
        | USER_AD_DISTANCE_REPORT | distance_view |  
        | VIDEO_PERFORMANCE_REPORT | video | 

1. Be aware that there are certain limitations with this upgrade: 
    1. Not all report types from AWQL are supported in GAQL. 
    1. Not all AWQL queries are cleanly translated to GAQL queries.

## Related content

For a list of data stores supported as sources and sinks by the copy activity, see [supported data stores](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).
