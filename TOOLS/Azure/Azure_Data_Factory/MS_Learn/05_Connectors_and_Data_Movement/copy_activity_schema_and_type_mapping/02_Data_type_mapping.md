---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_activity_schema_and_type_mapping/02_Data_type_mapping"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-schema-and-type-mapping"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Schema and data type mapping in copy activity - Data type mapping

[← Schema mapping](<01_Schema_mapping.md>) · [Legacy models →](<03_Legacy_models.md>) · section 2/3 of [Schema and data type mapping in copy activity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn about how copy activity in Azure Data Factory and Azure Synapse Analytics pipelines map schemas and data types from source data to sink data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-schema-and-type-mapping](https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-schema-and-type-mapping); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Copy activity maps source types to sink types by using the following flow:

1. Convert from source native data types to interim data types used by Azure Data Factory and Synapse pipelines.
1. Automatically convert the interim data type as needed to match the corresponding sink types. This step applies to both [default mapping](#default-mapping) and [explicit mapping](#explicit-mapping).
1. Convert from interim data types to sink native data types.

Copy activity currently supports the following interim data types: Boolean, Byte, Byte array, Datetime, DatetimeOffset, Decimal, Double, GUID, Int16, Int32, Int64, SByte, Single, String, Timespan, UInt16, UInt32, and UInt64.

The following data type conversions are supported between the interim types from source to sink.

| Source\Sink | Boolean | Byte array | Date/Time | Decimal | Float-point | GUID | Integer | String | TimeSpan |
| ----------- | ------- | ---------- | ------------- | ------- | --------------- | ---- | ------------ | ------ | -------- |
| Boolean     | ✓       |            |               | ✓       |                 |      | ✓            | ✓      |          |
| Byte array  |         | ✓          |               |         |                 |      |              | ✓      |          |
| Date/Time   |         |            | ✓             |         |                 |      |              | ✓      |          |
| Decimal     | ✓       |            |               | ✓       |                 |      | ✓            | ✓      |          |
| Float-point | ✓       |            |               | ✓       |                 |      | ✓            | ✓      |          |
| GUID        |         |            |               |         |                 | ✓    |              | ✓      |          |
| Integer     | ✓       |            |               | ✓       |                 |      | ✓            | ✓      |          |
| String      | ✓       | ✓          | ✓             | ✓       |                 | ✓    | ✓            | ✓      | ✓        |
| TimeSpan    |         |            |               |         |                 |      |              | ✓      | ✓        |

(1) Date/Time includes DateTime, DateTimeOffset, Date, and Time.

(2) Float-point includes Single and Double.

(3) Integer includes SByte, Byte, Int16, UInt16, Int32, UInt32, Int64, and UInt64.

> **Note**
> - Currently, such data type conversion is supported when copying between tabular data. Hierarchical sources and sinks aren't supported, which means there's no system-defined data type conversion between source and sink interim types.
> - This feature works with the latest dataset model. If you don't see this option from the UI, try creating a new dataset.

Copy activity supports the following properties for data type conversion (under the `translator` section for programmatic authoring):

| Property                         | Description                                                  | Required |
| -------------------------------- | ------------------------------------------------------------ | -------- |
| typeConversion | Enable the new data type conversion experience.
Default value is false due to backward compatibility.

For new copy activities created through Data Factory authoring UI since late June 2020, this data type conversion is enabled by default for the best experience. You can see the following type conversion settings on copy activity -> mapping tab for applicable scenarios.
To create pipeline programmatically, you need to explicitly set `typeConversion` property to true to enable it.
For existing copy activities created before this feature is released, you won't see type conversion options on the authoring UI for backward compatibility. | No |
| typeConversionSettings           | A group of type conversion settings. Apply when `typeConversion` is set to `true`. The following properties are all under this group. | No       |
| *Under `typeConversionSettings`* |                                                              |          |
| allowDataTruncation              | Allow data truncation when converting source data to sink with different type during copy, for example, from decimal to integer, from DatetimeOffset to Datetime. <br>Default value is true. | No       |
| treatBooleanAsNumber             | Treat booleans as numbers, for example, true as 1.<br>Default value is false. | No       |
| dateFormat | Format string when converting between dates and strings, such as `yyyy-MM-dd`. Refer to [Custom Date and Time Format Strings](https://learn.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings) for detailed information. | No |
| dateTimeFormat | Format string when converting between dates without time zone offset and strings, such as `yyyy-MM-dd HH:mm:ss.fff`. Refer to [Custom Date and Time Format Strings](https://learn.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings) for detailed information. | No |
| dateTimeOffsetFormat | Format string when converting between dates with time zone offset and strings, such as `yyyy-MM-dd HH:mm:ss.fff zzz`. Refer to [Custom Date and Time Format Strings](https://learn.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings) for detailed information. | No |
| timeSpanFormat | Format string when converting between time periods and strings, such as `dd\.hh\:mm`. Refer to [Custom TimeSpan Format Strings](https://learn.microsoft.com/en-us/dotnet/standard/base-types/custom-timespan-format-strings) for detailed information. | No |
| timeFormat | Format string when converting between time and strings, such as `HH:mm:ss.fff`. Refer to [Custom Date and Time Format Strings](https://learn.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings) for detailed information. | No |
| culture | Culture information to use when converting types, such as `en-us` or `fr-fr`. | No |

**Example:**

```json
{
    "name": "CopyActivity",
    "type": "Copy",
    "typeProperties": {
        "source": {
        	"type": "ParquetSource"
        },
        "sink": {
            "type": "SqlSink"
        },
        "translator": {
            "type": "TabularTranslator",
            "typeConversion": true,
            "typeConversionSettings": {
                "allowDataTruncation": true,
                "treatBooleanAsNumber": true,
                "dateTimeFormat": "yyyy-MM-dd HH:mm:ss.fff",
                "dateTimeOffsetFormat": "yyyy-MM-dd HH:mm:ss.fff zzz",
                "timeSpanFormat": "dd\.hh\:mm",
                "culture": "en-gb"
            }
        }
	},
    ...
}
```
