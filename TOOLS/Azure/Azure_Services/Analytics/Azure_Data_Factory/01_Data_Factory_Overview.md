---
id: "TOOLS/Azure/Azure_Services/Analytics/Azure_Data_Factory/01_Data_Factory_Overview"
level: 4
type: "concept"
topic: "TOOLS/Azure/Azure_Services/Analytics/Azure_Data_Factory"
tools: ["Azure"]
---

**L4 Advanced** · [↑ Azure Data Factory](<_index.md>)

Data engineering is crucial for leveraging data. Azure Data Factory (ADF) simplifies data integration and transformation with its extensive ETL and ELT workflows, ensuring efficient data pipeline management for decision-making. [2]

ADF is a fully managed platform-as-a-service (PaaS) offering, so you do not manage any servers. [3] 

Subscription: An Azure subscription is a logical container for your resources in Azure. It holds the details of all your resources as well as other details You can have multiple subscriptions under one Azure account, and each subscription can have different billing and access policies. To create an ADF resource, select an existing subscription or create a new one. [2]

The core 4 components of ADF:
 - Activity
 - Pipeline
 - Linked Service
 - Dataset

 There are other components like Intrgrated Runtime(IR), Triggers, DataFlow

### Activity

- Activities are available for the native movement and transformation of data inside ADF, as well as to orchestrate work performed by external resources such as Azure Databricks and Machine Learning services. [1]

- Activities detail the steps for managing tasks such as data movement, transformation, and control flow in ETL (Extract, Transform, Load) and ELT (Extract, Load, Transform) processes. [2]

- Activities define the individual action that you wish to perform. There are many activities that you can use to compose a pipeline. [3]

- ADF defines a library of nearly 40 activity types [1]

### Pipeline

- A pipeline is a collection of data movement, transformation, and control activities, grouped together to achieve a higher- level data integration task. [1]

- A pipeline is essentially a collection of activities that you connect together in a meaningful pattern to create a workflow. [3]

### Linked Service

linked services to store credentials, location, and authentication mechanisms to connect to your data. Linked services are used by datasets and activities in ADF pipelines so that it can be determined where and how to connect to your data. [3]

### Dataset

A dataset definition is a JSON file that specifies the properties of a dataset, such as its type, schema, structure, format, and linked service. You can create a dataset definition using the graphical interface or the code editor in ADF. [2] 

Datasets represent the data structures within data stores that the activities operate on. They provide metadata about the data, such as schema and location, allowing ADF to interact seamlessly with diverse data sources.
Mastering datasets involves understanding how to define and configure them for diverse types of data stores, ensuring accurate and efficient data operations. [2]

datasets do not contain or hold any data. Instead, they point to the data and provide ADF information about the schema for your data. In ADF, your data does not require schema. [3]

### Integration runtime

- It Provides access to internal compute resource inside Azure Data Factory. ADF has no internal storage resources. [1] 

### Data Flow

Data Flows enable data engineers to design visually interactive data transformation logic. With data flows, engineers can build complex ETL (Extract, Transform, Load) processes using a graphical interface, eliminating the need for extensive coding. [2]

This is where we’ll design data transformation graphs and then execute the data flow from a pipeline. [3]

### Trigger

They are the core of automated data workflows, guaranteeing that data processing activities occur consistently and on time without manual oversight. [2]