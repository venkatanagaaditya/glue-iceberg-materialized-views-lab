# Glue Iceberg Materialized Views Lab

Hands-on lab for Apache Iceberg materialized views in AWS Glue 6.1 / Amazon EMR 8.2.

## Goal

Build a SQL-defined data-lake pipeline as governed materialized views and measure incremental refresh against a full rebuild.

## Pipeline

1. `raw_orders` — Iceberg source table
2. `clean_orders` — projection + filter materialized view
3. `customer_order_summary` — inner join + aggregation materialized view

## Experiments

- Insert, update and delete source rows; observe incremental refresh.
- Compare refresh time and DPU cost with a full Glue job rebuild.
- Test Lake Formation row/column access on views built from governed tables.
- Redefine a view with `CREATE OR REPLACE MATERIALIZED VIEW` without interrupting readers.

## Questions to answer

- When is a materialized view better than a Glue Spark job or a dbt model?
- How are updates/deletes handled during incremental refresh?
- What join types are supported beyond inner joins?

Portfolio: https://venkatanagaaditya.github.io
