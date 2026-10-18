---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/function_reference/07_String_functions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom calculation function reference - String functions

[← Date, timestamp, and interval functions](<06_Date_timestamp_and_interval_functi.md>) · [Miscellaneous functions →](<08_Miscellaneous_functions.md>) · section 7/8 of [Custom calculation function reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Complete reference of supported functions for custom calculations in AI/BI dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following functions to transform strings. To transform datetime strings, see [Cast functions](#cast-functions).

| Function | Description |
| --- | --- |
| [base64(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/base64) | Converts the argument to a base64 string. |
| [char(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/char) | Returns the character at the supplied UTF-16 code point. |
| [charindex(substr, str [, pos])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/charindex) | Returns the position of the first occurrence of `substr` in `str` after position `pos`. |
| [concat(expr1, expr2 [, ...])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/concat) | Returns the concatenation of the arguments. |
| [concat\_ws(sep [, expr1 [, ...]])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/concat_ws) | Returns the concatenation of strings separated by `sep`. |
| [contains(left, right)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/contains) | Returns `true` if `right` is found in `left`. |
| [convert\_timezone(sourceTz, targetTz, sourceTs)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/convert_timezone) | Converts the timestamp `sourceTs` from the `sourceTz` time zone to `targetTz` time zone. |
| [decode(expr, charSet)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/decode_cs) | Translates binary `expr` to a string using the character set encoding `charSet`. |
| [endswith(left, right)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/endswith) | Returns `true` if `left` ends with `right`. |
| [find\_in\_set(str, str\_array)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/find_in_set) | Returns the index (1-based) of the given string in the comma-delimited list. |
| [format\_number(expr, scale)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/format_number) | Formats `expr` like `#,###,###.##`, rounded to `scale` decimal places. |
| [format\_string(format, expr [, ...])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/format_string) | Returns a formatted string from printf-style format strings. |
| [hex(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/hex) | Converts `expr` to hexadecimal. |
| [initcap(str)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/initcap) | Returns `str` with the first letter of each word in uppercase. |
| [instr(str, substr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/instr) | Returns the position of the first occurrence of `substr` in `str`. |
| [lcase(str)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/lcase) | Returns `str` with all characters changed to lowercase. |
| [left(str, len)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/left) | Returns the leftmost `len` characters from the string `str`. |
| [len(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/len) | Returns the length of the string or binary expression. |
| [length(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/length) | Returns the length of the string or binary expression. |
| [levenshtein(str1, str2 [, threshold])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/levenshtein) | Returns the Levenshtein distance between the two given strings. |
| [locate(substr, str [, pos])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/locate) | Returns the position of the first occurrence of `substr` in `str` after position `pos`. |
| [lower(str)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/lower) | Returns `str` with all characters changed to lowercase. |
| [lpad(str, len [, pad])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/lpad) | Returns `str` left-padded with `pad` to a length of `len`. |
| [ltrim(str [, trimStr])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ltrim) | Removes leading characters from `str`. |
| [md5(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/md5) | Returns an MD5 128-bit checksum as a hex string. |
| [parse\_url(url, partToExtract [, key])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/parse_url) | Extracts a part from `url`. |
| [position(substr, str [, pos])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/position) | Returns the position of the first occurrence of `substr` in `str` after position `pos`. |
| [printf(format, expr [, ...])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/printf) | Returns a formatted string from printf-style format strings. |
| [regexp\_count(str, regexp)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regexp_count) | Returns the number of times the regular expression `regexp` matches in `str`. |
| [regexp\_extract(str, regexp [, idx])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regexp_extract) | Extracts a group that matches `regexp`. |
| [regexp\_instr(str, regexp)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regexp_instr) | Returns the position of the first match of `regexp` in `str`. |
| [regexp\_replace(str, regexp, rep [, position])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regexp_replace) | Replaces all substrings of `str` that match `regexp` with `rep`. |
| [regexp\_substr(str, regexp)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regexp_substr) | Returns the substring that matches the regular expression `regexp` within `str`. |
| [repeat(str, n)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/repeat) | Returns the string that repeats `str` `n` times. |
| [replace(str, search [, replace])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/replace) | Replaces all occurrences of `search` with `replace` in `str`. |
| [reverse(str)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/reverse) | Returns `str` with the order of the characters reversed. |
| [right(str, len)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/right) | Returns the rightmost `len` characters from the string `str`. |
| [rtrim([trimStr,] str)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/rtrim) | Returns `str` with trailing characters removed. |
| [sha2(expr, bitLength)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/sha2) | Returns the SHA-2 family of hash functions. |
| [split\_part(str, delimiter, partNum)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/split_part) | Splits `str` by `delimiter` and returns the requested part. |
| [startswith(left, right)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/startswith) | Returns `true` if `left` starts with `right`. |
| [substr(str, pos [, len])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/substr) | Returns the substring of `str` starting at `pos` with length `len`. |
| [substring(str, pos [, len])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/substring) | Returns the substring of `str` starting at `pos` with length `len`. |
| [substring\_index(str, delim, count)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/substring_index) | Returns the substring before `count` occurrences of `delim`. |
| [to\_char(expr [, fmt])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/to_char) | Converts `expr` to a string. |
| [to\_number(expr [, fmt])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/to_number) | Converts string `expr` to a number. |
| [translate(input, from, to)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/translate) | Translates `input` by replacing characters in `from` with corresponding characters in `to`. |
| [trim(str [, trimStr])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/trim) | Removes leading and trailing characters from `str`. |
| [ucase(str)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ucase) | Returns `str` with all characters changed to uppercase. |
| [upper(str)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/upper) | Returns `str` with all characters changed to uppercase. |
| [url\_encode(str)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/url_encode) | Encodes `str` for use in URL query parameters. |
