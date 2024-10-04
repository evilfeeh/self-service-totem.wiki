Phase 3 is about application distribution. This bimester, we introduce **Terraform** as an IaC tool to deliver Kubernetes, Serverless, Managed Database, and API gateway. 


# DATABASE JUSTIFICATION
The Self Service Totem project uses MySQL RDS for storing Product, Payment, and Order data due to the need for transactional consistency and complex relationships between these entities, which relational databases handle well. DynamoDB is used to keep user information, leveraging its high scalability and low latency for frequent queries and fast access. Security is enhanced through a Lambda Authorizer integrated with API Gateway for efficient access control within the serverless architecture.

## RDS MySql
![DATABASE MER](https://github.com/evilfeeh/self-service-totem/blob/main/diagrams/mer-database.png?raw=true)

## DynamoDB
![DATABASE MER](https://github.com/evilfeeh/self-service-totem/blob/main/diagrams/mer-auth-database.png?raw=true)