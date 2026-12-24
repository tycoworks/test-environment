# test-environment

The systems a bank's front office already runs, on Kubernetes, to build and test apps against.

- [Postgres](https://www.postgresql.org/) holds the trades.
- [Materialize](https://materialize.com/) computes positions, P&L, and limits.
- [Restate](https://restate.dev/) runs apps' durable workflows.
- A simulator writes prices to Postgres.

## Running it

It runs on a local [Kind](https://kind.sigs.k8s.io/) cluster, made with [ctlptl](https://github.com/tilt-dev/ctlptl), with [Tilt](https://tilt.dev/) installing the charts and rebuilding images as files change. You need Docker, kind, ctlptl, kubectl, helm, and tilt. Then:

```
ctlptl apply -f cluster.yaml
tilt up
```

Tilt's page is at http://localhost:10350. To remove it all, `ctlptl delete -f cluster.yaml`.

## Tested with

- Postgres 19
- Materialize v26.49
- Restate v1.8.1
- Kind v0.33.0, with Kubernetes v1.37.0
- CloudNativePG 1.31.0
- Restate operator 3.4.1
