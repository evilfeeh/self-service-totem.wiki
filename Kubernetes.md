In development environments, you'll need Minikube and Kubectl to run the application.

Follow the links for setup instructions:
-   [links to MiniKube Documentation](https://minikube.sigs.k8s.io/docs/start)
-   [links to Kubectl Documentation](https://kubernetes.io/pt-br/docs/reference/kubectl/)

After setup, create the namespace using the terminal:

After following these steps, you'll need to run the namespace creation in the terminal:

```bash
    cd k8s/
    kubectl apply -f namespace.yaml
```

After this, run the following commands to run the API and the database:

```bash
    kubectl apply -f api/
    kubectl apply -f mysql/
```

These commands will create:

-   API deployment - continuing our solution
-   Database stateful set
-   Load Balancer Service for API and a ClusterIP none for database
-   ConfigMap with environment variables
-   Secrets with database credentials
-   HPA to scale the pods automatically
-   PV, PVC, and StorageClass to create a disk for the application
