
# Kubernetes Cluster Setup on AWS EC2 with Kind and Argo CD

This repository contains the setup and deployment instructions for running a **Kubernetes cluster on an AWS EC2 instance** using **Kind (Kubernetes in Docker)** and **Argo CD** for GitOps-based deployment.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Step 1: Launch EC2 Instance](#step-1-launch-ec2-instance)
- [Step 2: Connect to EC2 via SSH](#step-2-connect-to-ec2-via-ssh)
- [Step 3: Install Docker](#step-3-install-docker)
- [Step 4: Install Kind and Configure Cluster](#step-4-install-kind-and-configure-cluster)
- [Step 5: Install Kubectl](#step-5-install-kubectl)
- [Step 6: Install Argo CD](#step-6-install-argo-cd)
- [Step 7: Access Argo CD in Browser](#step-7-access-argo-cd-in-browser)

---

## Prerequisites

- AWS Account with permissions to create EC2 instances.
- SSH key pair for EC2 access.
- Basic understanding of Kubernetes and GitOps concepts.

---

## Step 1: Launch EC2 Instance

1. Go to **EC2 Dashboard → Launch Instance**.
2. Configure instance:
   - **Name:** `kubernetes-cluster`
   - **AMI:** `Ubuntu Server 24.04 LTS (64-bit)`
   - **Instance Type:** `c7i-flex.large` (2 vCPU, 4 GiB RAM)
   - **Key Pair:** `devops-live-project-k8s`
   - **Network:** Default VPC/subnet
   - **Auto-assign Public IP:** Enabled
3. Configure Security Group to allow:
   - SSH: `22` from your IP
   - HTTP: `80` from anywhere
   - HTTPS: `443` from anywhere
4. Add storage (default: 15 GiB, gp3)
5. Launch instance.

---

## Step 2: Connect to EC2 via SSH

```bash
chmod 400 devops-live-project-k8s.pem
ssh -i "devops-live-project-k8s.pem" ubuntu@<EC2-Public-DNS>
````

Replace `<EC2-Public-DNS>` with your instance public DNS.

---

## Step 3: Install Docker

```bash
sudo apt-get update
sudo apt-get install -y docker.io
sudo systemctl enable docker
sudo systemctl start docker
docker --version
```

---

## Step 4: Install Kind and Configure Cluster

1. Create a directory for installation scripts:

```bash
mkdir ~/k8s-install && cd ~/k8s-install
```

2. Install Kind:

```bash
# Example script: install_kind.sh
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
kind --version
```

3. Create a 3-node cluster using a config file `config.yml`:

```bash
kind create cluster --config=config.yml --name=my-cluster
kubectl cluster-info --context kind-my-cluster
kubectl get nodes
```

---

## Step 5: Install Kubectl

```bash
# Example script: install_kubectl.sh
curl -LO "https://dl.k8s.io/release/v1.30.0/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
kubectl version --client
```

🎯 `screenshots` :

![alt text](<images/Screenshot from 2025-10-05 17-07-14.png>) 
![alt text](<images/Screenshot from 2025-10-05 17-07-36.png>) 
![alt text](<images/Screenshot from 2025-10-05 17-08-07.png>) 
![alt text](<images/Screenshot from 2025-10-05 17-08-34.png>)