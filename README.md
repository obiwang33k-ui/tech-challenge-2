# Tech Challenge 2 – Deploying Microservices on Amazon EKS

## Overview

This project demonstrates how to deploy a containerized application on Amazon Elastic Kubernetes Service (EKS) using Kubernetes and Helm. The project includes creating an EKS cluster, deploying a WordPress application, exposing it through an AWS Load Balancer, enabling Horizontal Pod Autoscaling (HPA), and implementing a Jenkins CI/CD pipeline.

---

## Technologies Used

- Amazon Web Services (AWS)
- Amazon EKS
- Kubernetes
- Helm
- Docker
- Jenkins
- Git
- GitHub
- kubectl
- eksctl

---

## Architecture

The solution consists of:

- Amazon EKS Cluster
- Managed Worker Nodes
- Kubernetes Deployments
- WordPress Application
- MariaDB Database
- AWS Elastic Load Balancer
- Horizontal Pod Autoscaler (HPA)
- Metrics Server
- Jenkins CI/CD Pipeline
- GitHub Source Repository

---

## Project Objectives

- Deploy a Kubernetes cluster using Amazon EKS
- Deploy WordPress using Helm
- Configure an AWS Load Balancer
- Install the Kubernetes Metrics Server
- Configure Horizontal Pod Autoscaling
- Demonstrate automatic scaling under load
- Store project source code in GitHub
- Automate validation using Jenkins Pipeline

---

## Files Included

| File | Purpose |
|------|---------|
| eks-cluster.yaml | EKS cluster configuration |
| wordpress-values.yaml | Custom Helm values |
| wordpress-default-values.yaml | Default Helm values |
| Jenkinsfile | Jenkins Pipeline |
| README.md | Project documentation |

---

## Jenkins Pipeline

The Jenkins pipeline performs the following tasks:

1. Checks out the GitHub repository
2. Verifies Kubernetes configuration files
3. Validates project structure
4. Reports build success or failure

---

## Validation Performed

- EKS Cluster created successfully
- Worker nodes joined the cluster
- WordPress deployed with Helm
- Load Balancer created
- Metrics Server installed
- Horizontal Pod Autoscaler configured
- Autoscaling successfully demonstrated
- Jenkins Pipeline completed successfully

---

## Author

Wilfred Jackson

Cloud Engineering Student

AWS • Kubernetes • DevOps • Jenkins • Helm
