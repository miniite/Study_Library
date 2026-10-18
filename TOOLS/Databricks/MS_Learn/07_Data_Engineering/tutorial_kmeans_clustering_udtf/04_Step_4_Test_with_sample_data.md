---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_kmeans_clustering_udtf/04_Step_4_Test_with_sample_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-kmeans-clustering-udtf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: K-means clustering - Step 4: Test with sample data

[← Step 3: Create the Unity Catalog function](<03_Step_3_Create_the_Unity_Catalog_fu.md>) · [overview ↑](<_index.md>) · section 4/4 of [Tutorial: K-means clustering](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Build a Python UDTF user-defined operator for Lakeflow Designer that runs k-means clustering with scikit-learn over an entire input dataset.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-kmeans-clustering-udtf](https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-kmeans-clustering-udtf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create sample customer data for testing:

```sql
CREATE OR REPLACE TEMP VIEW customers AS
SELECT * FROM VALUES
    ('C001', 25, 35000, 20),
    ('C002', 45, 85000, 80),
    ('C003', 35, 55000, 50),
    ('C004', 50, 95000, 90),
    ('C005', 23, 30000, 15),
    ('C006', 40, 75000, 70),
    ('C007', 60, 100000, 95),
    ('C008', 30, 45000, 40)
AS t(customer_id, age, annual_income, spending_score);
```

Test the K-Means UDTF with three clusters:

```sql
SELECT * FROM main.example_output.k_means(
    input_data => TABLE(SELECT * FROM customers) WITH SINGLE PARTITION,
    k => 3,
    id_column => 'customer_id',
    columns => array('age', 'annual_income', 'spending_score')
)
```

In this case, you want to join the clustering results back with original data to see cluster assignments:

```sql
SELECT
  c.*,
  k.cluster_id
FROM customers c
INNER JOIN main.example_output.k_means(
    input_data => TABLE(SELECT * FROM customers) WITH SINGLE PARTITION,
    k => 3,
    id_column => 'customer_id',
    columns => array('age', 'annual_income', 'spending_score')
) k
ON c.customer_id = k.id
ORDER BY k.cluster_id, c.customer_id
```

## Step 5: Register the operator

To use the operator in Lakeflow Designer, you must register it, by adding it to your `.user_defined_operators.yaml` file:

```yaml
operators:
  - catalog: main
    schema: example_output
    functionName: k_means
```

Note

If you define this file in your user folder, it only appears for you. For more information, see [Make your operator discoverable](<../user_operators/_index.md>).

## Step 6: Set up permissions

Grant access to users who need to use this operator:

```sql
GRANT USE SCHEMA ON SCHEMA main.example_output TO `<user>`;
GRANT EXECUTE ON FUNCTION main.example_output.k_means TO `<user>`;
```

## Use the operator in Lakeflow Designer

After it's registered, the operator appears in Lakeflow Designer with:

- An input port to connect your data source
- A dropdown to select which column uniquely identifies rows
- A multi-select to choose which columns to use as clustering features
- A number input for the desired number of clusters

Users can segment customers, products, or any other data into meaningful groups without writing code.

## Tips for building UDTFs

1. **Initialize state in `__init__`**: Set up empty lists/variables to accumulate data
2. **Accumulate in `eval`**: Don't process yet, just collect data
3. **Process in `terminate`**: This is where the real work happens
4. **Use `yield` to return rows**: Return results one at a time from `terminate`
5. **Handle edge cases**: What if there are fewer rows than clusters?
6. **Keep types explicit**: UDTF returns cannot reference input types
