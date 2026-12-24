# test-environment

A bank's front office on Kubernetes, for building and testing apps against.

- [Postgres](https://www.postgresql.org/) holds the trades.
- [Materialize](https://materialize.com/) computes positions, P&L, and limits.
- [Restate](https://restate.dev/) runs apps' durable workflows.
- A simulator writes prices to Postgres.

## Running it

It runs on a local [Kind](https://kind.sigs.k8s.io/) cluster. [ctlptl](https://github.com/tilt-dev/ctlptl) makes the cluster. [Tilt](https://tilt.dev/) installs the charts and rebuilds the images when their files change. You need Docker, kind, ctlptl, kubectl, helm, and tilt. Then:

```
ctlptl apply -f cluster.yaml
tilt up
```

Tilt's page is at http://localhost:10350. To remove it all, `ctlptl delete -f cluster.yaml`.

## Using it from an app

Each release publishes the two charts and the environment chart's two images to GHCR. To run a release beside an app, install the platform chart, then the environment chart in the app's namespace:

```
helm install platform oci://ghcr.io/tycoworks/test-environment/charts/platform --version 0.1.0 \
  --namespace platform --create-namespace --wait
helm install environment oci://ghcr.io/tycoworks/test-environment/charts/environment --version 0.1.0 \
  --namespace my-app --create-namespace
```

## Tested with

- Postgres 19
- Materialize v26.49
- Restate v1.8.1
- Kind v0.33.0, with Kubernetes v1.37.0
- CloudNativePG 1.31.0
- Restate operator 3.4.1
