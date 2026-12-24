# test-environment

The systems a bank's front office already runs, on Kubernetes, to build and test apps against.

## Running it

It runs on a local [Kind](https://kind.sigs.k8s.io/) cluster, made with [ctlptl](https://github.com/tilt-dev/ctlptl). You need Docker, kind, and ctlptl. Then:

```
ctlptl apply -f cluster.yaml
```

To remove it all, `ctlptl delete -f cluster.yaml`.
