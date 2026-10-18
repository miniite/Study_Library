---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_rest/09_Pagination_support"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-rest"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data from and to a REST endpoint by using Azure Data Factory - Pagination support

[← Sample data flow script](<08_Sample_data_flow_script.md>) · [Export JSON response as-is →](<10_Export_JSON_response_as_is.md>) · section 9/10 of [Copy and transform data from and to a REST endpoint by using Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/10)** - Learn how to use Copy Activity to copy data and use Data Flow to transform data from a cloud or on-premises REST source to supported sink data stores, or from supported source data store to a REST sink in Azure Data Factory or Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-rest](https://learn.microsoft.com/en-us/azure/data-factory/connector-rest); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you copy data from REST APIs, the REST API normally limits the response payload size of a single request to a reasonable number. To return a large amount of data, it splits the result into multiple pages and requires callers to send consecutive requests to get the next page of results. Usually, the request for one page is dynamic and composed from the information returned in the response for the previous page.

This generic REST connector supports the following pagination patterns: 

* Next request’s absolute or relative URL = property value in current response body
* Next request’s absolute or relative URL = header value in current response headers
* Next request’s query parameter = property value in current response body
* Next request’s query parameter = header value in current response headers
* Next request’s header = property value in current response body
* Next request’s header = header value in current response headers

**Pagination rules** are defined as a dictionary in the dataset, which contains one or more case-sensitive key-value pairs. The configuration is used to generate the request starting from the second page. The connector stops iterating when it gets HTTP status code 204 (No Content), or any of the JSONPath expressions in `paginationRules` returns null.

**Supported keys** in pagination rules:

| Key | Description |
|:--- |:--- |
| AbsoluteUrl | Indicates the URL to issue the next request. It can be **either absolute URL or relative URL**. |
| QueryParameters.*request_query_parameter* OR QueryParameters['request_query_parameter'] | "request_query_parameter" is user-defined, which references one query parameter name in the next HTTP request URL. |
| Headers.*request_header* OR Headers['request_header'] | "request_header" is user-defined, which references one header name in the next HTTP request. |
| EndCondition:*end_condition* | "end_condition" is user-defined, which indicates the condition that will end the pagination loop in the next HTTP request. |
| MaxRequestNumber | Indicates the maximum pagination request number. Leave it as empty means no limit. |
| SupportRFC5988 | By default, this is set to true if no pagination rule is defined. You can disable this rule by setting `supportRFC5988` to false or remove this property from script. |

**Supported values** in pagination rules:

| Value | Description |
|:--- |:--- |
| Headers.*response_header* OR Headers['response_header'] | "response_header" is user-defined, which references one header name in the current HTTP response, the value of which will be used to issue next request. |
| A JSONPath expression starting with "$" (representing the root of the response body) | The response body should contain only one JSON object and the array of object as the response body isn't supported. The JSONPath expression should return a single primitive value, which will be used to issue next request. |

>**Note**
> The pagination rules in mapping data flows are different from the rules in copy activity in the following aspects:
>1. Range isn't supported in mapping data flows.
>2. `['']` isn't supported in mapping data flows. Instead, use `{}` to escape special character. For example, `body.{@odata.nextLink}`, whose JSON node `@odata.nextLink` contains special character `.` .
>3. The end condition is supported in mapping data flows, but the condition syntax is different from it in copy activity. `body` is used to indicate the response body instead of `$`. `header` is used to indicate the response header instead of `headers`. Here are two examples showing this difference:  
>    - Example 1:  
>      Copy activity: **"EndCondition:$.data": "Empty"**  
>      Mapping data flows: **"EndCondition:body.data": "Empty"**  
>    - Example 2:  
>      Copy activity: **"EndCondition:headers.complete": "Exist"**  
>      Mapping data flows: **"EndCondition:header.complete": "Exist"**  

### Pagination rules examples

This section provides a list of examples for pagination rules settings.

#### Example 1: Variables in QueryParameters

This example provides the configuration steps to send multiple requests whose variables are in QueryParameters.

**Multiple requests:**
```
baseUrl/api/now/table/incident?sysparm_limit=1000&sysparm_offset=0,
baseUrl/api/now/table/incident?sysparm_limit=1000&sysparm_offset=1000,
...... 
baseUrl/api/now/table/incident?sysparm_limit=1000&sysparm_offset=10000
```

*Step 1*: Input `sysparm_offset={offset}` either in **Base URL** or **Relative URL** as shown in the following screenshots:
        
![Screenshot showing one configuration to send multiple requests whose variables are in Query Parameters.](<../../_media/pagination_rule_example_1_rest_linked_se_3d538c.png>)  
    
or

![Screenshot showing another configuration to send multiple requests whose variables are in Query Parameters.](<../../_media/pagination_rule_example_1_rest_linked_se_570b29.png>) 
        
*Step 2*: Set **Pagination rules** as either option 1 or option 2:
            
- Option1: **"QueryParameters.{offset}" : "RANGE:0:10000:1000"**
            
- Option2: **"AbsoluteUrl.{offset}" : "RANGE:0:10000:1000"**

#### Example 2: Variables in AbsoluteUrl

This example provides the configuration steps to send multiple requests whose variables are in AbsoluteUrl.

**Multiple requests:**
```
BaseUrl/api/now/table/t1
BaseUrl/api/now/table/t2
...... 
BaseUrl/api/now/table/t100
```

*Step 1*: Input `{id}` either in **Base URL** in the linked service configuration page or **Relative URL** in the dataset connection pane.
    
![Screenshot showing one configuration to send multiple requests whose variables are in Absolute Url.](<../../_media/pagination_rule_example_2_rest_linked_se_209a8f.png>) 

or

![Screenshot showing another configuration to send multiple requests whose variables are in Absolute Url.](<../../_media/pagination_rule_example_2_rest_linked_se_2e01aa.png>) 

*Step 2*: Set **Pagination rules** as **"AbsoluteUrl.{id}" :"RANGE:1:100:1"**.

#### Example 3: Variables in Headers

This example provides the configuration steps to send multiple requests whose variables are in Headers.

**Multiple requests:**

```
RequestUrl: https://example/table
Request 1: Header(id->0)
Request 2: Header(id->10)
......
Request 100: Header(id->100)
```

*Step 1*: Input `{id}` in **Additional headers**.

*Step 2*: Set **Pagination rules** as **"Headers.{id}" : "RANGE:0:100:10"**.

![Screenshot showing the pagination rule to send multiple requests whose variables are in Headers.](<../../_media/pagination_rule_example_3_3ed8a3.png>) 

#### Example 4: Variables are in AbsoluteUrl/QueryParameters/Headers, the end variable isn't predefined and the end condition is based on the response

This example provides configuration steps to send multiple requests whose variables are in AbsoluteUrl/QueryParameters/Headers but the end variable isn't defined. For different responses, different end condition rule settings are shown in Example 4.1-4.6.

**Multiple requests:**

```
Request 1: baseUrl/api/now/table/incident?sysparm_limit=1000&sysparm_offset=0, 
Request 2: baseUrl/api/now/table/incident?sysparm_limit=1000&sysparm_offset=1000,
Request 3: baseUrl/api/now/table/incident?sysparm_limit=1000&sysparm_offset=2000,
...... 
```

Two responses are encountered in this example:<br />

Response 1:

```json
{
    Data: [
        {key1: val1, key2: val2
        },
        {key1: val3, key2: val4
        }
    ]
}
```

Response 2:

```json
{
    Data: [
        {key1: val5, key2: val6
        },
        {key1: val7, key2: val8
        }
    ]
}
```
    
*Step 1*: Set the range of **Pagination rules** as [Example 1](#example-1-variables-in-queryparameters) and leave the end of range empty as **"AbsoluteUrl.{offset}": "RANGE:0::1000"**.

*Step 2*: Set different end condition rules according to different last responses. See below examples:

- **Example 4.1: The pagination ends when the value of the specific node in response is empty** 

    The REST API returns the last response in the following structure:
        
    ```json
    {
        Data: []
    }
    ```
    Set the end condition rule as **"EndCondition:$.data": "Empty"** to end the pagination when the value of the specific node in response is empty.

    ![Screenshot showing the End Condition setting for Example 4.1.](<../../_media/pagination_rule_example_4_1_abedae.png>) 

- **Example 4.2: The pagination ends when the value of the specific node in response doesn't exist** 

    The REST API returns the last response in the following structure:

    ```json
    {}
    ```
    Set the end condition rule as **"EndCondition:$.data": "NonExist"** to end the pagination when the value of the specific node in response doesn't exist.
        
    ![Screenshot showing the End Condition setting for Example 4.2.](<../../_media/pagination_rule_example_4_2_0695b9.png>) 

- **Example 4.3: The pagination ends when the value of the specific node in response exists**
    
    The REST API returns the last response in the following structure:

    ```json
    {
        Data: [
            {key1: val991, key2: val992
            },
            {key1: val993, key2: val994
            }
        ],
                Complete: true
    }
    ```
    Set the end condition rule as **"EndCondition:$.Complete": "Exist"** to end the pagination when the value of the specific node in response exists.

    ![Screenshot showing the End Condition setting for Example 4.3.](<../../_media/pagination_rule_example_4_3_101a55.png>) 

- **Example 4.4: The pagination ends when the value of the specific node in response is a user-defined const value**

    The REST API returns the response in the following structure:
    ```json
    {
        Data: [
            {key1: val1, key2: val2
            },
            {key1: val3, key2: val4
            }
        ],
                Complete: false
    }
    ```
    ......

    And the last response is in the following structure:

    ```json
    {
        Data: [
            {key1: val991, key2: val992
            },
            {key1: val993, key2: val994
            }
        ],
                Complete: true
    }
    ```
    Set the end condition rule as **"EndCondition:$.Complete": "Const:true"** to end the pagination when the value of the specific node in response is a user-defined const value.
        
    ![Screenshot showing the End Condition setting for Example 4.4.](<../../_media/pagination_rule_example_4_4_cc3037.png>) 

- **Example 4.5: The pagination ends when the value of the header key in response equals a user-defined const value**

    The header keys in REST API responses are shown in the structure below:

    Response header 1: `header(Complete->0)`<br />
    ......<br />
    Last Response header: `header(Complete->1)`<br />
        
    Set the end condition rule as **"EndCondition:headers.Complete": "Const:1"** to end the pagination when the value of the header key in response equals a user-defined const value.
        
    ![Screenshot showing the End Condition setting for Example 4.5.](<../../_media/pagination_rule_example_4_5_7207fc.png>) 

- **Example 4.6: The pagination ends when the key exists in the response header**

    The header keys in REST API responses are shown in the structure below:

    Response header 1: `header()`<br />
    ......<br />
    Last Response header: `header(CompleteTime->20220920)`<br />
        
    Set the end condition rule as **"EndCondition:headers.CompleteTime": "Exist"** to end the pagination when the key exists in the response header.

    ![Screenshot showing the End Condition setting for Example 4.6.](<../../_media/pagination_rule_example_4_6_19575a.png>) 

#### Example 5: Set end condition to avoid endless requests when range rule isn't defined

This example provides the configuration steps to send multiple requests when the range rule isn't used. The end condition can be set refer to Example 4.1-4.6 to avoid endless requests. The REST API returns response in the following structure, in which case next page's URL is represented in ***paging.next***.

```json
{
    "data": [
        {
            "created_time": "2017-12-12T14:12:20+0000",
            "name": "album1",
            "id": "1809938745705498_1809939942372045"
        },
        {
            "created_time": "2017-12-12T14:14:03+0000",
            "name": "album2",
            "id": "1809938745705498_1809941802371859"
        },
        {
            "created_time": "2017-12-12T14:14:11+0000",
            "name": "album3",
            "id": "1809938745705498_1809941879038518"
        }
    ],
    "paging": {
        "cursors": {
            "after": "MTAxNTExOTQ1MjAwNzI5NDE=",
            "before": "NDMyNzQyODI3OTQw"
        },
        "previous": "https://graph.facebook.com/me/albums?limit=25&before=NDMyNzQyODI3OTQw",
        "next": "https://graph.facebook.com/me/albums?limit=25&after=MTAxNTExOTQ1MjAwNzI5NDE="
    }
}
...
```
The last response is:

```json
{
    "data": [],
    "paging": {
        "cursors": {
            "after": "MTAxNTExOTQ1MjAwNzI5NDE=",
            "before": "NDMyNzQyODI3OTQw"
        },
        "previous": "https://graph.facebook.com/me/albums?limit=25&before=NDMyNzQyODI3OTQw",
        "next": "Same with Last Request URL"
    }
}
```

*Step 1*: Set **Pagination rules** as **"AbsoluteUrl": "$.paging.next"**.
   
*Step 2*: If `next` in the last response is always the same as the last request URL and isn't empty, the process sends endless requests. Use the end condition to avoid endless requests. Therefore, set the end condition rule by referring to Examples 4.1 through 4.6.

#### Example 6: Set the max request number to avoid endless request

Set **MaxRequestNumber** to avoid endless request as shown in the following screenshot:

![Screenshot showing the Max Request Number setting for Example 6.](<../../_media/pagination_rule_example_6_2f7dcd.png>) 

#### Example 7: The RFC 5988 pagination rule is supported by default

The backend automatically gets the next URL based on the RFC 5988 style links in the header.  

![Screenshot showing samples of the http header that complies with R F C 5988.](<../../_media/pagination_rule_example_7_http_header_d364c7.png>) 

> **Tip**
> If you don't want to enable this default pagination rule, you can set `supportRFC5988` to `false` or just delete it in the script.
>
> ![Screenshot showing how to disable R F C 5988 setting for Example 7.](<../../_media/pagination_rule_example_7_disable_rfc598_1aefb5.png>) 

#### Example 8a: The next request URL is in the response body when using pagination in mapping data flows

This example states how to set the pagination rule and the end condition rule in mapping data flows when the next request URL is from the response body.

The response schema is shown below:

![Screenshot showing the response schema of Example 8.](<../../_media/pagination_rule_example_8_response_schem_2b17e4.png>) 

The pagination rules should be set as the following screenshot:

![Screenshot showing how to set the pagination rule for Example 8.](<../../_media/pagination_rule_example_8_aea893.png>) 

By default, pagination stops when `body.{@odata.nextLink}` is null or empty. 

But if the value of **@odata.nextLink** in the last response body equals the last request URL, it leads to an endless loop. To avoid this condition, define end condition rules.

- If **Value** in the last response is **Empty**, then the end condition rule can be set as below: 

    ![Screenshot showing setting the end condition rule when the last response is empty.](<../../_media/pagination_rule_example_8_end_condition_d38ddf.png>) 
    
- If the value of the complete key in the response header equals to true indicates the end of pagination, then the end condition rule can be set as below: 

    ![Screenshot showing setting the end condition rule when the complete key in the response header equals to true indicates the end of pagination.](<../../_media/pagination_rule_example_8_end_condition_494c1e.png>) 

#### Example 8b: The next request URL is in the response body when using pagination in copy activity

This example demonstrates how to set the pagination rule in a copy activity when the next request URL is contained within the response body.

The response schema is shown below:

![Screenshot showing the response schema of Example 8b.](<../../_media/pagination_rule_example_8_response_schem_2b17e4.png>) 

The pagination rules should be set as shown in the following screenshot:

![Screenshot showing how to set the pagination rule for Example 8b.](<../../_media/pagination_rule_example_8b_0aff8e.png>) 

#### Example 9: The response format is XML and the next request URL is from the response body when use pagination in mapping data flows

This example states how to set the pagination rule in mapping data flows when the response format is XML and the next request URL is from the response body. As shown in the following screenshot, the first URL is *https://\<user\>.dfs.core.windows.net/bugfix/test/movie_1.xml*

![Screenshot showing the response format is X M L and the next request U R L is from the response body.](<../../_media/pagination_rule_example_9_situation_975791.png>) 

The response schema is shown below:

![Screenshot showing the response schema of Example 9.](<../../_media/pagination_rule_example_9_response_schem_923ed6.png>) 

The pagination rule syntax is the same as in Example 8 and should be set as below in this example:

![Screenshot showing setting the pagination rule for Example 9.](<../../_media/pagination_rule_example_9_4d353f.png>)
