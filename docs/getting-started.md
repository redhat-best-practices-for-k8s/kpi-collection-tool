# Getting Started

This guide walks you through installing kpi-collector and running your first
collection. By the end you will have real data from your cluster stored locally.

> [!NOTE]
> This repository is upstream. kpi-collector orchestrates optional validation
> tasks — sample configs here show how to drive the tool, not product-supported
> procedures. Prefer Red Hat product docs (or configs from your engagement) and
> plug those into kpi-collector when you want automation.

## Prerequisites

Before you begin, make sure you have:

- **Access to an OpenShift cluster** via one of:
  - A kubeconfig file (`~/.kube/config` or a custom path) — required for non-Prometheus tasks; optional for Prometheus (auto-discovers Thanos URL and creates a token)
  - A bearer token and Thanos querier URL — Prometheus task only (see [Collecting Prometheus Metrics](collecting-metrics.md) for how to obtain these)
- **(Optional)** Docker or Podman, if you want to visualize Prometheus data in Grafana later

## Step 1: Install

Follow the [Installation](installation.md) guide to download and set up the binary.

Verify:

```bash
kpi-collector --help
```

> [!NOTE]
> All examples in this documentation assume `kpi-collector` is on your
> PATH. If you prefer not to move it, replace `kpi-collector` with the
> full path to the binary wherever it appears.

> [!TIP]
> Before a real collection, lint your flags and YAML with
> `kpi-collector doctor --tasks task-profiles/tasks-quickstart.yaml`
> or `kpi-collector doctor --prom-kpis-config prom-kpi-profiles/kpis-quickstart.yaml`.
> Doctor reports what is set correctly and what needs attention — no data is
> collected and no cluster connections are made.

## Step 2: Choose how to run

kpi-collector supports two modes:

| Mode | When to use | Configuration |
|------|-------------|---------------|
| **Multi-task** (`--tasks`) | Run multiple task types (prometheus, per-node-data, oslat, app-recovery-time) in one go | A `tasks.yaml` file — see [Tasks Configuration](tasks-configuration.md) |
| **Prometheus-only** (`--prom-kpis-config`) | Collect only Prometheus/Thanos metrics (no other tasks) | A KPI YAML file — see [Prometheus KPI Configuration](kpis-file-configuration.md) |

### Option A: Multi-task quickstart

Use a ready-made [task profile](../task-profiles/README.md) to run all task types:

```bash
kpi-collector run \
  --tasks task-profiles/tasks-quickstart.yaml \
  --cluster-name my-cluster \
  --cluster-type ran \
  --kubeconfig /path/to/your/kubeconfig \
  --insecure-tls
```

This runs Prometheus KPI collection (a single pass via `prometheus.once: true`
in the quickstart file), per-node diagnostics, and an oslat plumbing test — all
sequentially. CLI `--once` cannot be combined with `--tasks`; put sampling
controls under `prometheus:` in the YAML instead. The `app-recovery-time` task
is not included because it reboots cluster nodes — see
[App Recovery Time Configuration](app-recovery-time-configuration.md) to add it
explicitly. See [Tasks Configuration](tasks-configuration.md) for the full
schema and all four task types.

### Option B: Prometheus-only quickstart

Generate an inline `tasks.yaml` for your cluster type (`ran`, `core`, or `hub`).
The command prompts for tasks; `--all` skips KPI domain prompts (not task prompts):

```bash
kpi-collector kpis generate --profile ran --all
```

Or use a built-in profile directly:

```bash
kpi-collector run \
  --cluster-name my-cluster \
  --cluster-type ran \
  --kubeconfig /path/to/your/kubeconfig \
  --prom-kpis-config prom-kpi-profiles/kpis-quickstart.yaml \
  --once \
  --insecure-tls
```

Replace `/path/to/your/kubeconfig` with your kubeconfig path.

See [Prometheus KPI Configuration](kpis-file-configuration.md) for the full file format, all available fields, and the list of built-in profiles.

> [!NOTE]
> `--insecure-tls` skips TLS verification for Thanos/Prometheus queries only.
> Kubernetes API TLS still follows your kubeconfig (set
> `insecure-skip-tls-verify: true` there for self-signed API certs). Remove
> `--insecure-tls` if Thanos uses trusted certificates.

> [!TIP]
> If you don't have a kubeconfig, you can authenticate with a bearer token
> and Thanos URL instead — see [Collecting Prometheus Metrics](collecting-metrics.md)
> for details.

### Global flags (all tasks)

| Flag                | Required | Default                      | Purpose                                                                                                        |
| ------------------- | -------- | ---------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `--cluster-name`    | Yes      | -                            | A label you choose to identify this cluster in the database                                                    |
| `--cluster-type`    | Yes      | -                            | Category for grouping clusters — `ran`, `core`, or `hub`                                                       |
| `--kubeconfig`      | No*      | -                            | Path to a kubeconfig with access to the cluster. Required for non-Prometheus tasks; optional for Prometheus (auto-discovers Thanos URL and creates a token) |
| `--tasks`           | No**     | -                            | Path to a `tasks.yaml` file (or a directory containing one) — see [Tasks Configuration](tasks-configuration.md) |
| `--prom-kpis-config`| No**     | -                            | Path to a Prometheus KPI YAML file — see [Prometheus KPI Configuration](kpis-file-configuration.md)            |
| `--once`            | No       | false                        | With `--prom-kpis-config` only: collect all KPIs once and exit (mutually exclusive with `--tasks`, `--frequency`, `--duration`) |
| `--parallel`        | No       | false                        | Run tasks concurrently (also settable via `orchestration.mode` in a tasks file)                                |
| `--insecure-tls`    | No       | false                        | Skip TLS verification for **Thanos/Prometheus HTTPS only** (not the Kubernetes API; use kubeconfig `insecure-skip-tls-verify` for that) |
| `--yes` / `-y`      | No       | false                        | Skip the interactive advisory when many KPIs are uncategorized                                                 |
| `--tar-artifacts`   | No       | false                        | Create a `.tar.gz` archive of the artifacts directory after the run completes                                  |
| `--artifacts-dir`   | No       | `./kpi-collector-artifacts/` | Directory for database, logs, and output files                                                                 |

\* Required for non-Prometheus tasks; for Prometheus-only, can use `--token` + `--thanos-url` instead
\*\* Provide exactly one of `--tasks` or `--prom-kpis-config`

For Prometheus-specific flags (`--frequency`, `--duration`, `--token`, `--thanos-url`), see [Collecting Prometheus Metrics](collecting-metrics.md#prometheus-specific-cli-flags). Database flags (`--db-type`, `--postgres-url`) are global and work with both `--tasks` and `--prom-kpis-config`.

## Step 3: Check the artifacts

The tool creates a `kpi-collector-artifacts/` directory in your current working
directory (override with `--artifacts-dir`). What's inside depends on which
tasks ran:

| Task | Artifacts |
|------|-----------|
| **prometheus** | `kpi_metrics.db` (SQLite), `kpi-<timestamp>.log` (export with `db show -o json` / `-o csv`) |
| **per-node-data** | `top-<node>.out`, `proc_meminfo-<node>.txt`, `proc_cmdline-<node>.txt`, `describe_pods_<ns>.txt`, `describe_nodes.txt` |
| **oslat** | `oslat_logs.out` |
| **app-recovery-time** | `pod_status.out` |

## Step 4: Verify Prometheus data (if applicable)

If you ran the prometheus task, check that your cluster was registered:

```bash
kpi-collector db show clusters
```

Expected output:

```
ID  CLUSTER_NAME   CREATED_AT            TOTAL_METRICS
--  ---            ---                   ---
1   my-cluster     2026-04-12 14:30:00   3
```

Query the collected KPI values:

```bash
kpi-collector db show kpis --name node-cpu-usage
```

All timestamps are displayed in UTC. If you see data, everything is working correctly.

## Next steps

- **Pre-flight check** — run `kpi-collector doctor` with the same flags you plan to use for `run` to catch config issues early.
- **Full validation run** — use `task-profiles/tasks-full.yaml` for production-scale durations. See [Task Profiles](../task-profiles/README.md).
- **Understand the tasks file** — learn how orchestration, task types, and `configFile` work in [Tasks Configuration](tasks-configuration.md).
- **Write your own task config** — each task type has a dedicated guide: [Per-Node Data](per-node-data-configuration.md), [Oslat](oslat-configuration.md), [App Recovery Time](app-recovery-time-configuration.md), [Prometheus KPIs](kpis-file-configuration.md).
- **Generate tasks.yaml** — use `kpi-collector kpis generate --profile ran --all` (prompts for tasks; `--all` = all KPI domains). See [Prometheus KPI Configuration](kpis-file-configuration.md).
- **Longer collection runs** — remove `--once` and use `--frequency 1m --duration 1h` to collect Prometheus metrics over time. See [Collecting Prometheus Metrics](collecting-metrics.md).
- **Visualize in Grafana** — launch a local Grafana dashboard with `kpi-collector grafana start --datasource=sqlite`. See [Grafana](grafana.md).
- **Query and manage data** — filter, sort, and export stored Prometheus metrics with `kpi-collector db show`. See [Database Commands](database-commands.md).
