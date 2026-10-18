---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/tableau/05_Best_practices_and_troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/tableau"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Tableau and Azure Databricks - Best practices and troubleshooting

[← Publish and refresh a workbook on Tableau Cloud from Tableau Desktop](<04_Publish_and_refresh_a_workbook_on.md>) · [Additional resources →](<06_Additional_resources.md>) · section 5/6 of [Connect Tableau and Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to use Partner Connect to connect from Azure Databricks to Tableau Desktop and how to connect from Tableau Desktop or Tableau Cloud to Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/tableau](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/tableau); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The two fundamental actions to optimize Tableau queries are:

- Reduce the number of records being queried and visualized in a single chart or dashboard.
- Reduce the number of queries being sent by Tableau in a single chart or dashboard.

Deciding which to try first depends on your dashboard. If you have a number of different charts for individual users all in the same dashboard, it's likely that Tableau is sending too many queries to Azure Databricks. If you only have a couple of charts but they take a long time to load, there are probably too many records being returned by Azure Databricks to load effectively.

Tableau performance recording, available on both Tableau Desktop and Tableau Server, can help you identify performance bottlenecks by identifying processes that cause latency when you run a particular workflow or dashboard.

### Enable performance recording to debug any Tableau issue

For instance, if query execution is the problem, you know it has to do with the data engine process or the data source that you are querying. If the visual layout is performing slowly, you know that it is the VizQL.

If the performance recording says that the latency is in the executing query, it is likely that too much time is taken by Azure Databricks to return the results or by the ODBC/Connector overlay processing the data into SQL for VizQL. When this occurs, you should analyze what you are returning and attempt to change the analytical pattern to have a dashboard per group, segment, or article instead of trying to cram everything into one dashboard and relying on Quick Filters.

If the poor performance is caused by sorting or visual layout, the problem may be the number of marks the dashboard is trying to return. Azure Databricks can return one million records quickly, but Tableau may not be able to compute the layout and sort the results. If this is a problem, aggregate the query and drill into the lower levels. You can also try a bigger machine since Tableau is only constrained by physical resources on the machine on which it is running.

For an in-depth tutorial on the performance recorder, see [Create a Performance Recording](https://help.tableau.com/current/server-linux/en-us/perf_record_create_server.htm).

### Performance on Tableau Server versus Tableau Desktop

In general, a workflow that runs on Tableau Desktop is no faster on Tableau Server. A dashboard that doesn't execute on Tableau Desktop will not execute on Tableau Server.

Using Desktop is a much better troubleshooting technique because Tableau Server has more processes to consider when you troubleshoot. If things work in Tableau Desktop but not in Tableau Server, then you can safely narrow the issue down to the processes in Tableau Server that aren't in Tableau Desktop.

### Configuration

By default, the parameters from the connection URL override those in the
Simba ODBC DSN. There are two ways you can customize the ODBC configurations
from Tableau:

- `.tds` file for a single data source:

  1. Follow the instructions in [Save Data Sources](https://help.tableau.com/current/pro/desktop/en-us/export_connection.htm) to export the `.tds` file for the data source.
  2. Find the property line `odbc-connect-string-extras=''` in the `.tds` file and set the parameters. For example, to enable `AutoReconnect` and `UseNativeQuery`, you can change the line to `odbc-connect-string-extras='AutoReconnect=1,UseNativeQuery=1'`.
  3. Reload the `.tds` file by reconnecting the connection.

  The compute resource is optimized to use less heap memory for collecting large results, so it can serve more rows per fetch block than Simba ODBC's default. Append `RowsFetchedPerBlock=100000'` to the value of the `odbc-connect-string-extras` property.
- `.tdc` file for all data sources:

  1. If you have never created a `.tdc` file, add the following example file to the folder `Document/My Tableau Repository/Datasources`:

     [Download TableauTdcExample.tdc](https://learn.microsoft.com/en-us/azure/databricks/_static/examples/tableautdcexample.tdc)
  2. Add the file to all developers' Tableau Desktop installations, so that it works when the dashboards are shared.

### Optimize charts (worksheets)

There are a number of tactical chart optimizations that can help you improve the performance of your Tableau worksheets.

For filters that don't change often and are not meant to be interacted with, use context filters, which speed up execution time.
Another good rule of thumb is to use `if/else` statements instead of `case/when` statements in your queries.

Tableau can push down filters into data sources, which can improve query speeds. For more information about data source push down filters, see [Filtering Across Multiple Data Sources Using a Parameter](https://kb.tableau.com/articles/howto/filter-multiple-data-sources-using-parameter) and [Filter Data Across Multiple Data Sources](https://help.tableau.com/current/pro/desktop/en-us/filter_across_datasources.htm).

Try to avoid table calculations, as they scan the full dataset. For more information about table calculations, see [Transform Values with Table Calculations](https://help.tableau.com/current/pro/desktop/en-us/calculations_tablecalculations.htm).

### Optimize dashboards

The following are some tips and troubleshooting exercises you can apply to improve your Tableau dashboard performance.

With Tableau dashboards connected to Azure Databricks, quick filters on individual dashboards that serve a number of different users, functions, or segments can be a common source of issues. You can attach quick filters to all of the charts on the dashboard. One quick filter on a dashboard with five charts causes a minimum of 10 queries to be sent to Azure Databricks. This can grow to greater numbers when more filters are added, and it can cause performance problems because Spark is not built to handle many concurrent queries starting at the same exact moment. This becomes more problematic when the Azure Databricks cluster or SQL warehouse that you are using is not large enough to handle the high volume of queries.

As a first step, we recommend that you use Tableau performance recording to troubleshoot what might be causing the issue.

If the poor performance is caused by *sorting* or *visual layout*, the problem could be the number of marks the dashboard is trying to return. Azure Databricks can return one million records quickly, but Tableau may not be able to compute the layout and sort the results. If this is a problem, aggregate the query and drill into the lower levels. You can also try a bigger machine, as Tableau is constrained only by the physical resources on the machine on which it is running.

For information about drilling down in Tableau, see [Drill down into the details](https://help.tableau.com/current/guides/get-started-tutorial/en-us/get-started-tutorial-drilldown.htm).

If you see many granular marks, this is often a poor analytical pattern because it doesn't provide insight. Drilling down from higher levels of aggregation makes more sense and reduces the number of records that must be processed and visualized.

#### Use actions to optimize dashboards

Use Tableau \_actions to click a mark (for example, a state on a map) and be sent to another dashboard that filters based on the state you click. Using \_actions reduces the need for multiple filters on one dashboard and the number of records that must be generated. (You are setting an action to **not** generate records until it gets a predicate to filter on.

For more information, see [Actions](https://help.tableau.com/current/pro/desktop/en-us/actions.htm) and [6 Tips to Make Your Dashboards More Performant](https://www.tableau.com/about/blog/2016/1/5-tips-make-your-dashboards-more-performant-48574).

### Caching

Caching data is a good way to improve the performance of worksheets or dashboards.

#### Caching in Tableau

Tableau has four layers of caching before it goes back to the data, whether that data is in a live connection or an extract:

- **Tiles**: If someone loads the same dashboard and nothing changes, Tableau tries to reuse the same tiles for the charts. This is similar to Google Maps tiles.
- **Model**: If the tiles cache can't be used, the model cache of mathematical calculations is used to generate visualizations. Tableau Server attempts to use the same models.
- **Abstract**: Aggregate results of queries are stored as well. This is the third “defense” level. If a query returns Sum(Sales), Count(orders), Sum(Cost), in a previous query and a future query wants just Sum(Sales), then Tableau grabs that result and uses it.
- **Native Cache**: If the query is the same as another one, Tableau uses the same results. This is the last level of caching. If this fails, Tableau goes to the data.

#### Caching frequency in Tableau

Tableau has administrative settings for caching more or less frequently. If the server is set to **Refresh Less Often**, Tableau keeps data in the cache for up to 12 hours. If the server is set to **Refresh More Often**, Tableau returns to the data on every page refresh.

Customers who use the same dashboard repeatedly, for example, *“Monday morning pipeline reports”*, should be on a server set to Refresh Less Often so that the dashboards all use the same cache.

#### Cache warming in Tableau

In Tableau, you can warm the cache by setting up a subscription for the dashboard to send before you want the dashboard viewed. (The dashboard must be rendered to generate the subscription email image.) See
[Warming the Tableau Server Cache Using Subscriptions](https://kb.tableau.com/articles/HowTo/warming-the-tableau-server-cache-using-subscriptions).

### Tableau Desktop: Error `The drivers... are not properly installed`

**Issue**: When you try to connect Tableau Desktop to Databricks, Tableau displays an error message in the connection dialog with a link to the driver download page, where you can find driver links and installation instructions.

**Cause**: Your installation of Tableau Desktop is not running a supported driver.

**Resolution**: Download the [Databricks ODBC driver](https://databricks.com/spark/odbc-drivers-download) version 2.6.15 or above.

**See also**: [Error “The drivers… are not properly installed”](https://kb.tableau.com/articles/issue/error-the-drivers-are-not-properly-installed) on the Tableau website.

### Primary / foreign key constraints

To propagate primary key (PK) and foreign key (FK) constraints from Azure Databricks to Tableau, you must understand the capabilities and limitations of both platforms regarding constraints.

#### Understanding Azure Databricks constraints

Azure Databricks supports primary and foreign key constraints starting from Databricks Runtime 15.2. These constraints are informational and not enforced by default, meaning they do not prevent data integrity violations but can be used to optimize queries and provide metadata about data relationships. See [Declare primary key, foreign key, and unique constraints](<../../21_Tables/constraints.md#pk-fk>).

#### Understanding Tableau uses constraints to create table relationships

Tableau does not directly enforce primary and foreign key constraints. Instead, Tableau uses relationships to model data connections. To work with constraints in Tableau, you must understand that Tableau's data model offers two levels of modeling: a logical layer and a physical layer. See [Tableau Data Model](https://help.tableau.com/current/pro/desktop/en-us/datasource_datamodel.htm). The implications of this two-level data model on Azure Databricks constraints being recognized as relationships in Tableau are discussed below.

#### Connecting Azure Databricks to Tableau

When you connect Azure Databricks to Tableau, Tableau attempts to create relationships at the physical layer between tables based on existing key constraints and matching fields. Tableau automatically attempts to detect and create relationships at the physical layer based on primary and foreign key constraints defined in Azure Databricks. If no key constraints are defined, Tableau uses matching column names to auto-generate joins. At the logical layer, only single-column name matches are used to determine a relationship. At the physical layer, this column name matching detects both simple (single-column) and composite (multi-column) key relationships.

If Tableau cannot determine the matching fields, you must manually specify the join relationship between the two tables at the physical layer by supplying the columns, condition, and type of constraint. To shift from the logical layer in the UI to the physical layer, double-click the table at the logical layer.
