# Helm NGINX Deployment Project

## Project Overview
This project demonstrates deployment of an NGINX application on Kubernetes using Helm Charts.

The application was deployed on an AWS EC2 instance using:
- Docker
- Minikube
- Kubernetes
- Helm

---

## Tools Used

- Docker
- Kubernetes
- Minikube
- Helm
- AWS EC2
- GitHub

---

## Project Architecture

User Browser
↓
EC2 Public IP
↓
Kubernetes Service (NodePort)
↓
NGINX Pod

---

## Commands Used

### Create Helm Chart

```bash
helm create nginx-chart
