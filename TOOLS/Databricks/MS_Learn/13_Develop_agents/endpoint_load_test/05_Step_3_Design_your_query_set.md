---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/endpoint_load_test/05_Step_3_Design_your_query_set"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a load test for AI Search endpoints - Step 3. Design your query set

[← Breaking point exploration (binary search mode)](<04_Breaking_point_exploration_binary.md>) · [Step 5. Run the load test →](<06_Step_5_Run_the_load_test.md>) · section 5/11 of [Configure a load test for AI Search endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/11)** - Load test a Databricks AI Search endpoint to measure latency, throughput, and error rates, find its maximum sustainable QPS, and size it for production.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test](https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When possible, the query set should reflect the expected production traffic as closely as possible. Specifically, you should try to match the expected distribution of queries in terms of content, complexity, and diversity.

- Use realistic queries. Don't use random text such as "test query 1234".
- Match the expected production traffic distribution. If you expect 80% common queries, 15% medium-frequency queries, and 5% infrequent queries, your query set should reflect that distribution.
- Match the type of query you expect to see in production. For example, if you expect production queries to use [hybrid search](<../ai_search/_index.md>) or [filters](<../query_ai_search/_index.md>), you should also use those in your query set.

  Example query using filters:

  ```json
  {
    "query_text": "wireless headphones",
    "num_results": 10,
    "filters": { "brand": "Sony", "noise_canceling": true }
  }
  ```

  Example query using hybrid search:

  ```json
  {
    "query_text": "best noise canceling headphones for travel",
    "query_type": "hybrid",
    "num_results": 10
  }
  ```

### Query diversity and caching

AI Search endpoints cache several types of query results to improve performance. This caching can affect load test results. For this reason, it's important to pay attention to the diversity of the query set. For example, if you repeatedly send the same set of queries, you're testing the cache, not the actual search performance.

| Use: | When: | Example |
| --- | --- | --- |
| Identical or few queries | - Your production traffic has high query repetition (for example, "popular products") - You're testing cache effectiveness specifically - Your application benefits from caching (for example, dashboards with fixed queries) - You want to measure best-case cached performance | A product recommendation widget that shows "trending items" - the same query runs thousands of times per hour. |
| Diverse queries | - Your production traffic has unique user queries (for example, search engines or chatbots) - You want to measure worst-case uncached performance - You want to test index scan performance, not cache performance - Queries have high cardinality (millions of possible variations) | An e-commerce search where every user types different product searches. |

For additional recommendations, see [Summary of best practices](#best-practices).

### Options for creating a query set

The code tabs show three options for creating a diverse query set. There is no one-size-fits-all. Pick the one that works the best for you.

- (Recommended) Random sampling from the index input table. This is a good general starting point.
- Sampling from production logs. This is a good start if you have production logs. Keep in mind that queries typically change over time, so refresh the test set regularly to keep it up to date.
- Generating synthetic queries. This is useful if you don't have production logs or if you are using complex filters.

#### Random sampling from input table

The following code samples random queries from your index input table.

```python
import pandas as pd
import random

# Read the index input table
input_table = spark.table("catalog.schema.index_input_table").toPandas()

# Sample random rows
n_samples = 1000
if len(input_table) < n_samples:
    print(f"Warning: Only {len(input_table)} rows available, using all")
    sample_queries = input_table
else:
    sample_queries = input_table.sample(n=n_samples, random_state=42)

# Extract the text column (adjust column name as needed)
queries = sample_queries['text_column'].tolist()

# Create query payloads
query_payloads = [{"query_text": q, "num_results": 10} for q in queries]

# Save to input.json
pd.DataFrame(query_payloads).to_json("input.json", orient="records", lines=True)

print(f"Created {len(query_payloads)} diverse queries from index input table")
```

#### Sample from production logs

The following code samples proportionally from production queries.

```python
# Sample proportionally from production queries
production_queries = pd.read_csv("queries.csv")

# Take stratified sample maintaining frequency distribution
def create_test_set(df, n_queries=1000):
    # Group by frequency buckets
    df['frequency'] = df.groupby('query_text')['query_text'].transform('count')

    # Stratified sample
    high_freq = df[df['frequency'] > 100].sample(n=200)  # 20%
    med_freq = df[df['frequency'].between(10, 100)].sample(n=300)  # 30%
    low_freq = df[df['frequency'] < 10].sample(n=500)  # 50%

    return pd.concat([high_freq, med_freq, low_freq])

test_queries = create_test_set(production_queries)
test_queries.to_json("input.json", orient="records", lines=True)
```

#### Synthetic queries

If you don't have production logs yet, you can generate synthetic diverse queries.

```python
# Generate diverse queries programmatically
import random

# Define query templates and variations
templates = [
    "find {product} under ${price}",
    "best {product} for {use_case}",
    "{adjective} {product} recommendations",
    "compare {product1} and {product2}",
]

products = ["laptop", "headphones", "monitor", "keyboard", "mouse", "webcam", "speaker"]
prices = ["500", "1000", "1500", "2000"]
use_cases = ["gaming", "work", "travel", "home office", "students"]
adjectives = ["affordable", "premium", "budget", "professional", "portable"]

diverse_queries = []
for _ in range(1000):
    template = random.choice(templates)
    query = template.format(
        product=random.choice(products),
        product1=random.choice(products),
        product2=random.choice(products),
        price=random.choice(prices),
        use_case=random.choice(use_cases),
        adjective=random.choice(adjectives)
    )
    diverse_queries.append(query)

print(f"Generated {len(set(diverse_queries))} unique queries")
```

## Step 4. Test your payload

Before running the full load test, validate your payload:

1. In the Databricks workspace, navigate to your AI Search endpoint.
2. In the left sidebar, click **Serving**.
3. Select your endpoint.
4. Click **Use** → **Query**.
5. Paste your `input.json` content into the query box.
6. Verify the endpoint returns expected results.

This ensures your load test will measure realistic queries, not error responses.
