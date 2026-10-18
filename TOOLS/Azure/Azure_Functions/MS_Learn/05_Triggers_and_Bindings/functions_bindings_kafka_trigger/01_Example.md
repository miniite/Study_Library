---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_kafka_trigger/01_Example"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-kafka-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Apache Kafka trigger for Azure Functions - Example

[← overview](<_index.md>) · [Attributes →](<02_Attributes.md>) · section 1/7 of [Apache Kafka trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Use Azure Functions to run your code based on events from an Apache Kafka stream.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-kafka-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-kafka-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Go support isn't currently available for this binding.

The usage of the trigger depends on the C# modality used in your function app, which can be one of the following modes:

**Isolated worker model**

A compiled C# function that uses an [isolated worker process class library](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>) that runs in a process that's separate from the runtime.   

**In-process model**

> **Important**
> [Support will end for the in-process model on November 10, 2026](https://aka.ms/azure-functions-retirements/in-process-model). We highly recommend that you [migrate your apps to the isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model) for full support.

A compiled C# function that uses an [in-process class library](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) that runs in the same process as the Functions runtime.
 
---

The attributes you use depend on the specific event provider.

**Confluent (in-process)**

The following example shows a C# function that reads and logs the Kafka message as a Kafka event:

To receive events in a batch, use an input string or `KafkaEventData` as an array, as shown in the following example:

The following function logs the message and headers for the Kafka Event:

You can define a generic [Avro schema] for the event passed to the trigger. The following string value defines the generic Avro schema:

In the following function, an instance of `GenericRecord` is available in the `KafkaEvent.Value` property:

You can define a specific [Avro schema] for the event passed to the trigger. The following code defines the `UserRecord` class:

In the following function, an instance of `UserRecord` is available in the `KafkaEvent.Value` property:

For a complete set of working .NET examples, see the [Kafka extension repository](https://github.com/Azure/azure-functions-kafka-extension/blob/dev/samples/dotnet/). 

**Event Hubs (in-process)**

The following example shows a C# function that reads and logs the Kafka message as a Kafka event:

To receive events in a batch, use a string array or `KafkaEventData` array as input, as shown in the following example:

The following function logs the message and headers for the Kafka Event:

You can define a generic [Avro schema] for the event passed to the trigger. The following string value defines the generic Avro schema:

In the following function, an instance of `GenericRecord` is available in the `KafkaEvent.Value` property:

You can define a specific [Avro schema] for the event passed to the trigger. The following code defines the `UserRecord` class:

In the following function, an instance of `UserRecord` is available in the `KafkaEvent.Value` property:

For a complete set of working .NET examples, see the [Kafka extension repository](https://github.com/Azure/azure-functions-kafka-extension/blob/dev/samples/dotnet/). 

**Confluent (isolated process)**

The following example shows a C# function that reads and logs the Kafka message as a Kafka event:

To receive events in a batch, use a string array as input, as shown in the following example:

The following function logs the message and headers for the Kafka Event:

For a complete set of working .NET examples, see the [Kafka extension repository](https://github.com/Azure/azure-functions-kafka-extension/blob/dev/samples/dotnet-isolated/). 

**Event Hubs (isolated process)**

The following example shows a C# function that reads and logs the Kafka message as a Kafka event:

To receive events in a batch, use a string array as input, as shown in the following example:

The following function logs the message and headers for the Kafka Event:

For a complete set of working .NET examples, see the [Kafka extension repository](https://github.com/Azure/azure-functions-kafka-extension/blob/dev/samples/dotnet-isolated/). 

---

The usage of the trigger depends on your version of the Node.js programming model. 

**Version 4**

In the Node.js v4 model, you define your trigger directly in your function code. For more information, see the [Azure Functions Node.js developer guide](<../../04_Languages_and_Development/functions_reference_node/_index.md>).

**Version 3**

In the Node.js v3 model, you define your trigger in a `function.json` file with your code. For more information, see the [Azure Functions Node.js developer guide](<../../04_Languages_and_Development/functions_reference_node/_index.md>).

---

In these examples, the event providers are either Confluent or Azure Event Hubs. These examples show how to define a Kafka trigger for a function that reads a Kafka message.  
**Confluent**

```javascript
const { app } = require("@azure/functions");

async function kafkaTrigger(event, context) {
  context.log("Event Offset: " + event.Offset);
  context.log("Event Partition: " + event.Partition);
  context.log("Event Topic: " + event.Topic);
  context.log("Event Timestamp: " + event.Timestamp);
  context.log("Event Key: " + event.Key);
  context.log("Event Value (as string): " + event.Value);

  let event_obj = JSON.parse(event.Value);

  context.log("Event Value Object: ");
  context.log("   Value.registertime: ", event_obj.registertime.toString());
  context.log("   Value.userid: ", event_obj.userid);
  context.log("   Value.regionid: ", event_obj.regionid);
  context.log("   Value.gender: ", event_obj.gender);
}

app.generic("Kafkatrigger", {
  trigger: {
    type: "kafkaTrigger",
    direction: "in",
    name: "event",
    topic: "topic",
    brokerList: "%BrokerList%",
    username: "%ConfluentCloudUserName%",
    password: "%ConfluentCloudPassword%",
    consumerGroup: "$Default",
    protocol: "saslSsl",
    authenticationMode: "plain",
    dataType: "string"
  },
  handler: kafkaTrigger,
});
```

**Event Hubs**

**Confluent**

This `function.json` file defines the trigger for the Confluent provider:

The following code runs when the function is triggered:

**Event Hubs**

This `function.json` file defines the trigger for the Event Hubs provider:

The following code runs when the function is triggered:

---

To receive events in a batch, set the `cardinality` value to `many`, as shown in these examples:

**Confluent**

```javascript
const { app } = require("@azure/functions");

async function kafkaTriggerMany(events, context) {
  for (const event of events) {
    context.log("Event Offset: " + event.Offset);
    context.log("Event Partition: " + event.Partition);
    context.log("Event Topic: " + event.Topic);
    context.log("Event Key: " + event.Key);
    context.log("Event Timestamp: " + event.Timestamp);
    context.log("Event Value (as string): " + event.Value);

    let event_obj = JSON.parse(event.Value);

    context.log("Event Value Object: ");
    context.log("   Value.registertime: ", event_obj.registertime.toString());
    context.log("   Value.userid: ", event_obj.userid);
    context.log("   Value.regionid: ", event_obj.regionid);
    context.log("   Value.gender: ", event_obj.gender);
  }
}

app.generic("kafkaTriggerMany", {
  trigger: {
    type: "kafkaTrigger",
    direction: "in",
    name: "event",
    topic: "topic",
    brokerList: "%BrokerList%",
    username: "%ConfluentCloudUserName%",
    password: "%ConfluentCloudPassword%",
    consumerGroup: "$Default",
    protocol: "saslSsl",
    authenticationMode: "plain",
    dataType: "string",
    cardinality: "MANY"
  },
  handler: kafkaTriggerMany,
});
```

**Event Hubs**

**Confluent**

This code parses the array of events and logs the event data:

This code logs the header data:

**Event Hubs**

This code parses the array of events and logs the event data:

This code logs the header data:

---

You can define a generic [Avro schema] for the event passed to the trigger. This example defines the trigger for the specific provider with a generic Avro schema:

**Confluent**

```javascript
const { app } = require("@azure/functions");

async function kafkaAvroGenericTrigger(event, context) {
  context.log("Processed kafka event: ", event);
  if (context.triggerMetadata?.key !== undefined) {
    context.log("message key: ", context.triggerMetadata?.key);
  }
}

app.generic("kafkaAvroGenericTrigger", {
  trigger: {
    type: "kafkaTrigger",
    direction: "in",
    name: "event",
    protocol: "SASLSSL",
    password: "EventHubConnectionString",
    dataType: "string",
    topic: "topic",
    authenticationMode: "PLAIN",
    avroSchema:
      '{"type":"record","name":"Payment","namespace":"io.confluent.examples.clients.basicavro","fields":[{"name":"id","type":"string"},{"name":"amount","type":"double"},{"name":"type","type":"string"}]}',
    consumerGroup: "$Default",
    username: "$ConnectionString",
    brokerList: "%BrokerList%",
  },
  handler: kafkaAvroGenericTrigger,
});
```

**Event Hubs**

**Confluent**

The following code runs when the function is triggered:

**Event Hubs**

The following code runs when the function is triggered:

---

**Version 4**

For a complete set of working JavaScript examples, see the [Kafka extension repository](https://github.com/Azure/azure-functions-kafka-extension/tree/dev/samples/javascript-v4/src/functions).

**Version 3**

For a complete set of working JavaScript examples, see the [Kafka extension repository](https://github.com/Azure/azure-functions-kafka-extension/blob/dev/samples/javascript/).

--- 

**Confluent**

```typescript
import { app, InvocationContext } from "@azure/functions";

// This is a sample interface that describes the actual data in your event.
interface EventData {
  registertime: number;
  userid: string;
  regionid: string;
  gender: string;
}

export async function kafkaTrigger(
  event: any,
  context: InvocationContext
): Promise<void> {
  context.log("Event Offset: " + event.Offset);
  context.log("Event Partition: " + event.Partition);
  context.log("Event Topic: " + event.Topic);
  context.log("Event Timestamp: " + event.Timestamp);
  context.log("Event Value (as string): " + event.Value);

  let event_obj: EventData = JSON.parse(event.Value);

  context.log("Event Value Object: ");
  context.log("   Value.registertime: ", event_obj.registertime.toString());
  context.log("   Value.userid: ", event_obj.userid);
  context.log("   Value.regionid: ", event_obj.regionid);
  context.log("   Value.gender: ", event_obj.gender);
}

app.generic("Kafkatrigger", {
  trigger: {
    type: "kafkaTrigger",
    direction: "in",
    name: "event",
    topic: "topic",
    brokerList: "%BrokerList%",
    username: "%ConfluentCloudUserName%",
    password: "%ConfluentCloudPassword%",
    consumerGroup: "$Default",
    protocol: "saslSsl",
    authenticationMode: "plain",
    dataType: "string"
  },
  handler: kafkaTrigger,
});
```

**Event Hubs**

**Confluent**

This `function.json` file defines the trigger for the Confluent provider:

The following code runs when the function is triggered:

**Event Hubs**

This `function.json` file defines the trigger for the Event Hubs provider:

The following code runs when the function is triggered:

---

To receive events in a batch, set the `cardinality` value to `many`, as shown in these examples:

**Confluent**

```typescript
import { app, InvocationContext } from "@azure/functions";

// This is a sample interface that describes the actual data in your event.
interface EventData {
    registertime: number;
    userid: string;
    regionid: string;
    gender: string;
}

interface KafkaEvent {
    Offset: number;
    Partition: number;
    Topic: string;
    Timestamp: number;
    Value: string;
}

export async function kafkaTriggerMany(
    events: any,
    context: InvocationContext
): Promise<void> {
    for (const event of events) {
        context.log("Event Offset: " + event.Offset);
        context.log("Event Partition: " + event.Partition);
        context.log("Event Topic: " + event.Topic);
        context.log("Event Timestamp: " + event.Timestamp);
        context.log("Event Value (as string): " + event.Value);

        let event_obj: EventData = JSON.parse(event.Value);

        context.log("Event Value Object: ");
        context.log("   Value.registertime: ", event_obj.registertime.toString());
        context.log("   Value.userid: ", event_obj.userid);
        context.log("   Value.regionid: ", event_obj.regionid);
        context.log("   Value.gender: ", event_obj.gender);
    }
}

app.generic("kafkaTriggerMany", {
  trigger: {
    type: "kafkaTrigger",
    direction: "in",
    name: "event",
    topic: "topic",
    brokerList: "%BrokerList%",
    username: "%ConfluentCloudUserName%",
    password: "%ConfluentCloudPassword%",
    consumerGroup: "$Default",
    protocol: "saslSsl",
    authenticationMode: "plain",
    dataType: "string",
    cardinality: "MANY"
  },
  handler: kafkaTriggerMany,
});
```

**Event Hubs**

**Confluent**

This code parses the array of events and logs the event data:

This code logs the header data:

**Event Hubs**

This code parses the array of events and logs the event data:

This code logs the header data:

---

You can define a generic [Avro schema] for the event passed to the trigger. This example defines the trigger for the specific provider with a generic Avro schema:

**Confluent**

**Event Hubs**

```typescript
import { app, InvocationContext } from "@azure/functions";

export async function kafkaAvroGenericTrigger(
  event: any,
  context: InvocationContext
): Promise<void> {
  context.log("Processed kafka event: ", event);
  context.log(
    `Message ID: ${event.id}, amount: ${event.amount}, type: ${event.type}`
  );
  if (context.triggerMetadata?.key !== undefined) {
    context.log(`Message Key : ${context.triggerMetadata?.key}`);
  }
}

app.generic("kafkaAvroGenericTrigger", {
  trigger: {
    type: "kafkaTrigger",
    direction: "in",
    name: "event",
    protocol: "SASLSSL",
    password: "EventHubConnectionString",
    dataType: "string",
    topic: "topic",
    authenticationMode: "PLAIN",
    avroSchema:
      '{"type":"record","name":"Payment","namespace":"io.confluent.examples.clients.basicavro","fields":[{"name":"id","type":"string"},{"name":"amount","type":"double"},{"name":"type","type":"string"}]}',
    consumerGroup: "$Default",
    username: "$ConnectionString",
    brokerList: "%BrokerList%",
  },
  handler: kafkaAvroGenericTrigger,
});
```

**Confluent**

The following code runs when the function is triggered:

**Event Hubs**

The following code runs when the function is triggered:

---

**Version 4**

For a complete set of working TypeScript examples, see the [Kafka extension repository](https://github.com/Azure/azure-functions-kafka-extension/tree/dev/samples/typescript-v4/src/functions).

**Version 3**

For a complete set of working TypeScript examples, see the [Kafka extension repository](https://github.com/Azure/azure-functions-kafka-extension/blob/dev/samples/typescript/).

--- 

The specific properties of the `function.json` file depend on your event provider. In these examples, the event providers are either Confluent or Azure Event Hubs. The following examples show a Kafka trigger for a function that reads and logs a Kafka message.

The following `function.json` file defines the trigger for the specific provider:

**Confluent**

**Event Hubs**

---

The following code runs when the function is triggered:

To receive events in a batch, set the `cardinality` value to `many` in the function.json file, as shown in the following examples:

**Confluent**

**Event Hubs**

---

The following code parses the array of events and logs the event data:

The following code logs the header data:

You can define a generic [Avro schema] for the event passed to the trigger. The following function.json defines the trigger for the specific provider with a generic Avro schema:

**Confluent**

**Event Hubs**

---

The following code runs when the function is triggered:

For a complete set of working PowerShell examples, see the [Kafka extension repository](https://github.com/Azure/azure-functions-kafka-extension/blob/dev/samples/powershell/). 

The usage of the trigger depends on your version of the Python programming model. 

**Version 2**

In the Python v2 model, you define your trigger directly in your function code using decorators. For more information, see the [Azure Functions Python developer guide](<../../04_Languages_and_Development/functions_reference_python/_index.md>).

**Version 1**

In the Python v1 model, you define your trigger in the `function.json` with your function code. For more information, see the [Azure Functions Python developer guide](<../../04_Languages_and_Development/functions_reference_python/_index.md>).

---

These examples show how to define a Kafka trigger for a function that reads a Kafka message.

**Version 2**

**Version 1**

This `function.json` file defines the trigger:

This code runs when the function is triggered:

---

This example receives events in a batch by setting the `cardinality` value to `many`.

**Version 2**

**Version 1**

This code parses the array of events and logs the event data:

This code logs the header data:

---

You can define a generic [Avro schema] for the event passed to the trigger. 

**Version 2**

**Version 1**

This `function.json` defines the trigger with a generic Avro schema:

This code runs when the function is triggered:

---

**Version 2**

For a complete set of working Python examples, see the [Kafka extension repository](https://github.com/Azure/azure-functions-kafka-extension/blob/dev/samples/python-v2/).

**Version 1**

For a complete set of working Python examples, see the [Kafka extension repository](https://github.com/Azure/azure-functions-kafka-extension/blob/dev/samples/python/).

--- 

The annotations you use to configure your trigger depend on the specific event provider.

**Confluent**

The following example shows a Java function that reads and logs the content of the Kafka event:

To receive events in a batch, use an input string as an array, as shown in the following example:

The following function logs the message and headers for the Kafka Event:

You can define a generic [Avro schema] for the event passed to the trigger. The following function defines a trigger for the specific provider with a generic Avro schema:

For a complete set of working Java examples for Confluent, see the [Kafka extension repository](https://github.com/Azure/azure-functions-kafka-extension/tree/dev/samples/java/confluent/src/main/java/com/contoso/kafka). 

**Event Hubs**

The following example shows a Java function that reads and logs the content of the Kafka event:

To receive events in a batch, use an input string as an array, as shown in the following example:

The following function logs the message and headers for the Kafka Event:

You can define a generic [Avro schema] for the event passed to the trigger. The following function defines a trigger for the specific provider with a generic Avro schema:

For a complete set of working Java examples for Event Hubs, see the [Kafka extension repository](https://github.com/Azure/azure-functions-kafka-extension/tree/dev/samples/java/confluent/src/main/java/com/contoso/kafka). 

---
