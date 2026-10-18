---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/load_test_agent_app/03_Manual_setup"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/load-test-agent-app"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Load test your Databricks Apps agent - Manual setup

[← AI-assisted setup (recommended)](<02_AI_assisted_setup_recommended.md>) · [Benchmark reference run on synthetic data →](<04_Benchmark_reference_run_on_synthet.md>) · section 3/4 of [Load test your Databricks Apps agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Load test your Databricks Apps agent to find the maximum queries per second (QPS) it can sustain before performance degrades.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/load-test-agent-app](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/load-test-agent-app); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Follow these steps to set up and run load tests without AI assistance.

### Step 1: Mock your agent's LLM calls (optional)

Skip this step if you want end-to-end results that include real LLM latency. To measure Databricks Apps infrastructure throughput in isolation, mock the LLM so its per-request latency (typically 1-30 seconds) doesn't become the bottleneck.

A mock returns canned responses with a configurable streaming delay, preserving the full request/response pipeline (SSE streaming, tool dispatch, SDK runner) and swapping out only the LLM. This surfaces the maximum QPS the Databricks Apps platform can deliver and avoids Foundation Model API token costs during load tests.

The mock timing is controlled by two environment variables:

| Variable | Default | Description |
| --- | --- | --- |
| `MOCK_CHUNK_DELAY_MS` | `10` | Delay in milliseconds between streamed text chunks |
| `MOCK_CHUNK_COUNT` | `80` | Number of text chunks per response |

With the defaults, each mock response takes approximately 800 ms (10 ms x 80 chunks), significantly faster than a real LLM response (3-15 seconds). Throughput numbers then reflect the platform, not the model.

Create a mock client that replaces the real LLM client. The rest of your agent code stays unchanged, and the approach depends on your SDK. For OpenAI, see the [`mock_openai_client.py` reference implementation](https://github.com/databricks/app-templates/blob/main/.claude/skills/load-testing/examples/mock_openai_client.py) in `databricks/app-templates`. The same pattern adapts to other SDKs.

#### OpenAI Agents SDK

Create `agent_server/mock_openai_client.py` — a `MockAsyncOpenAI` class that implements `chat.completions.create()` with streaming. It returns tool call chunks instantly (simulating the LLM deciding to call a tool) and text response chunks with configurable delay from `MOCK_CHUNK_DELAY_MS` and `MOCK_CHUNK_COUNT` environment variables.

Swap it into your agent:

```python
from agent_server.mock_openai_client import MockAsyncOpenAI
from agents import set_default_openai_client, set_default_openai_api

set_default_openai_client(MockAsyncOpenAI())
set_default_openai_api("chat_completions")
```

The rest of your agent code (handlers, tools, streaming logic) stays unchanged.

#### LangGraph

Replace the `ChatDatabricks` model with a mock that returns pre-built `AIMessage` objects:

```python
# Before:
# model = ChatDatabricks(endpoint="databricks-claude-sonnet-4-6")

# After:
from agent_server.mock_llm import MockChatModel
model = MockChatModel()
```

The mock should return `AIMessage` objects with tool calls on the first invocation and text content on subsequent invocations, with configurable streaming delays.

#### Custom agents

Wrap whatever external API calls your agent makes (LLM, AI Search, tool APIs) with mock implementations that return realistic response shapes with configurable delays.

### Step 2: Set up load testing scripts

Create a `load-test-scripts/` directory in your project. The load testing framework consists of three scripts that are framework-agnostic and work with any Databricks Apps agent.

```text
<project-root>/
  agent_server/                  # Your existing agent code
  load-test-scripts/             # Load testing scripts (create this)
    run_load_test.py             #   CLI orchestrator
    locustfile.py                #   Locust test with SSE streaming + TTFT tracking
    dashboard_template.py        #   Interactive HTML dashboard generator
  load-test-runs/                # Results (auto-created per run)
    <run-name>/
      dashboard.html             #   Interactive dashboard
      test_config.json           #   Test parameters for reproducibility
      <label>/                   #   Per-config Locust CSV output
```

The framework includes the following files:

- **`locustfile.py`**: A Locust load test that sends `POST /invocations` requests with `stream: true`, parses SSE streams, tracks time to first token (TTFT) as a custom metric, uses M2M OAuth token exchange with auto-refresh, and implements a `StepRampShape` that ramps users from `step_size` to `max_users` while holding each level for `step_duration` seconds.
- **`run_load_test.py`**: A CLI orchestrator that tests each app URL sequentially with isolated metrics per configuration. It handles OAuth token refresh, runs a healthcheck and warmup before each test, and saves results to `load-test-runs/<run-name>/<label>/`.
- **`dashboard_template.py`**: Generates a self-contained HTML dashboard using Chart.js with KPI cards, bar charts (QPS, latency, TTFT by config), QPS ramp progression line charts, and a full results table. Can be run standalone: `uv run dashboard_template.py ../load-test-runs/<run-name>/`.

#### Install dependencies

The load testing scripts use their own `pyproject.toml` inside `load-test-scripts/` to avoid polluting your agent's production dependencies. Create `load-test-scripts/pyproject.toml`:

```toml
[project]
name = "load-test-scripts"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = [
  "locust>=2.32,<2.40",
  "urllib3<2.3",
  "requests",
]
```

Note

Pin `locust` to `<2.40`. Newer versions (`>=2.43`) have a known `RecursionError` that breaks long load tests.

Install from within the `load-test-scripts/` directory:

```bash
cd load-test-scripts/
uv sync
```

### Step 3: Deploy test apps with varying configurations

Deploy multiple Databricks Apps with different compute sizes and worker counts to find the optimal configuration for your workload.

#### Recommended test matrix

The configurations below focus on the sweet spot identified from prior testing. If you want broader coverage, add one config on either side (for example, `medium-w1` or `large-w12`), but the six below are usually enough.

| Compute size | Workers | Suggested app name |
| --- | --- | --- |
| Medium | 2 | `<your-app>-medium-w2` |
| Medium | 3 | `<your-app>-medium-w3` |
| Medium | 4 | `<your-app>-medium-w4` |
| Large | 6 | `<your-app>-large-w6` |
| Large | 8 | `<your-app>-large-w8` |
| Large | 10 | `<your-app>-large-w10` |

#### Configure compute size

Use the Databricks CLI to set compute size when creating or updating an app:

```bash
# Create a new app with Medium compute
databricks apps create <app-name> --compute-size MEDIUM

# Update an existing app to Large compute
databricks apps update <app-name> --compute-size LARGE
```

#### Configure worker count with Declarative Automation Bundles

`start-server` (via `AgentServer.run()`) accepts a `--workers` flag directly. Pass the worker count in the `command` array using a DAB variable:

```yaml
variables:
  app_name:
    default: 'my-agent-medium-w2'
  workers:
    default: '2'

resources:
  apps:
    load_test_app:
      name: ${var.app_name}
      source_code_path: .
      config:
        command: ['uv', 'run', 'start-server', '--workers', '${var.workers}']
        env:
          - name: MOCK_CHUNK_DELAY_MS
            value: '10'
          - name: MOCK_CHUNK_COUNT
            value: '80'

targets:
  medium-w2:
    default: true
    variables:
      app_name: 'my-agent-medium-w2'
      workers: '2'
  large-w8:
    variables:
      app_name: 'my-agent-large-w8'
      workers: '8'
```

#### Deploy and verify

Deploy each target with the Databricks CLI:

```bash
databricks bundle deploy --target medium-w2
databricks bundle run load_test_app --target medium-w2
```

Verify that apps are active before running load tests:

```bash
databricks apps get <app-name> --output json | jq '{app_status, compute_status, url}'
```

Note

Wait for all apps to reach `ACTIVE` status before proceeding. Apps that are still starting produce misleading results.

### Step 4: Run load tests

#### Set up authentication

Select your authentication based on how long you plan to run:

- **Short tests (less than ~1 hour)**: use your existing user credentials from `databricks auth login`. No extra setup required.
- **Long tests (more than ~1 hour, such as overnight runs)**: use M2M OAuth with a service principal. U2M tokens expire and break your test mid-run. Creating a service principal requires workspace admin access.

For M2M OAuth, export the service principal credentials before running tests:

```bash
export DATABRICKS_HOST=https://your-workspace.cloud.databricks.com
export DATABRICKS_CLIENT_ID=<your-client-id>
export DATABRICKS_CLIENT_SECRET=<your-client-secret>
```

#### Parameters reference

| Parameter | Required | Default | Description |
| --- | --- | --- | --- |
| `--app-url` | Yes | — | App URL(s) to test (repeatable) |
| `--client-id` | For long tests | `DATABRICKS_CLIENT_ID` env | Service principal client ID (M2M OAuth) |
| `--client-secret` | For long tests | `DATABRICKS_CLIENT_SECRET` env | Service principal client secret (M2M OAuth) |
| `--label` | No | Auto-derived from URL | Human-readable label per app (repeatable) |
| `--compute-size` | No | Auto-detected or `medium` | Compute size tag per app: `medium`, `large` (repeatable) |
| `--max-users` | No | `300` | Maximum concurrent simulated users |
| `--step-size` | No | `20` | Users added per ramp step |
| `--step-duration` | No | `30` | Seconds per ramp step |
| `--spawn-rate` | No | `20` | User spawn rate (users/sec) |
| `--run-name` | No | `<timestamp>` | Name for this run — results saved to `load-test-runs/<run-name>/` |
| `--dashboard` | No | Off | Generate interactive HTML dashboard after tests complete |

#### Example commands

Quick single-app test (short run — uses your `databricks auth login` session):

```bash
cd load-test-scripts/

uv run run_load_test.py \
    --app-url https://my-app.aws.databricksapps.com \
    --dashboard --run-name quick-test
```

Full matrix across the recommended 6 configurations (long run — pass M2M credentials). Pass `--compute-size` flags in the same order as `--app-url`:

```bash
uv run run_load_test.py \
    --app-url https://my-app-medium-w2.aws.databricksapps.com \
    --app-url https://my-app-medium-w3.aws.databricksapps.com \
    --app-url https://my-app-medium-w4.aws.databricksapps.com \
    --app-url https://my-app-large-w6.aws.databricksapps.com \
    --app-url https://my-app-large-w8.aws.databricksapps.com \
    --app-url https://my-app-large-w10.aws.databricksapps.com \
    --compute-size medium --compute-size medium --compute-size medium \
    --compute-size large --compute-size large --compute-size large \
    --client-id $DATABRICKS_CLIENT_ID \
    --client-secret $DATABRICKS_CLIENT_SECRET \
    --dashboard --run-name overnight-sweep
```

Multiple runs for statistical consistency:

```bash
for RUN in r1 r2 r3 r4 r5; do
  uv run run_load_test.py \
      --app-url https://my-app.aws.databricksapps.com \
      --client-id $DATABRICKS_CLIENT_ID \
      --client-secret $DATABRICKS_CLIENT_SECRET \
      --max-users 1000 --step-size 20 --step-duration 10 \
      --run-name my_test_${RUN} --dashboard || break
done
```

#### What happens during a run

1. **Healthcheck**: verifies the app streams correctly (receives `[DONE]`).
2. **Warmup**: sends sequential requests to warm up the app.
3. **Ramp-to-saturation**: steps up concurrent users every `step_duration` seconds.
4. **Saturation detection**: when QPS plateaus despite adding more users, you've hit the throughput ceiling.

#### Estimated duration

Each app under test runs through its own ramp, so total run time scales with the number of configurations in your matrix. Use the formula below to plan your run window.

Duration per app: `(max_users / step_size) * step_duration` seconds.

With defaults (`--max-users 300 --step-size 20 --step-duration 30`):

- 15 steps x 30 seconds = approximately 7.5 minutes per app
- For the recommended 6-configuration matrix: approximately 45 minutes per run

### Step 5: View and interpret results

1. Open the dashboard:

   ```bash
   open load-test-runs/<run-name>/dashboard.html
   ```
2. (Optional) Regenerate the dashboard from existing data, for example after updating the template:

   ```bash
   cd load-test-scripts/
   uv run dashboard_template.py ../load-test-runs/<run-name>/
   ```

#### Dashboard sections

The interactive dashboard includes:

- **KPI cards**: best configuration (by peak successful QPS), overall peak QPS, lowest latency, and total requests served.
- **QPS by Config**: grouped bar chart showing median QPS, peak QPS excluding failures, and peak QPS side-by-side for each configuration.
- **Latency by Config**: grouped bars showing p50 and p95 latency.
- **TTFT by Config**: time to first token (p50 and p95).
- **Total Requests Served**: request count per configuration.
- **QPS Ramp Progression**: line charts with tabs for QPS, QPS (excluding failures), Latency, and Failures. Includes a max-users slider to zoom into lower concurrency ranges. Charts are grouped by compute size (medium and large side-by-side).
- **Full Results Table**: all configurations with peak QPS, users at peak, latency percentiles, and failure rate.
- **Test Parameters**: configuration summary for reproducibility.

#### How to interpret results

- **Peak QPS**: the maximum QPS achieved at any ramp step. This is the throughput ceiling for that configuration.
- **Users at Peak**: the number of concurrent users when peak QPS was achieved. Adding more users beyond this point does not increase throughput.
- **Failure Rate**: should be 0% or very low. A high failure rate means the app is overloaded at that concurrency level.
- **QPS Ramp Chart**: look for where the line flattens. That's the saturation point: adding more users won't increase throughput.
