# Vladimir Kalatsei

**Go backend engineer** focused on high-throughput services, event-driven data
pipelines and observability. I build production-like systems with measurable
latency, honest benchmarks, tests and clear failure behavior.

## Stack

`Go` · `PostgreSQL` · `Redis` · `Kafka` · `ClickHouse` · `Docker Compose` ·
`Prometheus` · `Grafana` · `CI`

## Selected projects

### [ShortLink Analytics](https://github.com/vovkqw/shortlink-analytics)

URL shortener with real-time click analytics. Go API, asynchronous Kafka
pipeline, ClickHouse analytics, Redis cache/dedup and Prometheus/Grafana.

- **p99 1.64 ms at 500 rps**, 0% HTTP errors; analytics losses eliminated after
  producer-buffer tuning (`buffer_full=0`).
- Unit, integration and e2e tests; 15/15 SPEC acceptance cases; Docker Compose,
  CI and 7-panel Grafana dashboard.
- [Demo GIF](https://github.com/vovkqw/shortlink-analytics/blob/main/docs/img/demo.gif) ·
  [Dashboard](https://github.com/vovkqw/shortlink-analytics/blob/main/docs/img/dashboard.png) ·
  [Benchmark](https://github.com/vovkqw/shortlink-analytics/blob/main/bench/results.txt)

### [AutoMarketBY](https://github.com/vovkqw/AutomarketBy)

Marketplace MVP for Belarus: listings, search, favorites, dealer cabinet and
admin panel.

- **Next.js / TypeScript / PostgreSQL / Prisma / NextAuth**, Docker Compose.
- Auth with roles, API routes, Vitest tests and seed data.

## Contact

- GitHub: [@vovkqw](https://github.com/vovkqw)
- Email: [vovakalatsei@gmail.com](mailto:vovakalatsei@gmail.com)
