As part of Kubernetes implementation, we wrote a [script](k6-escalability-tests.js) to measure the performance of the pods to scale



**Don't forget to install [K6](https://k6.io/docs/get-started/installation/) before execute this**

Run it and get the pods to se how its scale:

```bash
k6 run k6-escalabity-tests.js
```