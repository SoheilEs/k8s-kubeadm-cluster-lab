# Kubernetes Cluster with kubeadm (DevOps Lab)

This project demonstrates how to build a Kubernetes cluster from scratch using kubeadm and Ansible.

## What this project does

- Installs and configures containerd
- Installs Kubernetes components (kubeadm, kubelet, kubectl)
- Initializes a Kubernetes control plane
- Joins worker nodes to the cluster
- Deploys Calico CNI networking plugin

## Cluster Architecture

- 1 Master Node
- 2 Worker Nodes
- containerd as container runtime
- Kubernetes cluster using kubeadm
- Calico for networking

## Requirements

- Ubuntu 20.04+ or newer
- SSH access between nodes
- Root or sudo privileges
- Ansible installed on control machine

## Setup Instructions

### 1. Configure inventory

Edit file:

ansible/inventory/hosts.ini

Example:

[master]
master01 ansible_host=192.168.1.10 ansible_user=root

[workers]
worker01 ansible_host=192.168.1.11 ansible_user=root
worker02 ansible_host=192.168.1.12 ansible_user=root


### 2. Run full cluster setup

ansible-playbook -i ansible/inventory/hosts.ini ansible/playbooks/cluster.yml


## Reset Cluster (if needed)

bash scripts/reset-cluster.sh


## What you learn from this project

- Kubernetes cluster bootstrapping with kubeadm
- Container runtime setup (containerd)
- CNI networking (Calico)
- Infrastructure automation with Ansible
- Real DevOps/SRE cluster lifecycle understanding

## Future Improvements

- High Availability control plane (multi-master)
- Ingress controller (NGINX)
- LoadBalancer (MetalLB)
- Monitoring stack (Prometheus + Grafana)
- GitOps deployment (ArgoCD)

## Author

Soheil Isazade
DevOps Engineer | Backend Developer
