---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/data_flow_conversion_functions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-conversion-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Conversion functions in mapping data flows

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-conversion-functions)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about conversion functions in mapping data flows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-conversion-functions](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-conversion-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Data flows are available in both Azure Data Factory pipelines and Azure Synapse Analytics pipelines. This article applies to mapping data flows. If you're new to transformations, refer to the introductory article [Transform data using mapping data flows](<../03_Tutorials/tutorial_data_flow/_index.md>).

This article provides details about expressions and functions supported by Azure Data Factory and Azure Synapse Analytics in mapping data flows.

## Conversion function list

Conversion functions are used to convert data and test for data types

| Conversion function | Task |
|----|----|
| [ascii](<data_flow_expressions_usage/_index.md>) | Returns the numeric value of the input character. If the input string has more than one character, the numeric value of the first character is returned.|
| [char](<data_flow_expressions_usage/_index.md>) | Returns the ASCII character represented by the input number. If the number is greater than 256, the result is equivalent to char (number % 256).|
| [decode](<data_flow_expressions_usage/_index.md>) | Decodes the encoded input data into a string based on the specific charset. You can use a second (optional) argument to specify which charset to use: `US-ASCII`, `ISO-8859-1`, `UTF-8` (default), `UTF-16BE`, `UTF-16LE`, or `UTF-16`.|
| [encode](<data_flow_expressions_usage/_index.md>) | Encodes the input string data into binary based on a charset. You can use a second (optional) argument to specify which charset to use: `US-ASCII`, `ISO-8859-1`, `UTF-8` (default), `UTF-16BE`, `UTF-16LE`, or `UTF-16`.|
| [isBitSet](<data_flow_expressions_usage/_index.md>) | Checks if a bit position is set in this bitset.|
| [setBitSet](<data_flow_expressions_usage/_index.md>) | Sets bit positions in this bitset.|
| [isBoolean](<data_flow_expressions_usage/_index.md>) | Checks if the string value is a Boolean value according to the rules of ``toBoolean()``.|
| [isByte](<data_flow_expressions_usage/_index.md>) | Checks if the string value is a byte value given an optional format according to the rules of ``toByte()``.|
| [isDate](<data_flow_expressions_usage/_index.md>) | Checks if the input date string is a date by using an optional input date format. Refer to Java's `SimpleDateFormat` class for available formats. If the input date format is omitted, the default format is ``yyyy-[M]M-[d]d``. Accepted formats are `[ yyyy, yyyy-[M]M, yyyy-[M]M-[d]d, yyyy-[M]M-[d]dT* ]`.|
| [isShort](<data_flow_expressions_usage/_index.md>) | Checks if the string value is a short value given an optional format according to the rules of ``toShort()``.|
| [isInteger](<data_flow_expressions_usage/_index.md>) | Checks if the string value is an integer value given an optional format according to the rules of ``toInteger()``.|
| [isLong](<data_flow_expressions_usage/_index.md>) | Checks if the string value is a long value given an optional format according to the rules of ``toLong()``.|
| [isNan](<data_flow_expressions_usage/_index.md>) | Checks if a value isn't a number.|
| [isFloat](<data_flow_expressions_usage/_index.md>) | Checks if the string value is a float value given an optional format according to the rules of ``toFloat()``.|
| [isDouble](<data_flow_expressions_usage/_index.md>) | Checks if the string value is a double value given an optional format according to the rules of ``toDouble()``.|
| [isDecimal](<data_flow_expressions_usage/_index.md>) | Checks if the string value is a decimal value given an optional format according to the rules of ``toDecimal()``.|
| [isTimestamp](<data_flow_expressions_usage/_index.md>) | Checks if the input date string is a time stamp by using an optional input time-stamp format. Refer to Java's `SimpleDateFormat` class for available formats. If the time stamp is omitted, the default pattern ``yyyy-[M]M-[d]d hh:mm:ss[.f...]`` is used. You can pass an optional time zone in the form of `GMT`, `PST`, `UTC`, and `America/Cayman`. `Timestamp` supports up to millisecond accuracy with a value of 999. Refer to Java's `SimpleDateFormat` class for available formats.|
| [toBase64](<data_flow_expressions_usage/_index.md>) | Encodes the specific string in base64.  |
| [toBinary](<data_flow_expressions_usage/_index.md>) | Converts any numeric/date/time stamp/string to binary representation.  |
| [toBoolean](<data_flow_expressions_usage/_index.md>) | Converts a value of (`t`, `true`, `y`, `yes`, `1`) to `true` and (`f`, `false`, `n`, `no`, `0`) to `false` and `NULL` for any other value.  |
| [toByte](<data_flow_expressions_usage/_index.md>) | Converts any numeric or string to a byte value. You can use an optional Java decimal format for the conversion.  |
| [toDate](<data_flow_expressions_usage/_index.md>) | Converts an input date string to date by using an optional input date format. Refer to Java's `SimpleDateFormat` class for available formats. If the input date format is omitted, the default format is `yyyy-[M]M-[d]d`. Accepted formats are `[ yyyy, yyyy-[M]M, yyyy-[M]M-[d]d, yyyy-[M]M-[d]dT* ]`.  |
| [toDecimal](<data_flow_expressions_usage/_index.md>) | Converts any numeric or string to a decimal value. If precision and scale aren't specified, it defaults to `(10,2)`. You can use an optional Java decimal format for the conversion. Use an optional locale format in the form of a BCP47 language like en-US, de, or zh-CN.  |
| [toDouble](<data_flow_expressions_usage/_index.md>) | Converts any numeric or string to a double value. You can use an optional Java decimal format for the conversion. Use an optional locale format in the form of a BCP47 language like en-US, de, or zh-CN.  |
| [toFloat](<data_flow_expressions_usage/_index.md>) | Converts any numeric or string to a float value. You can use an optional Java decimal format for the conversion. Truncates any double.  |
| [toInteger](<data_flow_expressions_usage/_index.md>) | Converts any numeric or string to an integer value. You can use an optional Java decimal format for the conversion. Truncates any long, float, double.  |
| [toLong](<data_flow_expressions_usage/_index.md>) | Converts any numeric or string to a long value. You can use an optional Java decimal format for the conversion. Truncates any float, double.  |
| [toShort](<data_flow_expressions_usage/_index.md>) | Converts any numeric or string to a short value. You can use an optional Java decimal format for the conversion. Truncates any integer, long, float, double.  |
| [toString](<data_flow_expressions_usage/_index.md>) | Converts a primitive data type to a string. You can specify a format for numbers and date. If unspecified, the system default is picked. Java decimal format is used for numbers. Refer to Java's `SimpleDateFormat` class for all possible date formats. The default format is `yyyy-MM-dd`.  |
| [toTimestamp](<data_flow_expressions_usage/_index.md>) | Converts a string to a time stamp given an optional time-stamp format. If the time stamp is omitted, the default pattern `yyyy-[M]M-[d]d hh:mm:ss[.f...]` is used. You can pass an optional time zone in the form of `GMT`, `PST`, `UTC`, and `America/Cayman`. `Timestamp` supports up to millisecond accuracy with a value of 999. Refer to Java's `SimpleDateFormat` class for [available formats](https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html).  |
| [toUTC](<data_flow_expressions_usage/_index.md>) | Converts the time stamp to UTC. You can pass an optional time zone in the form of `GMT`, `PST`, `UTC`, and `America/Cayman`. It default to the current time zone. Refer to Java's `SimpleDateFormat` class for [available formats](https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html).  |
|||

## Related content

- List of all [aggregate functions](<data_flow_aggregate_functions.md>).
- List of all [array functions](<data_flow_array_functions.md>).
- List of all [cached lookup functions](<data_flow_cached_lookup_functions.md>).
- List of all [date and time functions](<data_flow_date_time_functions.md>).
- List of all [expression functions](<data_flow_expression_functions.md>).
- List of all [map functions](<data_flow_map_functions.md>).
- List of all [metafunctions](<data_flow_metafunctions.md>).
- List of all [window functions](<data_flow_window_functions.md>).
- Usage details of all [data transformation expressions](<data_flow_expressions_usage/_index.md>).
- Learn how to use [Expression Builder](<concepts_data_flow_expression_builder/_index.md>).
