---
id: "TOOLS/Databricks/MS_Learn/11_Genie/conversation_api/07_Create_or_select_a_Genie_Agent_Val"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/conversation-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use the Genie Agents API - Create or select a Genie Agent - Validation rules for serialized\_space

[← Create or select a Genie Agent - Understanding the serialized\_space field](<06_Create_or_select_a_Genie_Agent_Und.md>) · [Genie API reference →](<08_Genie_API_reference.md>) · section 7/9 of [Use the Genie Agents API](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Use the Genie API to integrate Genie Agents into apps and deploy agents across workspaces, with links to the Agent mode and Conversation API references.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/conversation-api](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/conversation-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `serialized_space` JSON must conform to the following validation rules. JSON that is not valid is rejected during agent creation or update.

#### Version

- **Version field**: Required. Use `2` for new agents. The version number exists for backwards compatibility.

#### ID format

All ID fields must be **32-character lowercase hexadecimal strings** (UUID format without hyphens).

- **Valid**: `a1b2c3d4e5f60000000000000000000a`
- **Not valid**: `a1b2c3d4e5f6` (too short), `A1B2C3D4E5F60000000000000000000A` (uppercase), `a1b2c3d4-e5f6-0000-0000-00000000000a` (contains hyphens)

IDs are required for:

- `config.sample_questions[].id`
- `instructions.text_instructions[].id`
- `instructions.example_question_sqls[].id`
- `instructions.join_specs[].id`
- `instructions.sql_snippets.filters[].id`
- `instructions.sql_snippets.expressions[].id`
- `instructions.sql_snippets.measures[].id`
- `benchmarks.questions[].id` (if benchmarks are included)

You can use the following command to generate a valid ID:

```bash
python3 -c "import random,datetime;t=int((datetime.datetime.now()-datetime.datetime(1582,10,15)).total_seconds()*1e7);print(f'{(t&0xFFFFFFFFFFFF0000)|(1<<12)|((t&0xFFFF)>>4):016x}{random.getrandbits(62)|0x8000000000000000:016x}')"
```

This generates a time-ordered UUID. IDs generated in sequence sort alphabetically in the order they were created, which satisfies the [sorting requirements](#sorting-requirements) automatically.

#### Sorting requirements

Collections containing IDs or identifiers must be pre-sorted. The system validates that arrays are already sorted and rejects unsorted input.

| Collection | Sort key |
| --- | --- |
| `data_sources.tables` | `identifier` (alphabetically) |
| `data_sources.metric_views` | `identifier` (alphabetically) |
| `data_sources.tables[].column_configs` | `column_name` (alphabetically) |
| `data_sources.metric_views[].column_configs` | `column_name` (alphabetically) |
| `config.sample_questions` | `id` (alphabetically) |
| `instructions.text_instructions` | `id` (alphabetically) |
| `instructions.example_question_sqls` | `id` (alphabetically) |
| `instructions.sql_functions` | `(id, identifier)` tuple (alphabetically) |
| `instructions.join_specs` | `id` (alphabetically) |
| `instructions.sql_snippets.filters` | `id` (alphabetically) |
| `instructions.sql_snippets.expressions` | `id` (alphabetically) |
| `instructions.sql_snippets.measures` | `id` (alphabetically) |
| `benchmarks.questions` | `id` (alphabetically) |

#### Uniqueness constraints

- **Question IDs**: All IDs in `config.sample_questions` and `benchmarks.questions` must be unique across both collections.
- **Instruction IDs**: All IDs across `text_instructions`, `example_question_sqls`, `sql_functions`, `join_specs`, and all `sql_snippets` types must be unique.
- **Column configs**: The combination of `(table_identifier, column_name)` must be unique within the agent.

#### Size and length limits

- **String length**: Individual string elements are limited to 25,000 characters.
- **Array size**: Repeated fields are limited to 10,000 items.
- **Text instructions**: At most 1 text instruction is allowed per agent.
- **Tables and metric views**: Subject to workspace-specific limits.
- **SQL content**: Query text in `sql` and `join_specs.sql` fields is subject to length limits.

#### Join specs format

The `sql` field in each join spec must contain **exactly two elements**:

1. The join condition, using backtick-quoted alias references:

   ```text
   "`orders`.`customer_id` = `customers`.`customer_id`"
   ```
2. A relationship type annotation in the following format:

   ```text
   "--rt=FROM_RELATIONSHIP_TYPE_<CARDINALITY>--"
   ```

   Valid cardinality values:

   - `FROM_RELATIONSHIP_TYPE_MANY_TO_ONE`
   - `FROM_RELATIONSHIP_TYPE_ONE_TO_MANY`
   - `FROM_RELATIONSHIP_TYPE_ONE_TO_ONE`
   - `FROM_RELATIONSHIP_TYPE_MANY_TO_MANY`

Omitting the relationship type annotation causes the API to reject the request with a parsing error. For multi-column joins, create a separate join spec for each relationship.

#### Other requirements

- **Table identifiers**: Must use three-level namespace format (`catalog.schema.table`).
- **Benchmark answers**: Each benchmark question must have exactly one answer with format set to SQL.
- **SQL snippets**: Filter, expression, and measure SQL fields must not be empty.
