# test-environment

A bank's front office on Kubernetes, for building and testing apps against.

- [Postgres](https://www.postgresql.org/) holds the trades.
- [Materialize](https://materialize.com/) computes positions, P&L, and limits.
- [Restate](https://restate.dev/) runs apps' durable workflows.
- A simulator writes prices to Postgres.
- [Prometheus](https://prometheus.io/) collects apps' metrics.

## Running it

It runs on a local [Kind](https://kind.sigs.k8s.io/) cluster. You need Docker, kind, ctlptl, kubectl, helm, and tilt. Then:

```
ctlptl apply -f cluster.yaml
tilt up
```

To remove it all, `ctlptl delete -f cluster.yaml`.

## Using it from an app

Each release publishes the charts to GHCR. An app copies its Postgres login into its own namespace through [External Secrets](https://external-secrets.io/).

## Tested with

- Postgres 19
- Materialize v26.49
- Restate v1.8.1
- Kind v0.33.0, with Kubernetes v1.37.0
- CloudNativePG 1.31.0
- Restate operator 3.4.1
- External Secrets Operator v3.0.0
- Prometheus 3.17.0
