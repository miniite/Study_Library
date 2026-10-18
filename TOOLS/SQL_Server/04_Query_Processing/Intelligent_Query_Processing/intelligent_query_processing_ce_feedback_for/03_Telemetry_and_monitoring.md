---
id: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing/intelligent_query_processing_ce_feedback_for/03_Telemetry_and_monitoring"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-ce-feedback-for-expressions"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cardinality estimation (CE) feedback for expressions - Telemetry and monitoring

[← How it works](<02_How_it_works.md>) · [overview ↑](<_index.md>) · section 3/3 of [Cardinality estimation (CE) feedback for expressions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Describes the CE feedback for expressions feature in SQL Server 2025.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-ce-feedback-for-expressions](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-ce-feedback-for-expressions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

CE Feedback for Expressions activity can be monitored using the following tools:

- Extended events:
  - `adhoc_ce_feedback_query_level_telemetry`
  - `query_adhoc_ce_feedback_expression_hint`
  - `query_adhoc_ce_feedback_hint`

The CE Feedback extended events `query_ce_feedback_begin_analysis` and `query_ce_feedback_telemetry` can also be useful while tracking the activity of the feature.

- Fingerprint data is cached in a dedicated memory clerk named `AdHocCEFeedbackCache`. This cache can be accessed via the system catalog view `sys.dm_exec_ce_feedback_cache`.

- Showplan integration

  When a CE feedback for expressions hint is applied, the query plan includes a `CardinalityFeedback` attribute in the Showplan XML. This tag indicates that feedback was used to adjust the cardinality estimate for a specific subexpression.

<a id="caching-and-persistence"></a>

## Cache and persistence

Persisted feedback is stored in an internal Query Store table (`sys.plan_persist_ce_feedback_for_expressions`) and reloaded on startup. This ensures the system doesn't need to relearn feedback for fingerprints it has already encountered. The cache persistence mechanism is lossy in nature, meaning feedback is only persisted to disk periodically. The frequency of persistence isn't currently configurable.

If the SQL Server instance restarts or memory is cleared before the next persistence cycle, feedback generated since the last flush can be lost.

## Limitations

Persistence isn't currently available for Query Store on readable secondaries. CE feedback for expressions can apply feedback differently on a primary replica and on a secondary replica. However, the feedback isn't persisted on secondary replicas and only exists within the memory based cache in that scenario. If a failover event occurs, the feedback that had been learned on any of the readable secondaries is lost.

## Related content

- [Cardinality estimation (CE) feedback](<../../../03_Statistics_and_Cardinality/Cardinality_Estimator/intelligent_query_processing_cardinality_esti/_index.md>)
