---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_go/04_HTTP_triggers"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-go"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Go developer reference - HTTP triggers

[← Triggers](<03_Triggers.md>) · [Run local →](<05_Run_local.md>) · section 4/6 of [Azure Functions Go developer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Understand how to develop Go function apps for Azure Functions using the Go worker SDK.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-go](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-go); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

HTTP trigger handlers use standard Go `net/http` types, making them immediately familiar to Go developers:

```go
func myHandler(w http.ResponseWriter, r *http.Request) {
    name := r.URL.Query().Get("name")
    if name == "" {
        name = "world"
    }
    w.Header().Set("Content-Type", "application/json")
    fmt.Fprintf(w, `{"message": "Hello, %s!"}`, name)
}
```

Register HTTP functions with methods and authorization level:

```go
app.HTTP("myApi", myHandler,
    sdk.WithMethods("GET", "POST"),
    sdk.WithAuth("anonymous"),
)
```

### HTTP streaming

The Go worker supports HTTP streaming for scenarios like server-sent events or sending large response data:

```go
func streamHandler(w http.ResponseWriter, r *http.Request) {
    flusher, ok := w.(http.Flusher)
    if !ok {
        http.Error(w, "streaming not supported", http.StatusInternalServerError)
        return
    }

    w.Header().Set("Content-Type", "text/event-stream")
    for i := 0; i < 10; i++ {
        fmt.Fprintf(w, "data: message %d\n\n", i)
        flusher.Flush()
    }
}
```

## Timer trigger

Timer triggers run on a schedule defined by a cron expression:

```go
app.Timer("myScheduledFunc", timerHandler,
    sdk.WithSchedule("0 */5 * * * *"),
)

func timerHandler(ctx context.Context, timer bindings.TimerInfo) error {
    log.Printf("Timer trigger executed at: %s", timer.ScheduleStatus.Next)
    return nil
}
```

## Dependency management

Go code projects use standard Go modules for dependency management.

1. Initialize a new module:

    ```console
    go mod init myapp
    ```

1. Add the Azure Functions Go worker SDK:

    ```console
    go get github.com/azure/azure-functions-golang-worker
    ```

    For blob trigger support, the dependency is included automatically via the blank import of `triggers/blob`.

1. Tidy dependencies:

    ```console
    go mod tidy
    ```
