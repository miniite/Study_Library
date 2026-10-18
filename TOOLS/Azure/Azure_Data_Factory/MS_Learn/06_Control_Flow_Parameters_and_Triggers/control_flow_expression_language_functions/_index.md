---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_expression_language_functions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Expressions and functions in Azure Data Factory and Azure Synapse Analytics

**Learn page, split into 93 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions)

<!-- explainer:start -->
> **From Microsoft Learn** - This article provides information about expressions and functions that you can use in creating Azure Data Factory and Azure Synapse Analytics pipeline entities.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article provides details about expressions and functions supported by Azure Data Factory and Azure Synapse Analytics.

## Sections (read in order)

1. [Expressions](<01_Expressions.md>)
2. [Examples](<02_Examples.md>)
3. [Date functions](<03_Date_functions.md>)
4. [String functions](<04_String_functions.md>)
5. [Collection functions](<05_Collection_functions.md>)
6. [Logical functions](<06_Logical_functions.md>)
7. [Conversion functions](<07_Conversion_functions.md>)
8. [Math functions](<08_Math_functions.md>)
9. [Function reference - ```add```](<09_Function_reference_add.md>)
10. [Function reference - ```addDays```](<10_Function_reference_addDays.md>)
11. [Function reference - ```addHours```](<11_Function_reference_addHours.md>)
12. [Function reference - ```addMinutes```](<12_Function_reference_addMinutes.md>)
13. [Function reference - ```addSeconds```](<13_Function_reference_addSeconds.md>)
14. [Function reference - ```addToTime```](<14_Function_reference_addToTime.md>)
15. [Function reference - ```and```](<15_Function_reference_and.md>)
16. [Function reference - ```array```](<16_Function_reference_array.md>)
17. [Function reference - base64](<17_Function_reference_base64.md>)
18. [Function reference - base64ToBinary](<18_Function_reference_base64ToBinary.md>)
19. [Function reference - base64ToString](<19_Function_reference_base64ToString.md>)
20. [Function reference - ```binary```](<20_Function_reference_binary.md>)
21. [Function reference - ```bool```](<21_Function_reference_bool.md>)
22. [Function reference - ```coalesce```](<22_Function_reference_coalesce.md>)
23. [Function reference - ```concat```](<23_Function_reference_concat.md>)
24. [Function reference - ```contains```](<24_Function_reference_contains.md>)
25. [Function reference - ```convertFromUtc```](<25_Function_reference_convertFromUtc.md>)
26. [Function reference - ```convertTimeZone```](<26_Function_reference_convertTimeZone.md>)
27. [Function reference - ```convertToUtc```](<27_Function_reference_convertToUtc.md>)
28. [Function reference - ```createArray```](<28_Function_reference_createArray.md>)
29. [Function reference - ```dataUri```](<29_Function_reference_dataUri.md>)
30. [Function reference - ```dataUriToBinary```](<30_Function_reference_dataUriToBinary.md>)
31. [Function reference - ```dataUriToString```](<31_Function_reference_dataUriToString.md>)
32. [Function reference - ```dayOfMonth```](<32_Function_reference_dayOfMonth.md>)
33. [Function reference - ```dayOfWeek```](<33_Function_reference_dayOfWeek.md>)
34. [Function reference - ```dayOfYear```](<34_Function_reference_dayOfYear.md>)
35. [Function reference - decodeBase64](<35_Function_reference_decodeBase64.md>)
36. [Function reference - ```decodeDataUri```](<36_Function_reference_decodeDataUri.md>)
37. [Function reference - ```decodeUriComponent```](<37_Function_reference_decodeUriCompon.md>)
38. [Function reference - ```div```](<38_Function_reference_div.md>)
39. [Function reference - ```encodeUriComponent```](<39_Function_reference_encodeUriCompon.md>)
40. [Function reference - ```empty```](<40_Function_reference_empty.md>)
41. [Function reference - ```endsWith```](<41_Function_reference_endsWith.md>)
42. [Function reference - ```equals```](<42_Function_reference_equals.md>)
43. [Function reference - ```first```](<43_Function_reference_first.md>)
44. [Function reference - ```float```](<44_Function_reference_float.md>)
45. [Function reference - ```formatDateTime```](<45_Function_reference_formatDateTime.md>)
46. [Function reference - ```getFutureTime```](<46_Function_reference_getFutureTime.md>)
47. [Function reference - ```getPastTime```](<47_Function_reference_getPastTime.md>)
48. [Function reference - ```greater```](<48_Function_reference_greater.md>)
49. [Function reference - ```greaterOrEquals```](<49_Function_reference_greaterOrEquals.md>)
50. [Function reference - ```guid```](<50_Function_reference_guid.md>)
51. [Function reference - ```if```](<51_Function_reference_if.md>)
52. [Function reference - ```indexOf```](<52_Function_reference_indexOf.md>)
53. [Function reference - ```int```](<53_Function_reference_int.md>)
54. [Function reference - ```json```](<54_Function_reference_json.md>)
55. [Function reference - ```intersection```](<55_Function_reference_intersection.md>)
56. [Function reference - ```join```](<56_Function_reference_join.md>)
57. [Function reference - ```last```](<57_Function_reference_last.md>)
58. [Function reference - ```lastIndexOf```](<58_Function_reference_lastIndexOf.md>)
59. [Function reference - ```length```](<59_Function_reference_length.md>)
60. [Function reference - ```less```](<60_Function_reference_less.md>)
61. [Function reference - ```lessOrEquals```](<61_Function_reference_lessOrEquals.md>)
62. [Function reference - ```max```](<62_Function_reference_max.md>)
63. [Function reference - ```min```](<63_Function_reference_min.md>)
64. [Function reference - ```mod```](<64_Function_reference_mod.md>)
65. [Function reference - ```mul```](<65_Function_reference_mul.md>)
66. [Function reference - ```not```](<66_Function_reference_not.md>)
67. [Function reference - ```or```](<67_Function_reference_or.md>)
68. [Function reference - ```rand```](<68_Function_reference_rand.md>)
69. [Function reference - ```range```](<69_Function_reference_range.md>)
70. [Function reference - ```replace```](<70_Function_reference_replace.md>)
71. [Function reference - ```skip```](<71_Function_reference_skip.md>)
72. [Function reference - ```split```](<72_Function_reference_split.md>)
73. [Function reference - ```startOfDay```](<73_Function_reference_startOfDay.md>)
74. [Function reference - ```startOfHour```](<74_Function_reference_startOfHour.md>)
75. [Function reference - ```startOfMonth```](<75_Function_reference_startOfMonth.md>)
76. [Function reference - ```startsWith```](<76_Function_reference_startsWith.md>)
77. [Function reference - ```string```](<77_Function_reference_string.md>)
78. [Function reference - ```sub```](<78_Function_reference_sub.md>)
79. [Function reference - ```substring```](<79_Function_reference_substring.md>)
80. [Function reference - ```subtractFromTime```](<80_Function_reference_subtractFromTim.md>)
81. [Function reference - ```take```](<81_Function_reference_take.md>)
82. [Function reference - ```ticks```](<82_Function_reference_ticks.md>)
83. [Function reference - ```toLower```](<83_Function_reference_toLower.md>)
84. [Function reference - ```toUpper```](<84_Function_reference_toUpper.md>)
85. [Function reference - ```trim```](<85_Function_reference_trim.md>)
86. [Function reference - ```union```](<86_Function_reference_union.md>)
87. [Function reference - ```uriComponent```](<87_Function_reference_uriComponent.md>)
88. [Function reference - ```uriComponentToBinary```](<88_Function_reference_uriComponentToB.md>)
89. [Function reference - ```uriComponentToString```](<89_Function_reference_uriComponentToS.md>)
90. [Function reference - ```utcNow```](<90_Function_reference_utcNow.md>)
91. [Function reference - ```xml```](<91_Function_reference_xml.md>)
92. [Function reference - ```xpath```](<92_Function_reference_xpath.md>)
93. [Related content](<93_Related_content.md>)
