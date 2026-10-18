---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_develop_vs/10_Test_functions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions using Visual Studio - Test functions

[← Remote debugging](<09_Remote_debugging.md>) · [Related content →](<11_Related_content.md>) · section 10/11 of [Develop Azure Functions using Visual Studio](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/11)** - Find out how to use Azure Functions Tools for Visual Studio 2022 to develop and test C# class library function apps and publish them to Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes how to create a C# in-process model project that you can test by using [xUnit](https://github.com/xunit/xunit), an open-source unit testing tool for .NET.

### Step 1: Setup

Follow these steps to configure the environment, including the app project and functions, required to support your tests:

1. In Visual Studio, create an Azure Functions project named **Functions**.

1. Create an HTTP function from the template:
   1. In **Solution Explorer**, right-click the **Functions** project, and then select **Add** > **New Azure Function**. 
   1. In the **Add New Item** dialog, select **Azure Function**, and then select **Add**.
   1. Select **Http trigger**, and then select **Add**.
   1. Rename the new class *MyHttpTrigger*.

1. Create a timer function from the template:
   1. In **Solution Explorer**, right-click the **Functions** project, and then select **Add** > **New Azure Function**. 
   1. In the **Add New Item** dialog, select **Azure Function**, and then select **Add**.
   1. Select **Timer trigger**, and then select **Add**.
   1. Rename the new class *MyTimerTrigger*.

1. Create an [xUnit Test app](https://xunit.net/docs/getting-started/v3/getting-started) in the solution:
   1. In **Solution Explorer**, right-click the solution that contains your **Functions** project, and then select **Add** > **New Project**.
   1. Select the **xUnit Test Project** template, and then select **Next**.
   1. Name the project **Functions.Tests**.

1. Remove the default test files from the **Functions.Tests** project.

1. Use NuGet to add a reference from the test app to [Microsoft.AspNetCore.Mvc](https://www.nuget.org/packages/Microsoft.AspNetCore.Mvc/). You can use Package Manager Console, or you can take the following steps:
   1. In **Solution Explorer**, right-click the **Functions.Tests** project, and then select **Manage NuGet Packages**.
   1. Search for and install **Microsoft.AspNetCore.Mvc**.

1. In the **Functions.Tests** app, [add a reference](https://learn.microsoft.com/en-us/visualstudio/ide/managing-references-in-a-project) to the **Functions** app:
   1. In **Solution Explorer**, right-click the **Functions.Tests** project, and then select **Add** > **Project Reference**.
   1. Select the **Functions** project, and then select **OK**.

### Step 2: Create test classes

In this section, you create the classes that you use to run the automated tests.

Each function takes an implementation of [`ILogger`](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.ilogger) to handle message logging. In some tests, no messages are logged, or it doesn't matter how logging is implemented. Other tests need to evaluate logged messages to determine whether a test should pass.

1. Create a class in your **Functions.Tests** project named `NullScope` and add the following code. This class provides a mock scope. In a later step, you create an implementation of `ILogger` that uses this scope.

   ```csharp
   using System;
    
   namespace Functions.Tests
   {
       public class NullScope : IDisposable
       {
           public static NullScope Instance { get; } = new NullScope();
    
           private NullScope() { }
    
           public void Dispose() { }
       }
   }
   ```

1. Create a class in your **Functions.Tests** project named `ListLogger` and add the following code. This class maintains an internal list of messages to evaluate during testing. To implement the required `ILogger` interface, the class uses the mock scope from the `NullScope` class. The test cases pass the mock scope to the `ListLogger` class.

   ```csharp
   using Microsoft.Extensions.Logging;
   using System;
   using System.Collections.Generic;
   using System.Text;
    
   namespace Functions.Tests
   {
       public class ListLogger : ILogger
       {
           public IList<string> Logs;
    
           public IDisposable BeginScope<TState>(TState state) => NullScope.Instance;
    
           public bool IsEnabled(LogLevel logLevel) => false;
    
           public ListLogger()
           {
               this.Logs = new List<string>();
           }
    
           public void Log<TState>(LogLevel logLevel,
                                   EventId eventId,
                                   TState state,
                                   Exception exception,
                                   Func<TState, Exception, string> formatter)
           {
               string message = formatter(state, exception);
               this.Logs.Add(message);
           }
       }
   }
   ```

   The `ListLogger` class implements the following members, as contracted by the `ILogger` interface:

   - `BeginScope`: Scopes add context to your logging. In this case, the test points to the static instance on the `NullScope` class to allow the test to function.
   - `IsEnabled`: A default value of `false` is provided.
   - `Log`: This method uses the provided `formatter` function to format the message. The method then adds the resulting text to the `Logs` collection.

   The `Logs` collection is an instance of `List<string>` and is initialized in the constructor.

1. Create a code file in the **Functions.Tests** project named *LoggerTypes.cs* and add the following code:

   ```csharp
   namespace Functions.Tests
   {
       public enum LoggerTypes
       {
           Null,
           List
       }
   }
   ```

   This enumeration specifies the type of logger that the tests use.

1. Create a class in the **Functions.Tests** project named `TestFactory` and add the following code:

   ```csharp
   using Microsoft.AspNetCore.Http;
   using Microsoft.AspNetCore.Http.Internal;
   using Microsoft.Extensions.Logging;
   using Microsoft.Extensions.Logging.Abstractions;
   using Microsoft.Extensions.Primitives;
   using System.Collections.Generic;
    
   namespace Functions.Tests
   {
       public class TestFactory
       {
           public static IEnumerable<object[]> Data()
           {
               return new List<object[]>
               {
                   new object[] { "name", "Bernardo" },
                   new object[] { "name", "Ananya" },
                   new object[] { "name", "Vlad" }
    
               };
           }
    
           private static Dictionary<string, StringValues> CreateDictionary(string key, string value)
           {
               var qs = new Dictionary<string, StringValues>
               {
                   { key, value }
               };
               return qs;
           }
    
           public static HttpRequest CreateHttpRequest(string queryStringKey, string queryStringValue)
           {
               var context = new DefaultHttpContext();
               var request = context.Request;
               request.Query = new QueryCollection(CreateDictionary(queryStringKey, queryStringValue));
               return request;
           }
    
           public static ILogger CreateLogger(LoggerTypes type = LoggerTypes.Null)
           {
               ILogger logger;
   
               if (type == LoggerTypes.List)
               {
                   logger = new ListLogger();
               }
               else
               {
                   logger = NullLoggerFactory.Instance.CreateLogger("Null Logger");
               }
    
               return logger;
           }
       }
   }
   ```

   The `TestFactory` class implements the following members:

   - `Data`: This property returns an [IEnumerable](https://learn.microsoft.com/en-us/dotnet/api/system.collections.ienumerable) collection of sample data. The key-value pairs represent values that are passed into a query string.
   - `CreateDictionary`: This method accepts a key-value pair as an argument. It returns a new instance of `Dictionary` that's used to create an instance of `QueryCollection` to represent query string values.
   - `CreateHttpRequest`: This method creates an HTTP request that's initialized with the given query string parameters.
   - `CreateLogger`: This method returns an implementation of `ILogger` that's used for testing. The `ILogger` implementation depends on the specified logger type. If a list type is specified, the `ListLogger` instance keeps track of logged messages that are available for evaluation in tests.

1. Create a class in the **Functions.Tests** project named `FunctionsTests` and add the following code:

   ```csharp
   using Microsoft.AspNetCore.Mvc;
   using Microsoft.Extensions.Logging;
   using Xunit;
    
   namespace Functions.Tests
   {
       public class FunctionsTests
       {
           private readonly ILogger logger = TestFactory.CreateLogger();
    
           [Fact]
           public async void Http_trigger_should_return_known_string()
           {
               var request = TestFactory.CreateHttpRequest("name", "Bernardo");
               var response = (OkObjectResult)await MyHttpTrigger.Run(request, logger);
               Assert.Equal("Hello, Bernardo. This HTTP triggered function executed successfully.", response.Value);
           }
   
           [Theory]
           [MemberData(nameof(TestFactory.Data), MemberType = typeof(TestFactory))]
           public async void Http_trigger_should_return_known_string_from_member_data(string queryStringKey, string queryStringValue)
           {
               var request = TestFactory.CreateHttpRequest(queryStringKey, queryStringValue);
               var response = (OkObjectResult)await MyHttpTrigger.Run(request, logger);
               Assert.Equal($"Hello, {queryStringValue}. This HTTP triggered function executed successfully.", response.Value);
           }
    
           [Fact]
           public void Timer_should_log_message()
           {
               var logger = (ListLogger)TestFactory.CreateLogger(LoggerTypes.List);
               new MyTimerTrigger().Run(null, logger);
               var msg = logger.Logs[0];
               Assert.Contains("C# Timer trigger function executed at", msg);
           }
       }
   }
   ```

   This class implements the following members:

   - `Http_trigger_should_return_known_string`: This test uses the query string value `name=Bernardo` to create a request to an HTTP function. This test checks that the expected response is returned.
   - `Http_trigger_should_return_string_from_member_data`: This test uses xUnit attributes to provide sample data to the HTTP function.
   - `Timer_should_log_message`: This test creates an instance of `ListLogger` and passes it to a timer function. After the function runs, the log is checked to make sure the expected message is present.

1. To access application settings in your tests, you can [inject](<../functions_dotnet_dependency_injection/_index.md>) an `IConfiguration` implementation with mocked environment variable values into your function.

### Step 3: Run tests

To run the tests in Visual Studio, select **View** > **Test Explorer**. In **Test Explorer**, select **Run** > **Run All Tests in View**.

![Screenshot of Visual Studio. Test Explorer shows that five tests passed. In Solution Explorer, the Functions and Functions.Test projects are visible.](<../../_media/azure_functions_test_visual_studio_xunit_8a3a96.png>)

### Step 4: Debug tests

To debug the tests, set a breakpoint on a test. In **Test Explorer**, select **Run** > **Debug Last Run**.
