---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/data_flow_expression_functions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-expression-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Expression functions in mapping data flows

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-expression-functions)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about expression functions in mapping data flows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-expression-functions](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-expression-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Data flows are available in both Azure Data Factory pipelines and Azure Synapse Analytics pipelines. This article applies to mapping data flows. If you're new to transformations, refer to the introductory article [Transform data using mapping data flows](<../03_Tutorials/tutorial_data_flow/_index.md>).

This article provides details about expression functions supported by Azure Data Factory and Azure Synapse Analytics in mapping data flows.

## Expression functions list

In Azure Data Factory and Azure Synapse Analytics pipelines, use the expression language of the mapping data flow feature to configure data transformations.

| Expression function | Task |
|-----|-----|
| [abs](<data_flow_expressions_usage/_index.md>) | Gives the absolute value of a number.  |
| [acos](<data_flow_expressions_usage/_index.md>) | Calculates a cosine inverse value.  |
| [add](<data_flow_expressions_usage/_index.md>) | Adds a pair of strings or numbers. Adds a date to a number of days. Adds a duration to a time stamp. Appends one array of similar type to another. Same as the `+` operator.  |
| [and](<data_flow_expressions_usage/_index.md>) | Uses the logical `AND` operator. Same as `&&`.  |
| [asin](<data_flow_expressions_usage/_index.md>) | Calculates an inverse sine value.  |
| [assertErrorMessages](<data_flow_expressions_usage/_index.md>) | Returns a map of all assert messages. |
| [atan](<data_flow_expressions_usage/_index.md>) | Calculates an inverse tangent value.  |
| [atan2](<data_flow_expressions_usage/_index.md>) | Returns the angle in radians between the positive x-axis of a plane and the point given by the coordinates.  |
| [between](<data_flow_expressions_usage/_index.md>) | Checks if the first value is in between two other values inclusively. You can compare numeric, string, and `datetime` values.  |
| [bitwiseAnd](<data_flow_expressions_usage/_index.md>) | Uses the bitwise `And` operator across integral types. Same as the `&` operator.  |
| [bitwiseOr](<data_flow_expressions_usage/_index.md>) | Uses the bitwise `Or` operator across integral types. Same as the `|` operator.  |
| [bitwiseXor](<data_flow_expressions_usage/_index.md>) | Uses the bitwise `Or` operator across integral types. Same as the `|` operator.  |
| [blake2b](<data_flow_expressions_usage/_index.md>) | Calculates the Blake2 digest of a set of columns of varying primitive data types when given a bit length. The bit length can only be multiples of 8 between 8 and 512. You can use it to calculate a fingerprint for a row.  |
| [blake2bBinary](<data_flow_expressions_usage/_index.md>) | Calculates the Blake2 digest of a set of columns of varying primitive data types when given a bit length, which can only be multiples of 8 between 8 and 512. You can use it to calculate a fingerprint for a row.  |
| [case](<data_flow_expressions_usage/_index.md>) | Applies one value or the other based on alternating conditions. If the number of inputs is even, the other is defaulted to `NULL` for the last condition.  |
| [cbrt](<data_flow_expressions_usage/_index.md>) | Calculates the cube root of a number.  |
| [ceil](<data_flow_expressions_usage/_index.md>) | Returns the smallest integer not smaller than the number.  |
| [coalesce](<data_flow_expressions_usage/_index.md>) | Returns the first not null value from a set of inputs. All inputs should be of the same type.  |
| [columnNames](<data_flow_expressions_usage/_index.md>) | Gets the names of all output columns for a stream. You can pass an optional stream name as the first argument and optional second argument to return only schema drift columns.  |
| [columns](<data_flow_expressions_usage/_index.md>) | Gets the values of all output columns for a stream. You can pass an optional stream name as the second argument.   |
| [compare](<data_flow_expressions_usage/_index.md>) | Compares two values of the same type. Returns a negative integer if value1 < value2 or 0 if value1 == value2, and returns a positive value if value1 > value2.  |
| [concat](<data_flow_expressions_usage/_index.md>) | Concatenates a variable number of strings together. Same as the `+` operator with strings.  |
| [concatWS](<data_flow_expressions_usage/_index.md>) | Concatenates a variable number of strings together with a separator. The first parameter is the separator.  |
| [cos](<data_flow_expressions_usage/_index.md>) | Calculates a cosine value.  |
| [cosh](<data_flow_expressions_usage/_index.md>) | Calculates a hyperbolic cosine of a value.  |
| [crc32](<data_flow_expressions_usage/_index.md>) | Calculates the CRC32 hash of a set of columns of varying primitive data types when given a bit length. The bit length must be of values `0` (`256`), `224`, `256`, `384`, and `512`. You can use it to calculate a fingerprint for a row.  |
| [degrees](<data_flow_expressions_usage/_index.md>) | Converts radians to degrees.  |
| [divide](<data_flow_expressions_usage/_index.md>) | Divides a pair of numbers. Same as the `/` operator.  |
| [dropLeft](<data_flow_expressions_usage/_index.md>) | Removes as many characters as specified from the left of the string. If the drop requested exceeds the length of the string, an empty string is returned.|
| [dropRight](<data_flow_expressions_usage/_index.md>) | Removes as many characters as specified from the right of the string. If the drop requested exceeds the length of the string, an empty string is returned.|
| [endsWith](<data_flow_expressions_usage/_index.md>) | Checks if the string ends with the supplied string.  |
| [equals](<data_flow_expressions_usage/_index.md>) | Uses the comparison equals operator. Same as the `==` operator.  |
| [equalsIgnoreCase](<data_flow_expressions_usage/_index.md>) | Uses the comparison equals operator and ignores case. Same as the `<=>` operator.  |
| [escape](<data_flow_expressions_usage/_index.md>) | Escapes a string according to a format. Literal values for acceptable format are `json`, `xml`, `ecmascript`, `html`, and `java`.|
| [expr](<data_flow_expressions_usage/_index.md>) | Results in an expression from a string. Equivalent to writing the expression in a nonliteral form. You can use it to pass parameters as string representations.|
| [factorial](<data_flow_expressions_usage/_index.md>) | Calculates the factorial of a number.  |
| [false](<data_flow_expressions_usage/_index.md>) | Always returns a false value. Use the function `syntax(false())` if there's a column named `false`.  |
| [floor](<data_flow_expressions_usage/_index.md>) | Returns the largest integer not greater than the number.  |
| [fromBase64](<data_flow_expressions_usage/_index.md>) | Decodes the specific base64-encoded string.|
| [greater](<data_flow_expressions_usage/_index.md>) | Uses the comparison greater than operator. Same as the `>` operator.  |
| [greaterOrEqual](<data_flow_expressions_usage/_index.md>) | Uses the comparison greater than or equal to operator. Same as the `>=` operator.  |
| [greatest](<data_flow_expressions_usage/_index.md>) | Returns the greatest value among the list of values as input skipping null values. Returns null if all inputs are null.  |
| [hasColumn](<data_flow_expressions_usage/_index.md>) | Checks for a column value by name in the stream. You can pass an optional stream name as the second argument. Column names known at design time should be addressed by using their name only. Computed inputs aren't supported, but you can use parameter substitutions.  |
| [hasError](<data_flow_expressions_usage/_index.md>) | Checks if the assert with the provided ID is marked as an error. |
| [iif](<data_flow_expressions_usage/_index.md>) | Applies one value or the other based on a condition. If the other is unspecified, the value is considered `NULL`. Both the values must be compatible (for example, numeric or string).  |
| [iifNull](<data_flow_expressions_usage/_index.md>) | Returns the first not null item when given two or more inputs. This function is equivalent to `coalesce`. |
| [initCap](<data_flow_expressions_usage/_index.md>) | Converts the first letter of every word to uppercase. Words are identified as separated by whitespace.  |
| [instr](<data_flow_expressions_usage/_index.md>) | Finds the position (1 based) of the substring within a string. If not found, `0` is returned.  |
| [isDelete](<data_flow_expressions_usage/_index.md>) | Checks if the row is marked for delete. For transformations that take more than one input stream, you can pass the (1-based) index of the stream. The stream index should be either `1` or `2`, and the default value is `1`.  |
| [isError](<data_flow_expressions_usage/_index.md>) | Checks if the row is marked as error. For transformations that take more than one input stream, you can pass the (1-based) index of the stream. The stream index should be either `1` or `2`. The default value is `1`.  |
| [isIgnore](<data_flow_expressions_usage/_index.md>) | Checks if the row should be ignored. For transformations that take more than one input stream, you can pass the (1-based) index of the stream. The stream index should be either `1` or `2`. The default value is `1`.  |
| [isInsert](<data_flow_expressions_usage/_index.md>) | Checks if the row is marked for insert. For transformations that take more than one input stream, you can pass the (1-based) index of the stream. The stream index should be either `1` or `2`. The default value is `1`.  |
| [isMatch](<data_flow_expressions_usage/_index.md>) | Checks if the row is matched at lookup. For transformations that take more than one input stream, you can pass the (1-based) index of the stream. The stream index should be either `1` or `2`. The default value is `1`.  |
| [isNull](<data_flow_expressions_usage/_index.md>) | Checks if the value is `NULL`.  |
| [isUpdate](<data_flow_expressions_usage/_index.md>) | Checks if the row is marked for update. For transformations that take more than one input stream, you can pass the (1-based) index of the stream. The stream index should be either `1` or `2`. The default value is `1`.  |
| [isUpsert](<data_flow_expressions_usage/_index.md>) | Checks if the row is marked for insert. For transformations that take more than one input stream, you can pass the (1-based) index of the stream. The stream index should be either `1` or `2`. The default value is 1.  |
| [jaroWinkler](<data_flow_expressions_usage/_index.md>) | Gets the JaroWinkler distance between two strings. |
| [least](<data_flow_expressions_usage/_index.md>) | Uses the comparison lesser than or equal to operator. Same as the `<=` operator.  |
| [left](<data_flow_expressions_usage/_index.md>) | Extracts a substring start at index `1` with the number of characters. Same as `SUBSTRING(str, 1, n)`.  |
| [length](<data_flow_expressions_usage/_index.md>) | Returns the length of the string.  |
| [lesser](<data_flow_expressions_usage/_index.md>) | Uses the comparison less operator. Same as the `<` operator.  |
| [lesserOrEqual](<data_flow_expressions_usage/_index.md>) | Uses the comparison lesser than or equal to operator. Same as the `<=` operator.  |
| [levenshtein](<data_flow_expressions_usage/_index.md>) | Gets the levenshtein distance between two strings.  |
| [like](<data_flow_expressions_usage/_index.md>) | Uses a pattern with a string that's matched literally. The exception is the special symbol  `_` that matches any one character in the input (similar to .* in ```posix``` regular expressions).|
| [locate](<data_flow_expressions_usage/_index.md>) | Finds the position (1 based) of the substring within a string that starts a certain position. If the position is omitted, start from the beginning of the string. If not found, `0` is returned.  |
| [log](<data_flow_expressions_usage/_index.md>) | Calculates the log value. You can supply an optional base or else a Euler number if used.  |
| [log10](<data_flow_expressions_usage/_index.md>) | Calculates the log value based on a 10 base.  |
| [lower](<data_flow_expressions_usage/_index.md>) | Lowercases a string.  |
| [lpad](<data_flow_expressions_usage/_index.md>) | Left pads the string by the supplied padding until it's of a certain length. If the string is equal to or greater than the length, the string is trimmed to the length.  |
| [ltrim](<data_flow_expressions_usage/_index.md>) | Left trims a string of leading characters. If the second parameter is unspecified, it trims whitespace. Otherwise, it trims any character specified in the second parameter.  |
| [md5](<data_flow_expressions_usage/_index.md>) | Calculates the MD5 digest of a set of columns of varying primitive data types and returns a 32-character hex string. You can use it to calculate a fingerprint for a row.  |
| [minus](<data_flow_expressions_usage/_index.md>) | Subtracts numbers. Subtracts the number of days from a date. Subtracts duration from a time stamp. Subtracts two time stamps to get the difference in milliseconds. Same as the `-` operator.  |
| [mod](<data_flow_expressions_usage/_index.md>) | Gives the modulus of a pair of numbers. Same as the `%` operator.  |
| [multiply](<data_flow_expressions_usage/_index.md>) | Multiplies a pair of numbers. Same as the `*` operator.  |
| [negate](<data_flow_expressions_usage/_index.md>) | Negates a number. Turns positive numbers to negative and vice versa.  |
| [nextSequence](<data_flow_expressions_usage/_index.md>) | Returns the next unique sequence. The number is consecutive only within a partition and is prefixed by the partition ID.  |
| [normalize](<data_flow_expressions_usage/_index.md>) | Normalizes the string value to separate accented Unicode characters.  |
| [not](<data_flow_expressions_usage/_index.md>) | Uses the logical negation operator.  |
| [notEquals](<data_flow_expressions_usage/_index.md>) | Uses the comparison not equals operator. Same as the `!=` operator.  |
| [null](<data_flow_expressions_usage/_index.md>) | Returns a `NULL` value. Use the function `syntax(null())` if there's a column named `null`. Any operation that uses it results in a `NULL`.  |
| [or](<data_flow_expressions_usage/_index.md>) | Uses the logical `OR` operator. Same as `||`.  |
| [pMod](<data_flow_expressions_usage/_index.md>) | Gives the positive modulus of a pair of numbers.  |
| [partitionId](<data_flow_expressions_usage/_index.md>) | Returns the current partition ID that the input row is in.  |
| [power](<data_flow_expressions_usage/_index.md>) | Raises one number to the power of another.  |
| [radians](<data_flow_expressions_usage/_index.md>) | Converts degrees to radians.|
| [random](<data_flow_expressions_usage/_index.md>) | Returns a random number when given an optional seed within a partition. The seed should be a fixed value and is used with the partition ID to produce random values.  |
| [regexExtract](<data_flow_expressions_usage/_index.md>) | Extracts a matching substring for a specific regex pattern. The last parameter identifies the match group and defaults to 1 if omitted. Use `` `<regex>` `` to match a string without escaping.  |
| [regexMatch](<data_flow_expressions_usage/_index.md>) | Checks if the string matches the specific regex pattern. Use `` `<regex>` `` to match a string without escaping.  |
| [regexReplace](<data_flow_expressions_usage/_index.md>) | Replaces all occurrences of a regex pattern with another substring in the specific string. Use `` `<regex>` `` to match a string without escaping.  |
| [regexSplit](<data_flow_expressions_usage/_index.md>) | Splits a string based on a delimiter based on regex and returns an array of strings.  |
| [replace](<data_flow_expressions_usage/_index.md>) | Replaces all occurrences of a substring with another substring in the specific string. If the last parameter is omitted, it defaults to an empty string.  |
| [reverse](<data_flow_expressions_usage/_index.md>) | Reverses a string.  |
| [right](<data_flow_expressions_usage/_index.md>) | Extracts a substring with the number of characters from the right. Same as `SUBSTRING(str, LENGTH(str) - n, n)`.  |
| [rlike](<data_flow_expressions_usage/_index.md>) | Checks if the string matches the specific regex pattern.  |
| [round](<data_flow_expressions_usage/_index.md>) | Rounds a number when given an optional scale and an optional rounding mode. If the scale is omitted, it defaults to 0. If the mode is omitted, it defaults to `ROUND_HALF_UP(5)`. |
| [rpad](<data_flow_expressions_usage/_index.md>) | Right pads the string by the supplied padding until it's of a certain length. If the string is equal to or greater than the length, the string is trimmed to the length.  |
| [rtrim](<data_flow_expressions_usage/_index.md>) | Right trims a string of trailing characters. If the second parameter is unspecified, it trims whitespace. Otherwise, it trims any character specified in the second parameter.  |
| [sha1](<data_flow_expressions_usage/_index.md>) | Calculates the SHA-1 digest of a set of columns of varying primitive data types and returns a 40-character hex string. You can use it to calculate a fingerprint for a row.  |
| [sha2](<data_flow_expressions_usage/_index.md>) | Calculates the SHA-2 digest of a set of columns of varying primitive data types when given a bit length, which can only be of values `0` (`256`), `224`, `256`, `384`, and `512`. You can use it to calculate a fingerprint for a row.  |
| [sin](<data_flow_expressions_usage/_index.md>) | Calculates a sine value.  |
| [sinh](<data_flow_expressions_usage/_index.md>) | Calculates a hyperbolic sine value.  |
| [soundex](<data_flow_expressions_usage/_index.md>) | Gets the ```soundex``` code for the string.  |
| [split](<data_flow_expressions_usage/_index.md>) | Splits a string based on a delimiter and returns an array of strings.  |
| [sqrt](<data_flow_expressions_usage/_index.md>) | Calculates the square root of a number.  |
| [startsWith](<data_flow_expressions_usage/_index.md>) | Checks if the string starts with the supplied string.  |
| [substring](<data_flow_expressions_usage/_index.md>) | Extracts a substring of a certain length from a position. Position is 1 based. If the length is omitted, it defaults to the end of the string.  |
| [substringIndex](<data_flow_expressions_usage/_index.md>) | Extracts the substring before `count` occurrences of the delimiter. If `count` is positive, everything to the left of the final delimiter (counting from the left) is returned. If `count` is negative, everything to the right of the final delimiter (counting from the right) is returned.  |
| [tan](<data_flow_expressions_usage/_index.md>) | Calculates a tangent value.  |
| [tanh](<data_flow_expressions_usage/_index.md>) | Calculates a hyperbolic tangent value.  |
| [translate](<data_flow_expressions_usage/_index.md>) | Replaces one set of characters by another set of characters in the string. Characters have one-to-one replacement.  |
| [trim](<data_flow_expressions_usage/_index.md>) | Trims a string of leading and trailing characters. If the second parameter is unspecified, it trims whitespace. Otherwise, it trims any character specified in the second parameter.  |
| [true](<data_flow_expressions_usage/_index.md>) | Always returns a true value. Use the function `syntax(true())` if a column is named `true`.  |
| [typeMatch](<data_flow_expressions_usage/_index.md>) | Matches the type of the column. Used in pattern expressions only. Number matches short, integer, long, double, float, or decimal. Integral matches short, integer,  and long. Fractional matches double, float,  and decimal. Datetime matches the date or time stamp type. |
| [unescape](<data_flow_expressions_usage/_index.md>) | Unescapes a string according to a format. Literal values for acceptable format are `json`, `xml`, `ecmascript`, `html`, and `java`.|
| [upper](<data_flow_expressions_usage/_index.md>) | Uppercases a string.  |
| [uuid](<data_flow_expressions_usage/_index.md>) | Returns the generated UUID.  |
| [xor](<data_flow_expressions_usage/_index.md>) | Gives the logical `XOR` operator. Same as the `^` operator.  |
|||

## Related content

- List of all [aggregate functions](<data_flow_aggregate_functions.md>).
- List of all [array functions](<data_flow_array_functions.md>).
- List of all [cached lookup functions](<data_flow_cached_lookup_functions.md>).
- List of all [conversion functions](<data_flow_conversion_functions.md>).
- List of all [date and time functions](<data_flow_date_time_functions.md>).
- List of all [map functions](<data_flow_map_functions.md>).
- List of all [metafunctions](<data_flow_metafunctions.md>).
- List of all [window functions](<data_flow_window_functions.md>).
- Usage details of all [data transformation expressions](<data_flow_expressions_usage/_index.md>).
- Learn how to use [Expression Builder](<concepts_data_flow_expression_builder/_index.md>).
