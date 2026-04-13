# EKS Ingress Controller Setup Guide

This guide describes how to set up the AWS Load Balancer Controller for ingress on an Amazon EKS cluster.

> IMPORTANT: Replace all placeholders in CAPS inside angle brackets (for example <REGION>, <CLUSTER_NAME>, <AWS_ACCOUNT_ID>, <VPC_ID>) with your real values before running any command.

## Overview

Steps covered:
- Check versions of AWS CLI, kubectl, eksctl, and Helm
- Install required tools
- Configure OIDC provider and IAM policy
- Create the controller service account with IAM policy attachment
- Install cert-manager
- Install AWS Load Balancer Controller using Helm
- Verify installation and troubleshoot as needed

## 1. Check Tool Versions

```bash
aws --version
kubectl version --client
eksctl version
helm version
```

If Helm is not installed:

```bash
curl https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3 | bash
helm version
```

Verify Kubernetes cluster access:

```bash
kubectl get nodes
```

**Note:** Tool installation and version checks are typically done once per user/machine.

## 2. OIDC Provider and IAM Policy Setup

Associate the IAM OIDC provider with the cluster:

```bash
eksctl utils associate-iam-oidc-provider \
--region <REGION> \
--cluster <CLUSTER_NAME> \
--approve
```

Verify the OIDC issuer:

```bash
aws eks describe-cluster \
--name <CLUSTER_NAME> \
--query "cluster.identity.oidc.issuer"
```

Download the AWS Load Balancer Controller IAM policy document:

```bash
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/main/docs/install/iam_policy.json
```

Create the IAM policy:

```bash
aws iam create-policy \
--policy-name AWSLoadBalancerControllerIAMPolicy \
--policy-document file://iam_policy.json
```

Retrieve the policy ARN:

```bash
aws iam list-policies \
--query "Policies[?PolicyName=='AWSLoadBalancerControllerIAMPolicy'].Arn" \
--output text
```

**Note:** The IAM OIDC provider association is done once per EKS cluster; the IAM policy itself is created once per AWS account and can be reused across clusters.


## 3. Create IAM Service Account

Create the AWS Load Balancer Controller service account and attach the IAM policy:

```bash
eksctl create iamserviceaccount \
--cluster <CLUSTER_NAME> \
--namespace kube-system \
--name aws-load-balancer-controller \
--attach-policy-arn arn:aws:iam::<AWS_ACCOUNT_ID>:policy/AWSLoadBalancerControllerIAMPolicy \
--region <REGION> \
--approve
```

Verify the service account:

```bash
kubectl get sa aws-load-balancer-controller -n kube-system
```

**Note:** The IAM service account is created once per EKS cluster.


## 4. Install cert-manager

Install cert-manager for TLS certificate management:

```bash
kubectl apply \
--validate=false \
-f https://github.com/jetstack/cert-manager/releases/download/v1.13.5/cert-manager.yaml
```

Verify cert-manager:

```bash
kubectl get pods -n cert-manager
```

**Note:** cert-manager needs to be installed once per EKS cluster.


## 5. Install AWS Load Balancer Controller

Add the AWS EKS Helm repository:

```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update
```

Install the controller:

```bash
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
--set clusterName=<CLUSTER_NAME> \
--set serviceAccount.create=false \
--set serviceAccount.name=aws-load-balancer-controller \
--namespace kube-system
```

Or install with region and VPC ID:

```bash
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
-n kube-system \
--set clusterName=<CLUSTER_NAME> \
--set serviceAccount.create=false \
--set serviceAccount.name=aws-load-balancer-controller \
--set region=<REGION> \
--set vpcId=<VPC_ID>
```

Get the cluster VPC ID:

```bash
aws eks describe-cluster \
--name <CLUSTER_NAME> \
--query "cluster.resourcesVpcConfig.vpcId"
```

**Note:** Adding the Helm repo is done once per machine; installing the AWS Load Balancer Controller is done once per EKS cluster.


## 6. Verify Installation

Verify the controller pods:

```bash
kubectl get pods -n kube-system
```

**Note:** Verification should be performed after installation on each EKS cluster.

## 7. Debugging

Check all pods across namespaces:

```bash
kubectl get pods -A
```

Check the controller status:

```bash
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-load-balancer-controller
```

Check controller logs:

```bash
kubectl logs -n kube-system -l app.kubernetes.io/name=aws-load-balancer-controller
```

Inspect deployment and service resources (example namespace `dev`):

```bash
kubectl describe deployment auth-service -n dev
kubectl describe service nginx-service -n dev
```

Inspect the ingress resource:

```bash
kubectl describe ingress nginx-ingress -n dev
kubectl get ingress nginx-ingress -n dev
kubectl get events -n dev
```

Check load balancer status in the AWS console under EC2 > Load Balancers.
