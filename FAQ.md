* Q: _What is the main purpose of VictoriaMetrics?_

  A: To provide the best [remote storage](https://prometheus.io/docs/operating/integrations/#remote-endpoints-and-storage) solution for [Prometheus](https://prometheus.io/).


* Q: _Which clients do you target?_

  A: The following Prometheus users may be interested in VictoriaMetrics:
  - Users who don't want to bother with Prometheus' local storage maintenance burden - backups, replication, capacity planning, scalability, etc.
  - Users who want reducing costs for storing huge amounts of Prometheus data.


* Q: _How to start using VictoriaMetrics?_

  A: See [Quick Start](Quick-Start).


* Q: _Is it safe to enable [remote write storage](https://prometheus.io/docs/operating/integrations/#remote-endpoints-and-storage) in Prometheus?_

* A: Yes. Prometheus continues writing data to local storage after enabling remote storage write, so all the existing local storage data and new data is available for querying via Prometheus as usual.


* Q: _How does VictoriaMetrics compare to other clustered TSDBs on top of Prometheus such as [M3 from Uber](https://eng.uber.com/m3/), [Thanos](https://github.com/improbable-eng/thanos), [Cortex](https://github.com/cortexproject/cortex), etc.?_

  A: VictoriaMetrics is simpler, faster and provides [useful extensions for PromQL](ExtendedPromQL). The simplicity is twofold:
     - It is simpler for our clients - just copy-n-paste [the provided URLs](Quick-Start) for [Prometheus remote_write API](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#%3Cremote_write%3E) and [Grafana datasource for Prometheus](http://docs.grafana.org/features/datasources/prometheus/) and that's it! There is no more headache about management, replication, backups, scalability and capacity planning for Prometheus local storage or third-party [sidecars](https://github.com/improbable-eng/thanos/blob/master/docs/components/sidecar.md).
     - VictoriaMetrics has simpler architecture, which means less bugs and more useful features in a long run comparing to competing TSDBs.


* Q: _How does VictoriaMetrics compare to [InfluxDB](https://www.influxdata.com/time-series-platform/influxdb/)?_

  A: VictoriaMetrics doesn't [eat your RAM](https://github.com/influxdata/influxdb/search?q=high+memory+usage&type=Issues) and [data](https://github.com/influxdata/influxdb/search?q=data+loss&type=Issues). Additionally it is simpler and provides better query language - [extended PromQL](ExtendedPromQL).


* Q: _How does VictoriaMetrics compare to [TimescaleDB](https://www.timescale.com/)?_

  A: TimescaleDB insists on using SQL as a query language. While SQL is more powerful than the [extended PromQL](ExtendedPromQL), this power is rarely required during typical TSDB usage. Real-world queries usually look simpler when written in PromQL than in SQL.


* Q: _Does VictoriaMetrics use Prometheus technologies like other clustered TSDBs built on top of Prometheus such as [M3 from Uber](https://eng.uber.com/m3/), [Thanos](https://github.com/improbable-eng/thanos), [Cortex](https://github.com/cortexproject/cortex)?_

  A: No. VictoriaMetrics core is written in Go from scratch by [fasthttp](https://github.com/valyala/fasthttp) [author](https://github.com/valyala). The architecture is optimized for storing and querying large amounts of timeseries data with high cardinality. VictoriaMetrics storage uses [certain ideas from ClickHouse](https://clickhouse.yandex/). Special thanks to [Alexey Milovidov](https://github.com/alexey-milovidov).


* Q: _Are there performance comparisons with other solutions?_

  A: We modified [tsbs benchmark from TimescaleDB](https://blog.timescale.com/time-series-database-benchmarks-timescaledb-influxdb-cassandra-mongodb-bc702b72927e) and run single-server performance tests for VictoriaMetrics, TimescaleDB and InfluxDB. Results are available [here](https://docs.google.com/spreadsheets/d/158AAsLMlGZ72D4MHfSdru_9dt3jpHymqo8Up_vp3LfU/edit?usp=sharing). In short, VictoriaMetrics is up to `8x` faster than TimescaleDB and InfluxDB on heavy queries when run on the same hardware. Additionally, it uses `1/70th` of storage space for test data comparing to TimescaleDB.

  Please note that VictoriaMetrics perfectly scales on multiple instances, so it should achieve `Nx` better throughput on `N` instances comparing to a single instance.


* Q: _What is the pricing for VictoriaMetrics?_

  A: The pricing model will be `pay as you go`. The following resources will be paid:
     - Time series values pushed into VictoriaMetrics. The pricing will depend on data retention and precision - longer retention and higher precision cost more.
     - Time series values scanned during queries.
     - Outgoing bandwidth used for query results.
     - The number of stored unique timeseries.

     The pricing will be the lowest on the market thanks to highly optimized VictoriaMetrics core.


* Q: _Which hosting does VictoriaMetrics use?_

  A: VictoriaMetrics is hosted in [Google Cloud](https://cloud.google.com/).


* Q: _How to report bugs and feature requests?_

  A: Report bugs and feature requests [here](https://github.com/VictoriaMetrics/VictoriaMetrics/issues/new).


* Q: _Where is the source code of VictoriaMetrics?_

  A: It is in a private repository. We are planning to open source VictoriaMetrics core in the future.

* Q: _Are you looking for investors?_

  A: Yes. [Mail us](mailto:info@victoriametrics.com) if you are interested in.