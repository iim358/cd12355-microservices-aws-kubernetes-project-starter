# Coworking Space Analytics Microservice

## Overview

This project operationalizes a Python Flask analytics microservice using Docker, AWS CodeBuild, Amazon ECR, Amazon EKS, PostgreSQL, and CloudWatch Container Insights.

## Architecture

GitHub -> AWS CodeBuild -> Amazon ECR -> Amazon EKS

The analytics application connects to PostgreSQL through an internal Kubernetes service, while CloudWatch collects application logs.

## CI/CD Pipeline

- GitHub pushes to the main branch automatically trigger AWS CodeBuild through a webhook.
- CodeBuild uses buildspec.yaml to build ARM64 Docker images and push them to Amazon ECR.
- Docker images use semantic versioning with the pattern 1.0.BUILD_NUMBER.
- To release a new version, push application changes, verify the successful build, update the image tag in deployment/coworking.yaml, and apply the deployment.

## Database Configuration

PostgreSQL uses a Kubernetes Deployment, Service, PersistentVolume, and PersistentVolumeClaim.

For a fresh environment, create the database secret and deploy PostgreSQL:

    export DB_PASSWORD=$(openssl rand -hex 24)
    sed "s/REPLACE_AT_DEPLOYMENT/$DB_PASSWORD/" deployment/secret.yaml | kubectl create -f -
    kubectl apply -f deployment/database/
    kubectl rollout status deployment/postgresql

Initialize the database using the SQL files in the db directory in numerical order.

    for file in db/1_create_tables.sql db/2_seed_users.sql db/3_seed_tokens.sql
    do
      kubectl exec -i deployment/postgresql -- psql -U myuser -d mydatabase -v ON_ERROR_STOP=1 < "$file" || break
    done

## Kubernetes Deployment

Non-sensitive environment variables are stored in a ConfigMap, while database passwords are injected through a separate Kubernetes Secret.

The secret manifest contains a placeholder and must not replace an existing database password.

Deploy and verify the analytics application:

    kubectl apply -f deployment/configmap.yaml
    kubectl apply -f deployment/coworking.yaml
    kubectl rollout status deployment/coworking
    kubectl get pods
    kubectl get svc

The demonstration uses node-local storage, so node affinity must be updated for a new cluster and durable managed storage is recommended for production.

## Application Verification

The ClusterIP service keeps the analytics application internal and supports local validation through port forwarding.

    kubectl port-forward svc/coworking 5154:5153

Available endpoints:

- /health_check
- /readiness_check
- /api/reports/daily_usage
- /api/reports/user_visits

## Monitoring

CloudWatch Container Insights collects application logs, periodic analytics reports, and health and readiness check results.

Log group:

    /aws/containerinsights/udacity-eks-cluster/application

## Stand-Out Suggestions

### Resource Allocation

The analytics deployment requests 100m CPU and 128Mi memory, with limits of 500m CPU and 256Mi memory.
These allocations provide an initial baseline that can be adjusted using observed resource utilization.

### Recommended EC2 Instance

A t4g.medium Graviton instance is suitable for this lightweight ARM64 demonstration workload.
A non-burstable Graviton instance should be evaluated through load testing for sustained production traffic.

### Cost Optimization

Costs can be reduced through resource right-sizing, internal services, controlled log retention, and image lifecycle policies.
Unused EKS clusters, worker nodes, and demonstration resources should be deleted after validation.
