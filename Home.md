Prerequisites

Before deploying Jira on Kubernetes using Argo CD, make sure you have the following:

📘 Knowledge Requirements

Basic understanding of [Kubernetes concepts](https://kubernetes.io/docs/concepts/overview/what-is-kubernetes/)

Familiarity with the [Helm package manager](https://helm.sh/)


🛠️ Tools & Versions

[kubectl](https://kubernetes.io/docs/tasks/tools/)
 v1.21 or later
(must be compatible with your Kubernetes cluster).

[helm](https://helm.sh/docs/intro/install/)
 v3.3 or later

🏗️ Infrastructure Requirements

Storage

Configured local home and shared home volumes for Jira.

If using a cloud provider, update storage configuration to match your storage class.

Database

A database version that is compatible with the Jira release you plan to deploy.

Refer to Atlassian Supported Platforms
 for details.

Infrastructure Requirements

Storage: Configured shared home and local home volumes for Jira (make use of the files available in storage folder for creating PVC for shared and local home).

Database: A compatible database version supported by the Jira release you are deploying (refer to Atlassian Supported Platforms).
     reference for compatibility: https://confluence.atlassian.com/adminjiraserver/supported-platforms-938846830.html


Note:
This repository is designed for an on-premises Kubernetes cluster. You may need to adjust the configurations to match your own Kubernetes environment.

Since this setup does not rely on a cloud storage provider, the required volumes (e.g., shared home and local home) have been manually created. If you are deploying on a cloud-based cluster or a different storage backend, update the volume definitions accordingly.

# step-1:
Installing Argo CD on Kubernetes
1. Create a Namespace for Argo CD
kubectl create namespace argocd

2. Install Argo CD Components

Apply the official Argo CD manifests:

kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml


This installs all the Argo CD components (API server, controller, repo server, UI, etc.).

3. Verify Installation

Check that pods are running:

kubectl get pods -n argocd

4.Configure an Ingress resource for Argo CD to enable browser access via your chosen domain (use the file given ingress folder)

Step 2 — Create Argo CD Application for deploying Jira using Helm

Purpose: Create an Argo CD Application that instructs Argo CD to deploy the Jira Helm chart into your target Kubernetes namespace/cluster, and to manage future updates automatically if desired.

* Adding repositories to Argo CD
Add a Git repository (SSH):
argocd repo add git@github.com:your-org/jira-helm.git --ssh-private-key-path ~/.ssh/id_rsa

* Create the Application
Apply using kubectl:
kubectl apply -f application-git-helm.yaml

