his project is part of **GUVI DevOps Assignment**.  
The goal is to deploy the **TrendStore application** on **AWS EKS** (Elastic Kubernetes Service) using **Terraform** for infrastructure provisioning and **kubectl** for application deployment.

---

## 📌 Project Overview

| Component | Technology Used |
|-----------|------------------|
| Cloud Provider | AWS |
| Infrastructure as Code | Terraform |
| Kubernetes Service | Amazon EKS |
| Container Runtime | Docker |
| Deployment Verification | NGINX Test Application |
| Load Balancer | AWS ELB (public) |

---

### 1️⃣ Infrastructure Setup
- Created VPC, Subnets, Internet Gateway
- Set up Route Tables and Associations
- Provisioned EKS Cluster using Terraform
- Created Node Groups

### 2️⃣ Kubernetes Setup
```bash
aws eks update-kubeconfig --region us-east-1 --name guvi-eks-cluster
kubectl get nodes

kubectl create deployment hello-world --image=nginx
kubectl expose deployment hello-world --type=LoadBalancer --port=80
kubectl get svchttp://ade2d67e6b3534a4080275fb2e53512f-1356854316.us-east-1.elb.amazonaws.com/


GUVI-TrendStore-EKS-Project/
│
├── main.tf
├── eks.tf
├── screenshots.pdf
└── README.md
