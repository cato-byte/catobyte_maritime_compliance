# catobyte_maritime_compliance

**Real-time maritime compliance monitoring: live ship positions (AIS) streamed through Kafka into an Oracle data warehouse.**

> 🚧 Work in progress. The first release is being built; see the [issues](../../issues) for the roadmap.

A bank that finances cargoes needs to know, with proof, when a financed ship turns off its
transponder, calls at a risky port or appears on a sanctions list, and what was known on any
past date.

```
aisstream.io (WebSocket) ─► ais-ingestor ─► Kafka ─► vessel-processor (Kafka Streams)
                                                     dedup · reorder · downsample · port calls · AIS gaps
                                                          │
                                         exactly-once sink ─► Oracle staging ─► star schema (PL/SQL)
                                                          │
                                                web app: live map, dashboards
```

This project contains only the business logic. The generic parts come from two reusable kits:

- [catobyte_kafka](https://github.com/cato-byte/catobyte_kafka): deduplication, reordering, inactivity detection, retries and dead-letter topics, exactly-once JDBC sink.
- [catobyte_dwh](https://github.com/cato-byte/catobyte_dwh): metadata-driven SCD loads, inferred members, idempotent batches, data quality, reconciliation.

## Stack

Java 25 · Spring Boot 4 · Apache Kafka 4 · Kafka Streams · Oracle Database Free · PL/SQL · Docker Compose

## Data

AIS positions from [aisstream.io](https://aisstream.io). Client data is synthetic.
