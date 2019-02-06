Single-server VictoriaMetrics is available in [binary releases](https://github.com/VictoriaMetrics/VictoriaMetrics/releases) and in [docker images](https://hub.docker.com/r/valyala/victoria-metrics/).

It supports all the [SaaS features](https://github.com/VictoriaMetrics/VictoriaMetrics) except of:
* Clustering - it runs on a single server
* Multi-tenancy - it stores all the data in a single datastore with the given `-retentionPeriod`

Prominent features:
* Supports [Prometheus querying API](https://prometheus.io/docs/prometheus/latest/querying/api/), so can be queried by Prometheus datasource in Grafana.
* High performance and good scalability for both [inserts](https://medium.com/@valyala/high-cardinality-tsdb-benchmarks-victoriametrics-vs-timescaledb-vs-influxdb-13e6ee64dd6b) and [selects](https://medium.com/@valyala/when-size-matters-benchmarking-victoriametrics-vs-timescale-and-influxdb-6035811952d4). Outperforms InfluxDB and TimescaleDB.
* [Uses 10x less RAM than InfluxDB](https://medium.com/@valyala/insert-benchmarks-with-inch-influxdb-vs-victoriametrics-e31a41ae2893) when working with millions of unique time series (aka high cardinality).
* High data compression, so more metric values may be crammed into a limited storage comparing to TimescaleDB and InfluxDB.
* Optimized for storage with low iops (HDD and network storage in Amazon, Google Cloud, Microsoft Azure, etc).
* Easy backups from [instant snapshots](https://medium.com/@valyala/how-victoriametrics-makes-instant-snapshots-for-multi-terabyte-time-series-data-e1f3fb0e0282).
* Easy operation. VictoriaMetrics consists of a single executable without external dependencies.
* Supports metrics' ingestion via the following protocols:
  * [Prometheus remote write API](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#remote_write)
  * [InfluxDB line protocol](https://docs.influxdata.com/influxdb/v1.7/write_protocols/line_protocol_tutorial/)
  * [Graphite plaintext protocol](https://graphite.readthedocs.io/en/latest/feeding-carbon.html) if `-graphiteListenAddr` is set.