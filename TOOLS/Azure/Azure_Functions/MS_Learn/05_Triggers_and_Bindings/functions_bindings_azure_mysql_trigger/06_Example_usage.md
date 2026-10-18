---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_azure_mysql_trigger/06_Example_usage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Database for MySQL trigger binding for Azure Functions - Example usage

[← Example usage](<05_Example_usage.md>) · [Annotations →](<07_Annotations.md>) · section 6/12 of [Azure Database for MySQL trigger binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/12)** - Learn how to use the Azure Database for MySQL trigger binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

<a id="example"></a>

More samples for the Azure Database for MySQL trigger are available in the [GitHub repository](https://github.com/Azure/azure-functions-mysql-extension/tree/main/samples/samples-python).

The example refers to a `Product` database table:

```sql
DROP TABLE IF EXISTS Products;

CREATE TABLE Products (
  ProductId int PRIMARY KEY,
  Name varchar(100) NULL,
  Cost int NULL
);
```

You enable change tracking on the database by adding one column to the table:

```sql
ALTER TABLE <table name>  
ADD COLUMN az_func_updated_at TIMESTAMP 
DEFAULT CURRENT_TIMESTAMP 
ON UPDATE CURRENT_TIMESTAMP;
```

> **Note**
> You must use Azure Functions version 1.22.0b4 for Python.

The Azure Database for MySQL trigger binds to a variable named `Product`, which lists objects. Each object has two properties:

- `item`: The item that was changed. The structure of the item follows the table schema.
- `operation`: The possible value is `Update` for both inserts and updates.

The following example shows a Python function that's invoked when changes occur in the `Product` table.

**v2**

The following example is sample Python code for the function_app.py file:

```python
import json
import logging
import azure.functions as func

app = func.FunctionApp()

# The function is triggered when a change (insert, update)
# is made to the Products table.
@app.function_name(name="ProductsTrigger")
@app.mysql_trigger(arg_name="products",
table_name="Products",
connection_string_setting="MySqlConnectionString")

def products_trigger(products: str) -> None:
logging.info("MySQL Changes: %s", json.loads(products))
```

**v1**

The following example is binding data in the function.json file:

```json
{
    "bindings": [
      {
        "name": "changes",
        "type": "mysqlTrigger",
        "direction": "in",
        "tableName": "Products",
        "connectionStringSetting": "MySqlConnectionString"
      }
    ],
    "disabled": false
  }
```

The [Configuration](#configuration) section explains these properties.

The following example is sample Python code for the function in the init.py file:

```python
import json
import logging

def main(changes):
    logging.info("MySql Changes: %s", json.loads(changes))
```

---

## Attributes

| Attribute property |Description|
|---------|---------|
| `TableName` | Required. The name of the table that the trigger monitors.  |
| `ConnectionStringSetting` | Required. The name of an app setting that contains the connection string for the database that contains the table monitored for changes. The name of the connection string setting corresponds to the application setting (in local.settings.json for local development) that contains the [connection string](https://dev.mysql.com/doc/connector-net/en/connector-net-connections-string.html) to Azure Database for MySQL.|
| `LeasesTableName` | Optional. The name of the table for storing leases. If it's not specified, the name is `Leases_{FunctionId}_{TableId}`.|
