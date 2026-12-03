# Prometheus KPI Configuration

This guide covers the Prometheus KPI YAML file format — the file that defines
which PromQL queries to run, how often to sample them, and how to store the
results.

Related guides:
- [Getting Started](getting-started.md)
- [Collecting Prometheus Metrics](collecting-metrics.md)
- [Tasks Configuration](tasks-configuration.md)

## KPI File Format

KPIs are defined in a YAML file passed to `--prom-kpis-config` (or referenced via
`prometheus.configFile` in a [tasks file](tasks-configuration.md)). Each entry
describes a PromQL query to execute against Prometheus/Thanos.

Minimal example:

```yaml
kpis:
  - id: node-cpu-usage
    promquery: avg by (instance) (rate(node_cpu_seconds_total{mode!="idle"}[5m]))
```

### Field Reference

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `id` | Yes | - | Unique identifier used in the database and output |
| `promquery` | Yes | - | PromQL query to execute |
| `sample-frequency` | No | global `--frequency` | Per-query override (duration string like `2m` or seconds like `120`) |
| `category` | No | — | Storage category; routes metrics to a dedicated `kpi_<category>` table for better query performance |
| `run-once` | No | false | Collect this query only once, skip repeated sampling |
| `query-type` | No | `instant` | `instant` or `range` |
| `range` | No* | — | Object with `step`, `since`, and optionally `until` |
| `range.step` | No* | — | Resolution between data points (e.g. `30s`) |
| `range.since` | No* | — | Start of the query window: Go duration (e.g. `1h`) or RFC 3339 timestamp |
| `range.until` | No | now | End of the query window: Go duration or RFC 3339 timestamp |

\* Required when `query-type` is `range`

### Full example with all fields

```yaml
kpis:
  - id: node-cpu-usage
    promquery: avg by (instance) (rate(node_cpu_seconds_total{mode!="idle"}[5m]))
    category: cpu

  - id: node-memory-usage
    promquery: node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes
    category: memory
    sample-frequency: 2m

  - id: cluster-uptime
    promquery: max(time() - process_start_time_seconds{job="kubelet"})
    run-once: true

  - id: node-cpu-usage-range
    promquery: avg by (instance) (rate(node_cpu_seconds_total{mode!="idle"}[5m]))
    category: cpu
    query-type: range
    range:
      step: 30s
      since: 1h
```

## Categories

The optional `category` field routes a KPI's metrics into a dedicated database table named `kpi_<category>` instead of the shared `query_results` table. This improves query performance at scale — when the database holds hundreds of thousands of rows, filtering by category avoids scanning unrelated data.

```yaml
kpis:
  - id: node-cpu-usage
    promquery: avg by (instance) (rate(node_cpu_seconds_total{mode!="idle"}[5m]))
    category: cpu

  - id: node-memory-usage
    promquery: node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes
    category: memory

  - id: cluster-uptime
    promquery: max(time() - process_start_time_seconds{job="kubelet"})
```

In this example, `node-cpu-usage` is stored in a `kpi_cpu` table, `node-memory-usage` in `kpi_memory`, and `cluster-uptime` in the default `query_results` table (no category).

How it works:

- **On write**: When the collector runs, it automatically creates the `kpi_<category>` table if it doesn't exist and registers the KPI in a `kpi_registry` lookup table.
- **On read**: `db show kpis` queries all tables (default + every category) and merges the results. Use `--category=cpu` to query only one category, or `--name=node-cpu-usage` to auto-discover the right table via the registry.
- **On delete**: `db remove kpis --category=cpu` removes all data from the category table and its registry entries.
- **Listing**: `db show categories` displays all registered categories, their backing tables, and KPI counts.

Category names are sanitized before use: lowercased, spaces/hyphens become `_`,
characters outside `[a-z0-9_]` are stripped, and the result is capped at **32**
characters (e.g. `CPU Usage` → `cpu_usage`). Prefer short identifiers such as
`cpu`, `memory`, `network`, `ptp`. The built-in KPI profiles
(`kpis generate --profile`) include categories by default. Use
`--uncategorized` to generate without them.

> [!NOTE]
> Once a KPI is stored with a category, you cannot change its category in a later run.
> The collector validates consistency at startup and will error if a category mismatch is detected.

## KPI Profiles

The tool includes built-in KPI profiles for common cluster types. Use the `kpis generate` command to create a ready-to-use inline `tasks.yaml`:

```bash
# Always prompts for tasks ([task]). Without --all, also prompts KPI domains ([kpi]).
kpi-collector kpis generate --profile core

# --all: still prompts for tasks; skips KPI domain prompts (all domains included)
# App-recovery-time still prompts on a TTY — it reboots nodes.
kpi-collector kpis generate --profile ran --all

# Custom output path
kpi-collector kpis generate --profile hub --all -f hub-tasks.yaml

# Overwrite / uncategorized KPIs (no category fields)
kpi-collector kpis generate --profile ran --all --uncategorized --overwrite
```

Output is always one inline `tasks.yaml` (default name). Comments mark fields you
must edit (e.g. oslat `image`, app-recovery `nodeNames`).

By default, generated KPIs include a `category` field that routes metrics into
per-category database tables for better query performance at scale. Use
`--uncategorized` to omit the `category` field from the output.

Available profiles:

| Profile | Use Case | KPIs |
|---------|----------|------|
| `ran` | RAN DU single-node clusters (reserved/isolated CPUs, hugepages, PTP, OVN) | 31 |
| `core` | Core clusters (control plane, etcd, API server, ingress, storage) | 22 |
| `hub` | Hub/ACM clusters (managed clusters, policy compliance, GitOps, etcd) | 22 |

The generated file can be edited freely — add, remove, or tweak queries to match your needs.

## Frequency and Duration

With `--prom-kpis-config`, the `--frequency` and `--duration` CLI flags control
sampling (you can also set top-level `frequency` / `duration` / `once` /
`dbType` / `postgresURL` in the KPI YAML as defaults the CLI can override).
With `--tasks`, put the same knobs under `prometheus:` in the tasks file —
those CLI flags are rejected alongside `--tasks`.

The collector takes a sample at t=0 and then every `frequency` until `duration`
elapses, so the sample count is roughly `(duration / frequency) + 1` (for
example defaults `60s` / `45m` → **46** samples, not 45).

- `--frequency`: how often to collect metrics (default: `1m` / `60s`)
- `--duration`: total collection time before stopping (default: `45m`)

| Frequency | Duration | Samples (approx.) | Use Case |
|-----------|----------|-------------------|----------|
| 60s | 45m | 46 | Default, balanced monitoring |
| 30s | 1h | 121 | Detailed analysis |
| 120s | 2h | 61 | Longer observation, less granularity |
| 10s | 5m | 31 | Quick troubleshooting |
| 300s (5m) | 24h | 289 | Long-term monitoring |


## Single Run Mode (`--once`)

With `--prom-kpis-config`, use CLI `--once` to collect every KPI exactly once
and exit (`--frequency` / `--duration` are ignored). With `--tasks`, set
`prometheus.once: true` instead — CLI `--once` is mutually exclusive with
`--tasks`.

Useful for:
- One-off snapshots of cluster metrics
- CI/CD pipelines that need a single data point
- Quick validation that queries and connectivity work
- Range queries that already aggregate over a time window

```bash
kpi-collector run \
  --cluster-name my-cluster \
  --cluster-type ran \
  --kubeconfig ~/.kube/config \
  --prom-kpis-config kpis.yaml \
  --once
```

## Per-Query `run-once`

Individual queries can be marked with `run-once: true` in the KPI file. These execute once at the start of collection and are excluded from the repeated sampling loop, even when running with `--frequency` and `--duration`.

Useful for:
- Range queries that aggregate over a window (e.g. `rate(...[30m])`)
- Static cluster information (uptime, version, node count)
- Baseline snapshots before continuous monitoring begins

```yaml
kpis:
  - id: cluster-uptime
    promquery: max(time() - process_start_time_seconds{job="kubelet"})
    run-once: true

  - id: node-cpu-usage
    promquery: avg by (instance) (rate(node_cpu_seconds_total{mode!="idle"}[5m]))
```

In this example, `cluster-uptime` runs once immediately, while `node-cpu-usage` is sampled repeatedly at the configured frequency.

If all queries are marked `run-once: true`, the collector executes them all once and exits without waiting for the duration timer.

## Range Queries

Set `query-type: range` to execute a Prometheus range query instead of an instant query. Range queries return a series of data points over a time window.

```yaml
kpis:
  - id: node-cpu-range
    promquery: avg by (instance) (rate(node_cpu_seconds_total{mode!="idle"}[5m]))
    query-type: range
    range:
      step: 30s
      since: 1h
```

How the time controls relate:

- `sample-frequency` — how often the collector executes this query
- `range.since` / `range.until` — the query window (how far back, and optionally when to stop)
- `range.step` — spacing between data points in the returned range
- PromQL windows like `rate(...[5m])` control the per-point lookback, independent of the above

## Dynamic CPU IDs from PerformanceProfile CRs

Queries can use `{{RESERVED_CPUS}}` and `{{ISOLATED_CPUS}}` placeholders. These are replaced at startup with CPU IDs from PerformanceProfile CRs in the cluster. This feature requires `--kubeconfig` authentication.

```yaml
kpis:
  - id: cpu-reserved-set
    promquery: rate(node_cpu_seconds_total{cpu=~"{{RESERVED_CPUS}}"}[30m])
```

For full details on how CPU substitution works and how to obtain CPU IDs manually, see [Collecting Prometheus Metrics — Dynamic CPU IDs](collecting-metrics.md#dynamic-cpu-ids-from-performanceprofile-crs).
