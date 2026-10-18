---
id: "TOOLS/Delta_Lake/01_Delta_Lake_Fundamentals/Getting_Started"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Installing and Running Delta Lake

**L4 Advanced** · [↑ Delta Lake Fundamentals](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** To use Delta Lake you add the Delta package and two Spark configs (extension + catalog) to a session, or just use the Docker image, Databricks, or delta-rs — then any `format("delta")` write creates Parquet files plus a `_delta_log`.

### 1. The big picture
Getting started is mostly about matching versions: a Delta release targets a specific Spark (and Scala) version, and Spark must be told to load Delta's SQL extension and catalog so `CREATE TABLE … USING DELTA`, `MERGE`, `OPTIMIZE` and time travel work. Once that is done, the first write demonstrates the whole model: data files plus a transaction log directory.

### 2. Core concepts and vocabulary
- **`io.delta:delta-spark_2.12:<ver>`** — the Maven package (Python: `delta-spark` on PyPI).
- **`DeltaSparkSessionExtension`** — adds Delta SQL syntax and optimizer rules.
- **`DeltaCatalog`** — replaces Spark's session catalog so Delta tables resolve correctly.
- **`configure_spark_with_delta_pip`** — helper that adds the right JARs for a PySpark session.
- **Docker image** — preinstalled Spark, Delta, Python, Jupyter, delta-rs; easiest reproducible setup.
- **`_delta_log`** — directory created beside the data on first write.

### 3. How it works, step by step
1. Install matching versions (e.g. `pip install pyspark==3.5.* delta-spark==3.2.*`).
2. Build a session with the extension and catalog configs.
3. Write a DataFrame with `format("delta")`.
4. Inspect the directory: Parquet part files and `_delta_log/00000000000000000000.json`.
5. Read it back with `spark.read.format("delta").load(path)` or by table name.

### 4. Worked example
```python
from pyspark.sql import SparkSession
from delta import configure_spark_with_delta_pip

builder = (SparkSession.builder.appName("hello-delta")
    .master("local[*]")
    .config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension")
    .config("spark.sql.catalog.spark_catalog",
            "org.apache.spark.sql.delta.catalog.DeltaCatalog"))
spark = configure_spark_with_delta_pip(builder).getOrCreate()

spark.range(0, 10).write.format("delta").mode("overwrite").save("/tmp/hello_delta")
spark.read.format("delta").load("/tmp/hello_delta").count()   # 10
```
Listing `/tmp/hello_delta` shows part files plus `_delta_log/…0.json` containing `protocol`, `metaData`, `add` and `commitInfo` actions. The shell equivalents are `pyspark --packages io.delta:delta-spark_2.12:<ver> --conf …` and `spark-shell` with the same flags.

### 5. Under the hood
Without the extension, `format("delta")` writes may still work via the data source, but SQL commands such as `OPTIMIZE`, `VACUUM`, `RESTORE` and `MERGE` fail to parse. Without the catalog, `saveAsTable` on a Delta table can misbehave. Delta uses Scala-version-specific artifacts, so a mismatch gives `NoSuchMethodError` or class-not-found at runtime rather than a clean message.

### 6. Performance and design implications
- Local mode is fine for learning; set `spark.sql.shuffle.partitions` low to avoid hundreds of tiny files.
- Keep the same Delta version across dev and prod, as protocol upgrades are one-way.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `spark.sql.extensions` | Loads Delta SQL | Every Delta session |
| `spark.sql.catalog.spark_catalog` | Delta-aware catalog | Every Delta session |
| `--packages io.delta:…` | Fetch JARs for shells | `pyspark`/`spark-shell` |
| `DESCRIBE DETAIL path` | Check format, files, protocol | After first write |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Docker image for repeatable labs | You need a particular Spark version |
| pip + `configure_spark_with_delta_pip` | Mixing with a Spark installed elsewhere |
| Databricks for zero setup | You want to learn open-source behaviour exactly |

### 9. Common mistakes
- Spark/Delta version mismatch → `NoSuchMethodError` → use the compatibility table.
- Forgetting the extension → `mismatched input 'OPTIMIZE'` parse errors → add both configs.
- Deleting only data files while experimenting → corrupt table → remove the whole directory.

### 10. 🎯 Interview kit
**30-second answer:** Add the Delta package and set the SQL extension and Delta catalog on the Spark session; writing with `format("delta")` creates Parquet files and a `_delta_log` that records each commit.
**Likely follow-ups:** *What is in the first log file?* → protocol, metaData, add actions, commitInfo. *Why must versions match?* → Delta is compiled against a Spark/Scala API.
**Signals interviewers look for:** you know the two configs and can explain the output directory.

### 11. Check yourself
- [ ] Start a local Delta-enabled session and create a table.
- [ ] Identify each action in the first commit file.
- [ ] Explain what breaks if the extension is missing.
<!-- explainer:end -->

## References

- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Installing Delta Lake › PySpark Shell
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Getting Started with Delta Lake › Running Delta Lake in the Spark Scala Shell
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Getting Started with Delta Lake › Conclusion
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Installing Delta Lake › Conclusion
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Installing Delta Lake › Bash\
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Installing Delta Lake › Setting Up Delta Lake with Apache Spark
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Building Native Applications with Delta Lake › Rust
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Installing Delta Lake › PySpark Declarative API
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Installing Delta Lake › Delta Lake Docker Image
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Getting Started with Delta Lake › Chapter 2. Getting Started with Delta Lake

