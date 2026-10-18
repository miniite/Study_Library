---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/key_info_extraction/03_Step_1_Configure_your_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/key-info-extraction"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Information Extraction (legacy) - Step 1: Configure your agent

[← Requirements](<02_Requirements.md>) · [Step 2: Improve your agent →](<04_Step_2_Improve_your_agent.md>) · section 3/8 of [Use Information Extraction (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Learn how to extract information from a large volume of unlabeled or labeled text documents using Information Extraction.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/key-info-extraction](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/key-info-extraction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Configure your agent:

1. In the **Name** field, enter a name for your agent.
2. Select the type of data you want to provide. You can choose either **Unlabeled dataset** or **Labeled dataset**.
3. Select the dataset to provide.

   ### Unlabeled dataset

   If you select **Unlabeled dataset**:

   1. In the **Dataset location** field, select the folder or table you want to use from your Unity Catalog volume. If you select a folder, the folder must contain documents in a [supported document format](#document-format).

      The following is an example volume:

      `/Volumes/main/info-extraction/bbc_articles/`
   2. If you're providing a table, select the column containing your text data from the dropdown. The table column must contain data in a [supported data format](#data-format).

      If you want to use PDFs, convert them to a Unity Catalog table first. See [Use PDFs in Information Extraction](#pdf).
   3. Information Extraction automatically infers and generates a sample JSON output containing data extracted from your dataset in the **Sample JSON output** field. You can accept the sample output, edit it, or replace it with an example of your desired JSON output. The agent returns extracted information using this format.

   ### Labeled dataset

   If you select **Labeled dataset**:

   1. In the **Ground truths dataset** field, select the Unity Catalog table containing your ground truth data.
   2. In the **Input column** field, select the column containing the text you want the agent to process. The data in this column must be in `str` format.
   3. In the **Ground truth response column** field, select the column containing the expected ideal responses. The data in this column must be a JSON string. Each row in this column must follow the same JSON format. Rows containing additional or missing keys are not acceptable.
   4. In the **Sample JSON output** field, Information Extraction automatically generates a sample JSON output using the first row of data from the ground truth response column. Verify this JSON output matches the expected format.
4. Verify that the **Sample JSON output** field matches your desired response format. Edit as needed.

   For example, the following sample JSON output might be used to extract information from a set of news articles:

   ```json
   {
     "title": "Economy Slides to Recession",
     "category": "Politics",
     "paragraphs": [
       {
         "summary": "GDP fell by 0.1% in the last three months of 2004.",
         "word_count": 38
       },
       {
         "summary": "Consumer spending had been depressed by one-off factors such as the unseasonably mild winter.",
         "word_count": 42
       }
     ],
     "tags": ["Recession", "Economy", "Consumer Spending"],
     "estimate_time_to_read_min": 1,
     "published_date": "2005-01-15",
     "needs_review": false
   }
   ```
5. Under **Model choice**, select the best model for your information extraction agent:

   - **Optimize for Scale** (default): Choose this option if you're processing large volumes of data or prefer a cost-effective agent. This model is designed for high throughput and faster turnaround time and is suitable for most information extraction tasks.
   - **Optimize for Complexity**: Choose this option if you need complex reasoning and prioritize accuracy over speed and cost. This model offers higher reasoning capabilities for longer documents (such as financial filings) and can handle more complex extractions (such as extracting 40+ schema fields).
6. Click **Create agent**.

### Supported document formats

The following table shows the supported document file types for your source documents if you provide a Unity Catalog volume.

| Code files | Document files | Log files |
| --- | --- | --- |
| - `.c` - `.cc` - `.cpp` - `.cs` - `.css` - `.cxx` - `.go` - `.h` - `.hpp` - `.htm` - `.html` - `.java` - `.js` - `.json` - `.jsonl` - `.jsx` - `.lua` - `.md` - `.php` - `.pl` - `.py` - `.rb` - `.sh` - `.swift` - `.tex` - `.ts` - `.tsx` | - `.md` - `.rst` - `.tex` - `.txt` - `.xml` - `.xsd` - `.xsl` | - `.diff` - `.err` - `.log` - `.out` - `.patch` |

### Supported data formats

Information Extraction supports the following data types and schemas for your source documents if you provide a Unity Catalog table. Information Extraction can also extract these data types from each document.

- `str`
- `int`
- `float`
- `boolean`
- `enum` (used for classification tasks where the agent should only select from predefined categories)
- Object
- Arrays

enum (suited for classification tasks where we want the agent to output only from a set of predefined categories)
object (in place of "custom nested fields")
array
