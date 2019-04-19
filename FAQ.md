### What is the main purpose of VictoriaMetrics?

To provide the best long-term [remote storage](https://prometheus.io/docs/operating/integrations/#remote-endpoints-and-storage) solution for [Prometheus](https://prometheus.io/).


### Which features does VictoriaMetrics have?

VictoriaMetrics has the following features:
- Native [PromQL](https://prometheus.io/docs/prometheus/latest/querying/basics/) support. Additionally, VictoriaMetrics extends PromQL with useful features. See [Extended PromQL](ExtendedPromQL) for more details.
- Simple configuration. Just copy-n-paste remote storage URL to Prometheus config and that's it! See [Quick Start](Quick-Start) for more info.
- Reduced operational overhead. Offload Prometheus storage maintenance burden - scalability, durability, backups, retention policy - to VictoriaMetrics.
- Insertion rate scales to [millions of metric values per second](https://medium.com/@valyala/insert-benchmarks-with-inch-influxdb-vs-victoriametrics-e31a41ae2893).
- Storage scales to [millions of metrics](https://medium.com/@valyala/high-cardinality-tsdb-benchmarks-victoriametrics-vs-timescaledb-vs-influxdb-13e6ee64dd6b) with trillions of metric values.
- Wide range of retention periods - from 1 month to 5 years. Users may create different projects (aka `storage namespaces`) with different retention periods.
- Fast query engine. It excels on [heavy queries over thousands of metrics with millions of metric values](https://medium.com/@valyala/when-size-matters-benchmarking-victoriametrics-vs-timescale-and-influxdb-6035811952d4).
- The lowest price on the market. We can afford this thanks to cost-effective VictoriaMetrics core that requires lower amounts of RAM, CPU and storage comparing to competitors.
- The same remote storage URL may be used by multiple Prometheus instances collecting distinct metric sets, so all these metrics may be used in a single query (aka `global querying view`). This works ideally for multiple Prometheus instances located in different subnetworks / datacenters.
- VictoriaMetrics supports backfilling, i.e. it accepts datapoints from the past.


### Which clients do you target?

The following Prometheus users may be interested in VictoriaMetrics:
- Users who don't want to bother with Prometheus' local storage operational burden - backups, replication, capacity planning, scalability, etc.
- Users with multiple Prometheus instances who want performing arbitrary queries over all the metrics collected by their Prometheus instances (aka `global querying view`).
- Users who want reducing costs for storing huge amounts of Prometheus data.


### How to start using VictoriaMetrics?

See [Quick Start](Quick-Start).


### Is it safe to enable [remote write storage](https://prometheus.io/docs/operating/integrations/#remote-endpoints-and-storage) in Prometheus?

Yes. Prometheus continues writing data to local storage after enabling remote storage write, so all the existing local storage data and new data is available for querying via Prometheus as usual.


### How does VictoriaMetrics compare to other clustered TSDBs on top of Prometheus such as [M3 from Uber](https://eng.uber.com/m3/), [Thanos](https://github.com/improbable-eng/thanos), [Cortex](https://github.com/cortexproject/cortex), etc.?

VictoriaMetrics is simpler, is more cost-effective and provides [useful extensions for PromQL](ExtendedPromQL). The simplicity is twofold:
- It is simpler to operate - just copy-n-paste [the provided URLs](Quick-Start) for [Prometheus remote_write API](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#%3Cremote_write%3E) and [Grafana datasource for Prometheus](http://docs.grafana.org/features/datasources/prometheus/) and that's it!
There is no more headache about configuration, replication, backups, scalability and capacity planning for Prometheus local storage or third-party [sidecars](https://github.com/improbable-eng/thanos/blob/master/docs/components/sidecar.md).
- VictoriaMetrics has simpler architecture, which means less bugs and more useful features in a long run comparing to competing TSDBs.


### How does VictoriaMetrics compare to [InfluxDB](https://www.influxdata.com/time-series-platform/influxdb/)?

VictoriaMetrics doesn't [eat your RAM](https://medium.com/@valyala/insert-benchmarks-with-inch-influxdb-vs-victoriametrics-e31a41ae2893) and [data](https://github.com/influxdata/influxdb/search?q=data+loss&type=Issues). Additionally it is easier to operate and provides better query language - [extended PromQL](ExtendedPromQL).


### How does VictoriaMetrics compare to [TimescaleDB](https://www.timescale.com/)?

TimescaleDB insists on using SQL as a query language. While SQL is more powerful than the [extended PromQL](ExtendedPromQL), this power is rarely required during typical TSDB usage. Real-world queries usually look simpler when written in PromQL than in SQL.
Additionally, VictoriaMetrics requires [up to 70x less storage space comparing to TimescaleDB](https://medium.com/@valyala/when-size-matters-benchmarking-victoriametrics-vs-timescale-and-influxdb-6035811952d4) for storing the same amount of time series data.


### Does VictoriaMetrics use Prometheus technologies like other clustered TSDBs built on top of Prometheus such as [M3 from Uber](https://eng.uber.com/m3/), [Thanos](https://github.com/improbable-eng/thanos), [Cortex](https://github.com/cortexproject/cortex)?

No. VictoriaMetrics core is written in Go from scratch by [fasthttp](https://github.com/valyala/fasthttp) [author](https://github.com/valyala).
The architecture is [optimized for storing and querying large amounts of timeseries data with high cardinality](https://medium.com/devopslinks/victoriametrics-creating-the-best-remote-storage-for-prometheus-5d92d66787ac). VictoriaMetrics storage uses [certain ideas from ClickHouse](https://clickhouse.yandex/). Special thanks to [Alexey Milovidov](https://github.com/alexey-milovidov).


### Are there performance comparisons with other solutions?

We modified [tsbs benchmark from TimescaleDB](https://blog.timescale.com/time-series-database-benchmarks-timescaledb-influxdb-cassandra-mongodb-bc702b72927e) and run single-server performance tests for VictoriaMetrics, TimescaleDB and InfluxDB. Results are available [here](https://docs.google.com/spreadsheets/d/158AAsLMlGZ72D4MHfSdru_9dt3jpHymqo8Up_vp3LfU/edit?usp=sharing). In short, VictoriaMetrics is up to `20x` faster than TimescaleDB and InfluxDB on heavy queries when run on the same hardware. Additionally, it uses `70x` less storage space for test data comparing to TimescaleDB.

VictoriaMetrics perfectly scales on multiple instances, so it should achieve `Nx` better throughput on `N` instances comparing to a single instance.


### What is the pricing for VictoriaMetrics?

VictoriaMetrics is available in the following species:

- On-prem cluster solution. [Contact us](mailto:info@victoriametrics.com) for pricing.

- SaaS. The pricing model for SaaS is `pay as you go`. The following resources are paid:

  * Time series values pushed into VictoriaMetrics. The pricing depends on data retention and precision - longer retention and higher precision cost more.
  * Time series values scanned during queries.
  * Outgoing bandwidth used for query results.
  * The number of stored unique timeseries.

- [Free single-node VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics/wiki/Single-server-VictoriaMetrics),
which may easily substitute moderately sized cluster built on competing solutions - Thanos, Uber M3, Cortex, InfluxDB or TimescaleDB.
Just try it right now!


### Why VictoriaMetrics doesn't support [Prometheus remote read API](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#%3Cremote_read%3E)?

Remote read API requires transferring all the raw data for all the metrics in the query over the given time range. For instance,
if a query covers 1000 metrics with 10K values each, then the remote read API had to return `1000*10K`=10M metric values to Prometheus.
This is slow and expensive. Just query VictoriaMetrics directly via [Prometheus Querying API](https://prometheus.io/docs/prometheus/latest/querying/api/)
or via [Prometheus datasoruce in Grafana](http://docs.grafana.org/features/datasources/prometheus/), using the corresponding
url from the `authTokens` page in [the web UI](https://victoriametrics.com/). See [Quick Start](Quick-Start) for details.


### Does VictoriaMetrics deduplicate data from Prometheus instances scraping the same targets (aka `HA pairs`)?

No. Data from all the Prometheus instances is saved in VictoriaMetrics without deduplication.
It is difficult to deduplicate the data because of scrape times' jitter between Prometheus instances.

We believe there is better approach - automatic failover on the Prometheus side. We are planning to create an open source app for this task.


### Is VictoraMetrics secure?

Yes. VictoriaMetrics works only via HTTPS. Both remote write URL and the URL for Grafana datasource
provide end-to-end encryption via HTTPS. These URLs embed a random 128-bit authorization key (auth token),
which may be revoked (deleted) at any time via web console. The revocation forbids access via the given URL.
It is possible to create multiple auth tokens for the same project via web console.


### How to report bugs and feature requests?

Report bugs and feature requests [here](https://github.com/VictoriaMetrics/VictoriaMetrics/issues/new).


### Where is the source code of VictoriaMetrics?

It is in a private repository. We are planning to open source VictoriaMetrics core in the future.


### Does VictoriaMetrics fit for data from IoT sensors and industrial sensors?

VictoriaMetrics is able to handle data from hundreds of millions of IoT sensors and industrial sensors.
It supports [high cardinality data](https://medium.com/@valyala/high-cardinality-tsdb-benchmarks-victoriametrics-vs-timescaledb-vs-influxdb-13e6ee64dd6b)
and [perfrectly scales up](https://medium.com/@valyala/measuring-vertical-scalability-for-time-series-databases-in-google-cloud-92550d78d8ae).


### Where can I ask questions about VictoriaMetrics?

See [VictoriaMetrics-users group](https://groups.google.com/forum/#!forum/victorametrics-users).


### Where can I file bugs and feature requests regarding VictoriaMetrics?

File bugs and feature requests [here](https://github.com/VictoriaMetrics/VictoriaMetrics/issues).


### Are you looking for investors?

Yes. [Mail us](mailto:info@victoriametrics.com) if you are interested in.
