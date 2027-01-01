# log10x Datadog integration

## Overview

See what each log pattern sends to Datadog, in events and bytes, and where it went: Standard Indexing, Flex Logs or your own S3.

This Datadog Agent check reads the Prometheus metrics of the [10x Engine](https://www.log10x.com), which runs in front of Datadog. It includes a dashboard that compares what the engine read with what it forwarded and ranks patterns by bytes.

Every counter can be split by pattern, service, severity, route and Kubernetes container. The route is the `routestate` tag, sent when the rate receiver runs.

The 10x Engine runs inside the operator's network. No log data reaches log10x. The Datadog
Agent scrapes the Prometheus endpoint on the engine, and on the Retriever where one is
deployed, and submits these metrics to Datadog.

The dashboard's logo widget loads its image from doc.log10x.com, so each viewer's browser
requests that image from there.

## Setup

### Prerequisites

- A running 10x Engine: see the [install documentation](https://doc.log10x.com/install/).
- A Datadog Agent, version 7 or later, with network access to the engine's metrics port.

### Installation

On the Agent host, install the wheel from the
[latest release](https://github.com/log-10x/datadog-integration/releases/latest):

```bash
curl -LO https://github.com/log-10x/datadog-integration/releases/download/v1.0.1/datadog_log10x-1.0.1-py3-none-any.whl
sudo -u dd-agent datadog-agent integration install -w ./datadog_log10x-1.0.1-py3-none-any.whl
```

For a containerized Agent, add the wheel in a Dockerfile layer:

```dockerfile
FROM datadog/agent:7
COPY datadog_log10x-1.0.1-py3-none-any.whl /tmp/
RUN agent integration install -r -w /tmp/datadog_log10x-1.0.1-py3-none-any.whl
```

The dashboard import is described at
[doc.log10x.com/install/datadog](https://doc.log10x.com/install/datadog/).

### Configuration

1. In the engine's app configuration file, under **Select Metric Outputs**, uncomment
   `- run/output/metric/prometheus/scrape`.
2. Restart the pipeline. The engine prints `Publishing TenXSummary metrics to Prometheus`
   and the port, `9100` by default.
3. Create `conf.d/log10x.d/conf.yaml` from the packaged `conf.yaml.example`. Set
   `openmetrics_endpoint` to the engine's address, for example
   `http://localhost:9100/metrics`.
4. Restart the Agent.

On Kubernetes, replace step 3 with
[Autodiscovery](https://docs.datadoghq.com/containers/kubernetes/integrations/#configuration)
annotations on the engine's pod.

To change the port, edit `port` in `run/output/metric/prometheus/scrape/config.yaml`.

<details>
<summary>Add the Retriever's offload and retrieval counters</summary>

These counters fill the dashboard's Offload storage group. They need a Retriever with an
endpoint the Agent can reach, such as one on Kubernetes; on Lambda there is no endpoint to scrape.

1. Add a second instance to `conf.yaml` with the Retriever's address, for example
   `http://<retriever-host>:9100/metrics`. On Kubernetes, annotate the Retriever's index,
   query and stream pods instead.
2. Set `ignore_connection_errors: true` and `enable_health_service_check: false`. The
   Retriever opens its port only while an index or query run is in flight.
3. Optionally, set a shorter `min_collection_interval`, such as `5`, to collect metrics
   during short runs.

</details>

### Validation

Run `datadog-agent status` and confirm `log10x` appears under **Running Checks**.

## Uninstallation

1. Remove `conf.d/log10x.d/conf.yaml` and run
   `datadog-agent integration remove datadog-log10x`, then restart the Agent.
2. Comment the `- run/output/metric/prometheus/scrape` line back out of the engine's app
   configuration file and restart the pipeline.
3. Use the [delete dashboard](https://docs.datadoghq.com/dashboards/configure/#delete-dashboard)
   option in the dashboard settings to remove the 10x dashboard.

## Data Collected

### Metrics

See [metadata.csv](metadata.csv) for the full list with types and units.

| Metric | Emitted by | Counts |
|---|---|---|
| `log10x.check.up` | The check | One on every run |
| `log10x.events.read.count`, `log10x.bytes.read.count` | Pipeline | Everything the pipeline read |
| `log10x.events.forwarded.count`, `log10x.bytes.forwarded.count` | Pipeline | Every event returned to the forwarder, split by `routestate`: `pass` (Standard Indexing), `tier_down` (Flex Logs) or `offload` (storage) |
| `log10x.events.offloaded.count`, `log10x.bytes.offloaded.count` | Retriever index | What was written to offload storage |
| `log10x.events.retrieved.count`, `log10x.bytes.retrieved.count` | Retriever query | What a retrieval query returned |

### Events

This integration does not submit events.

### Service Checks

**log10x.openmetrics.health**: Returns `CRITICAL` if the Agent cannot reach the engine's
metrics endpoint, otherwise `OK`.

## Troubleshooting

- **The check is not listed in `datadog-agent status`.** Confirm the install step completed
  and that `conf.d/log10x.d/conf.yaml` exists.
- **`log10x.openmetrics.health` is `CRITICAL`.** The Agent cannot reach the endpoint. Check
  that the port in the engine log matches the one in `conf.yaml`.
- **Series arrive with no `message_pattern` tag.** Confirm the `run/initialize/message`
  module is included in the engine's app configuration.

## Price

The Log10x engine is free on up to 10 nodes with no licence token, and priced per node above
that. [Pricing](https://www.log10x.com/pricing)

## Support

Contact [log10x's support team](mailto:support@log10x.com).
