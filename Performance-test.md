As part of Kubernetes implementation, we wrote a [script](https://github.com/evilfeeh/self-service-totem/blob/main/k6-escalability-tests.js) to measure the performance of the pods to scale.

To use it, it's necessary to install [K6](https://k6.io/docs/get-started/installation)

It's required to use Kubernetes for this work properly since the HPA will scale the pods when the metrics hit the target

Run it locally:
```bash
k6 run k6-escalabity-tests.js
```

