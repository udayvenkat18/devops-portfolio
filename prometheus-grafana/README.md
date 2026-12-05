# Prometheus + Grafana demo

A small, self-contained demo of a monitoring setup: Prometheus scraping
fictional targets, a set of sample alert rules, and PromQL queries you can
paste into Grafana panels.

## What's here

- `prometheus.yml` — sample scrape config for node, web, MySQL, Redis and NGINX exporters (fictional hosts like `app.example.local`).
- `sample-alerts.yml` — 5 alert rules: high CPU, high memory, disk filling up, service down, high error rate.
- `promql-examples.md` — 5 ready-to-use PromQL queries with one-line explanations.

## How to read it

1. Start with `prometheus.yml` — it shows which exporters are scraped and how targets are labelled.
2. Read `sample-alerts.yml` — each rule shows the expression (`expr`), how long the condition must hold (`for`), and the summary/description annotations that fire.
3. Use `promql-examples.md` in Grafana to build panels for CPU, memory, error rate, latency and disk space.

All hosts, jobs and metrics are fictional examples — adapt thresholds, labels and retention to the real environment before using in production.
