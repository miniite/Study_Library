---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_send_slack_message_sql_udf"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-send-slack-message-sql-udf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Send Slack message

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-send-slack-message-sql-udf)

<!-- explainer:start -->
> **From Microsoft Learn** - Build a SQL UDF user-defined operator for Lakeflow Designer that posts messages to Slack channels through a Unity Catalog HTTP connection.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-send-slack-message-sql-udf](https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-send-slack-message-sql-udf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this tutorial, you create a SQL UDF operator for Lakeflow Designer that posts messages to Slack channels. SQL UDFs are the right choice when a function needs to call external APIs over HTTP. For a broader overview, see [User-defined operators in Lakeflow Designer](<user_operators/_index.md>).

## Overview

This operator sends messages to Slack using:

- **SQL UDF**: Written in SQL rather than Python.
- **Unity Catalog HTTP connection**: Securely manages Slack API credentials.
- **Preview mode support**: Prevents actual Slack API calls during workflow preview.
- **Expression parameters**: Allows dynamic message content from DataFrame columns.

### Why use a SQL UDF

For operators that need to call external APIs (like Slack, REST endpoints, webhooks), you must use SQL UDFs. Python UDFs and UDTFs cannot make HTTP requests. SQL UDFs have access to the `http_request()` function which works with Unity Catalog connections.

## Step 1: Set up the Unity Catalog HTTP connection

Before creating the UDF, you need to set up a Unity Catalog HTTP connection to securely store your Slack API credentials. Replace `<xoxb-your-slack-bot-token>` with your actual Slack Bot Token. You can get this from your Slack app settings. You can use this same connection across multiple UDFs. To learn more, see [Connect to external HTTP services](<../06_Data_guides/http/_index.md>).

```sql
CREATE CONNECTION my_slack_connection TYPE HTTP OPTIONS (
  host 'https://slack.com',
  port '443',
  base_path '/api/',
  bearer_token '<xoxb-your-slack-bot-token>'
);
```

## Step 2: Create the operator YAML

Now, create the YAML for the operator. For details about the schema, see [User-defined operator YAML reference](<operators_yaml_ref/_index.md>).

The YAML for this operator includes:

- **Expression parameter** (`msg`): Allows dynamic message content from dataframe columns.
- **String parameter** (`channel`): Static channel name/ID.
- **Preview mode** (`is_preview`): A config property with `format: is_preview` that enables preview mode to prevent actual API calls during testing.

```yaml
schema: user-defined-operator-v0.1.0
type: uc-udf
name: Send Slack Message
id: send_msg
version: '1.0.0'
description: Send Slack Message to a Channel
config:
  type: object
  properties:
    msg:
      type: string
      format: expression
      title: Message
      examples:
        - 'Select message column or expression'
      x-ui:
        widget: expression
        port: input_data
    channel:
      type: string
      title: Channel
    is_preview:
      type: boolean
      format: is_preview
      default: false
  required:
    - msg
    - channel
  additionalProperties: false
ports:
  input:
    - name: input_data
      title: Input Data
  output:
    - name: output
      title: Send Response Data
```

This includes:

| Config Key | Widget | Purpose |
| --- | --- | --- |
| `msg` | `expression` | Dynamic message content from input data. |
| `channel` | `input` | Slack channel to send to (e.g., `#alerts`). |
| `is_preview` | n/a | A Boolean config property with `format: is_preview` that allows the operator to behave differently during a preview (in this case, avoid actually creating a Slack message). |

## Step 3: Create the Unity Catalog function

When creating SQL UDFs, there are a few things that are uncommon compared to most SQL queries:

- Use the `RETURN` syntax instead of `AS $$`.
- Embed the YAML configuration in a SQL comment block (`/* ... */`).
- Can use the `http_request` function for API calls.

The example creates the function in `main.example_output`. Create the schema first if it doesn't exist:

```sql
CREATE SCHEMA IF NOT EXISTS main.example_output
```

```sql
CREATE OR REPLACE FUNCTION main.example_output.send_slack_msg(
    msg STRING,
    channel STRING,
    is_preview BOOLEAN
)
RETURNS STRING
RETURN (/*
    schema: user-defined-operator-v0.1.0
    type: uc-udf
    name: Send Slack Message
    id: send_msg
    version: "1.0.0"
    description: Send Slack Message to a Channel
    config:
      type: object
      properties:
        msg:
          type: string
          format: expression
          title: Message
          examples:
            - "Select message column or expression"
          x-ui:
            widget: expression
            port: input_data
        channel:
          type: string
          title: Channel
        is_preview:
          type: boolean
          format: is_preview
          default: false
      required:
        - msg
        - channel
      additionalProperties: false
    ports:
      input:
        - name: input_data
          title: Input Data
      output:
        - name: output
          title: Send Response Data
    */
  CASE
    WHEN NOT is_preview THEN
      http_request(
        conn => 'my_slack_connection',
        method => 'POST',
        path => 'chat.postMessage',
        json => to_json(named_struct('channel', channel, 'text', msg)),
        headers => map('Content-Type', 'application/json;charset=utf-8')
      ).text
    ELSE 'Preview mode - no message sent to ' || channel
  END
);
```

This SQL function includes the following features:

| Feature | Purpose |
| --- | --- |
| `http_request()` | Makes HTTP calls to external APIs. |
| `conn => 'my_slack_connection'` | References the UC connection for authentication. |
| `to_json()` and `named_struct()` | Constructs the JSON payload for the Slack API. |
| YAML comment block | Used by Lakeflow Designer to create the operator. |
| `CASE WHEN` | Implements preview mode logic. |

## Step 4: Test the function

Next, test the function to make sure it works before registering it as an operator.

Test in preview mode first so no message is sent. It returns `Preview mode - no message sent to #test-channel`.

```sql
SELECT main.example_output.send_slack_msg(
  msg => 'Hello from Lakeflow Designer!',
  channel => '#test-channel',
  is_preview => true
) AS result;
```

Test with a real API call to send a message to Slack. Use this with caution: it posts to the channel and returns the Slack API response JSON.

```sql
SELECT main.example_output.send_slack_msg(
  msg => 'Hello from Lakeflow Designer!',
  channel => '#test-channel',
  is_preview => false
) AS result;
```

## Step 5: Register the operator

Add the operator to your `.user_defined_operators.yaml` file:

```yaml
operators:
  - catalog: main
    schema: example_output
    functionName: send_slack_msg
```

Note

If you define this file in your user folder, it only appears for you. For more information, see [Make your operator discoverable](<user_operators/_index.md>).

## Step 6: Set up permissions

For SQL UDFs that use Unity Catalog connections, users need an additional permission:

```sql
GRANT USE SCHEMA ON SCHEMA main.example_output TO `<user>`;
GRANT EXECUTE ON FUNCTION main.example_output.send_slack_msg TO `<user>`;
GRANT USE CONNECTION ON CONNECTION my_slack_connection TO `<user>`;
```

Important

Without the `USE CONNECTION` permission, users won't be able to make API calls even if they can execute the function.

## Use the operator in Lakeflow Designer

After it's registered, the operator appears in Lakeflow Designer with:

- An input port to connect your data source.
- An expression picker to select which column contains the message content.
- A text input for the Slack channel.

Users can send notifications based on their data. For example, alerting when certain thresholds are exceeded.

## Common use cases

- **Alerts**: Send notifications when data quality issues are detected.
- **Notifications**: Notify teams when workflows complete.
- **Webhooks**: Call external APIs to trigger downstream processes.
- **Logging**: Send audit messages to external systems.

## Best practices for building API-calling operators

1. **Always use preview mode**: Add an `is_preview` config property with `format: is_preview` to prevent accidental API calls.
2. **Use Unity Catalog connections**: Never hardcode credentials in your UDF. Unity Catalog connections are only available in SQL UDFs.
3. **Handle errors gracefully**: API calls can fail; consider what to return on error.
4. **Test thoroughly**: Use preview mode during development.
5. **Document the connection setup**: Users need to know what connection to create.
