---
id: "TOOLS/Databricks/MS_Learn/23_Developers/queries"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/queries"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query interruptions with Databricks Connect

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/queries)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about how to handle asynchronous queries and interruptions with Databricks Connect.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/queries](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/queries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This article covers Databricks Connect for Databricks Runtime 14.0 and above.

This article describes how to handle asynchronous queries and interruptions with Databricks Connect. Databricks Connect enables you to connect popular IDEs, notebook servers, and custom applications to Azure Databricks clusters. See [Databricks Connect](<databricks_connect_fba110.md>).

## Query execution interruptions

For Databricks Connect for Databricks Runtime 14.0 and above, query execution is more resilient to network and other interrupts when executing long running queries. When the client program receives an interruption or the process is paused (up to 5 minutes) by the operating system, such as when the laptop lid is shut, the client reconnects to the running query. This also allows queries to run for longer times (previously only 1 hour).

Databricks Connect now also comes with the ability to interrupt running queries, if desired, such as for cost saving.

### Python

The following Python program interrupts a long running query by using the `interruptTag()` API.

```python
from databricks.connect import DatabricksSession
from time import sleep
import threading

session = DatabricksSession.builder.getOrCreate()

def thread_fn():
  sleep(5)
  session.interruptTag("interrupt-me")

# All subsequent DataFrame queries that use session will have this tag.
session.addTag("interrupt-me")

t = threading.Thread(target=thread_fn).start()

df = <a long running DataFrame query>
df.show()

t.join()
```

### Scala

```scala
import com.databricks.connect.DatabricksSession

object InterruptTagExample {
  def main(args: Array[String]): Unit = {

    val session = DatabricksSession.builder.getOrCreate()

    val t = new Thread {
      override def run {
        Thread.sleep(5000)
        session.interruptTag("interrupt-me")
      }
    }

    // All subsequent DataFrame queries that use session will have this tag.
    session.addTag("interrupt-me")

    t.start()

    val df = <a long running DataFrame query>
    df.show()

    t.join()
  }
}
```

## Long-lived sessions

Note

Long-lived sessions are supported in Databricks Connect version 16.4 and above on
serverless compute.

When you use Databricks Connect with serverless compute, after the default idle timeout a
best effort is made to preserve your session. When you reconnect, Databricks attempts to
automatically restore your session, including configurations, temporary views, UDFs,
temporary variables, and uploaded files.

This is useful for sessions with commands that need state to survive periods of inactivity,
such as setting configurations, registering UDFs, creating temporary views, or uploading
files. Without this, an idle timeout would require you to re-run all of those setup
commands before resuming work.

### Limitations

- Long-lived sessions are only supported on serverless compute. They are not supported on
  standard or dedicated compute.
- Session recovery after idle timeout is best-effort and not guaranteed. If your
  session cannot be restored, a new session is started.
- Sessions that accumulate a large amount of state may exceed the size limit, after which
  state is no longer preserved. Reconnecting after this threshold starts a new session.
- Preserved state expires after two days of inactivity. If your session is idle longer
  than this, reconnecting starts a new session.
- Streaming query state and SQL scripts that use `EXECUTE IMMEDIATE` are not preserved
  across reconnects.
