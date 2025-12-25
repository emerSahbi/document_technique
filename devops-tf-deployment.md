# Technical Installation Guide: devops-tf-deployment

This document provides a technical guide on how to deploy the CyberRangeCZ Platform to OpenStack or AWS clouds using `devops-tf-deployment`. This project leverages OpenTofu (or Terraform) to provision and manage the cloud infrastructure required for the platform.

## Overview

`devops-tf-deployment` is a comprehensive set of OpenTofu (Terraform) configurations designed for a staged deployment of the CyberRangeCZ Platform. It separates the infrastructure into logical layers: base cloud resources (VMs, networking, Kubernetes cluster) and the platform's application services (Helm deployments). This project aims to provide reproducible and scalable deployments across supported cloud environments.

## Prerequisites

### General Requirements

*   **OpenTofu**: Install OpenTofu (at least v1.8.0) on your local machine:
    ```bash
    snap install opentofu --classic
    ```
    (Or follow the official OpenTofu installation guide for your OS.)
*   **Git**: For cloning the repository.
*   **Cloud Provider CLI (Optional but Recommended)**: The OpenStack CLI or AWS CLI can be useful for managing application credentials and verifying resources.

### Cloud-Specific Requirements

#### OpenStack Deployment

*   **Supported OpenStack Releases**: Train to Yoga (may work on newer releases).
*   **Required OpenStack Components**: Nova, Neutron (with user-defined networking and floating IP addresses), Keystone.
*   **Additional Resources**: Two available floating IP addresses, and an OpenStack router with internet access.
*   **Application Credentials**: Obtain [OpenStack Application Credentials](https://docs.openstack.org/keystone/yoga/user/application_credentials.html) with sufficient permissions to create resources.

#### AWS Deployment

*   **AWS Account**: An active AWS account.
*   **VPC Limits**: Ensure your account has sufficient VPC limits to create:
    *   1 VPC per CyberRangeCZ Platform deployment.
    *   2 service VPCs per built sandbox.
    *   Additional VPCs equal to the number of networks defined in the sandbox topology per built sandbox.
*   **IAM User**: Create a dedicated IAM user with the following policies attached:
    *   `IAM-EC2.md` (details in the `tf-aws-base/IAM-EC2.md` file).
    *   `IAM.md` (details in the `tf-aws-base/IAM.md` file).
    *   Generate an Access Key for this user; these credentials will be used for authentication.

## Deployment Steps

The deployment consists of two main phases: first, deploying the base cloud resources, and second, deploying the CyberRangeCZ Platform Helm applications.

### 1. Clone the Repository

```bash
git clone https://github.com/cyberrangecz/devops-tf-deployment.git
cd devops-tf-deployment
```

### 2. Deploy Base Cloud Resources

#### Option A: Deploying on OpenStack

1.  **Source OpenStack Credentials**: Before running OpenTofu, source your OpenStack application credentials:
    ```bash
    source /path/to/app-cred-<name>-openrc.sh
    ```
2.  **Navigate to OpenStack Base Module**:
    ```bash
    cd tf-openstack-base
    ```
3.  **Configure `deployment.tfvars`**:
    *   Create `deployment.tfvars` from the template:
        ```bash
        cp tfvars/deployment.tfvars-template tfvars/deployment.tfvars
        ```
    *   Edit `tfvars/deployment.tfvars` and set `external_network_name` to the name of your OpenStack external network.
    *   If using flavors provided by the cloud provider (not creating new ones), also configure `kubernetes_cluster_flavor_name` and `proxy_flavor_name` in `tfvars/vars-base.tfvars`.
4.  **Initialize OpenTofu**:
    ```bash
    tofu init
    ```
5.  **Apply OpenTofu Configuration**:
    *   **With flavors (for private clouds with admin credentials)**:
        ```bash
        tofu apply -var-file tfvars/deployment.tfvars -var-file tfvars/vars-all.tfvars
        ```
    *   **Without flavors (for public clouds or non-admin credentials)**:
        ```bash
        tofu apply -var-file tfvars/deployment.tfvars -var-file tfvars/vars-base.tfvars
        ```
6.  Note down the `cluster_ip` and `kubernetes_api_url` outputs; these will be needed for the next step.

#### Option B: Deploying on AWS

1.  **Navigate to AWS Base Module**:
    ```bash
    cd tf-aws-base
    ```
2.  **Configure `.env` file**:
    *   Create `.env` from the template: `cp .env-template .env`
    *   Edit `.env` and fill in your AWS Access Key ID and Secret Access Key for the dedicated IAM user.
    *   Source the `.env` file: `source .env`
3.  **Initialize OpenTofu**:
    ```bash
    tofu init
    ```
4.  **Apply OpenTofu Configuration**:
    ```bash
    tofu apply
    ```
5.  **Navigate to AWS Kubernetes Base Module**:
    ```bash
    cd ../tf-aws-kube-base
    ```
6.  **Configure `.env` file**:
    *   Create `.env` from the template: `cp .env-template .env`
    *   Edit `.env` and fill in your AWS Access Key ID and Secret Access Key.
    *   Source the `.env` file: `source .env`
7.  **Configure `deployment.tfvars`**:
    *   Create `deployment.tfvars` from the template: `cp tfvars/deployment.tfvars-template tfvars/deployment.tfvars`
    *   Edit `tfvars/deployment.tfvars` and set `account_id` to your AWS account ID.
8.  **Initialize OpenTofu**:
    ```bash
    tofu init
    ```
9.  **Apply OpenTofu Configuration**:
    ```bash
    tofu apply -var-file tfvars/deployment.tfvars
    ```

### 3. Deploy CyberRangeCZ Platform Helm Applications

After the base cloud resources and Kubernetes cluster are deployed, you can deploy the CyberRangeCZ Platform applications using the `tf-head-services` module.

1.  **Navigate to Head Services Module**:
    ```bash
    cd tf-head-services
    ```
2.  **Configure `deployment.tfvars`**:
    *   Create `deployment.tfvars` from the appropriate template (`deployment.tfvars-os-template` for OpenStack or `deployment.tfvars-aws-template` for AWS).
        ```bash
        cp tfvars/deployment.tfvars-os-template tfvars/deployment.tfvars # For OpenStack
        # OR
        # cp tfvars/deployment.tfvars-aws-template tfvars/deployment.tfvars # For AWS
        ```
    *   Edit `tfvars/deployment.tfvars` and set the **required variables**:
        *   `acme_contact`: Let's Encrypt contact email.
        *   `gen_user_count`: Number of local OIDC users to generate.
        *   `head_host`: FQDN or IP of the CyberRangeCZ Platform portal (use `cluster_ip` output from base deployment).
        *   `users`: Map of OIDC user accounts (uncomment example section and fill).
    *   **For OpenStack**: Also set `application_credential_id`, `application_credential_secret`, `head_ip`, `kubernetes_api_url`, `os_auth_url`.
    *   **For AWS**: Also set `aws_config` map.
3.  **Initialize OpenTofu**:
    ```bash
    tofu init
    ```
4.  **Apply OpenTofu Configuration**:
    ```bash
    tofu apply -var-file tfvars/deployment.tfvars
    ```

## What the Project Does:

The `devops-tf-deployment` project orchestrates a multi-stage cloud infrastructure deployment:
*   **Cloud Base Resource Provisioning**: Creates VPCs, subnets, security groups, Kubernetes clusters (K3s), and other foundational components on either OpenStack or AWS.
*   **CyberRangeCZ Platform Deployment**: Installs the CyberRangeCZ Platform microservices and supporting applications as Helm charts onto the provisioned Kubernetes cluster.
*   **Automated Configuration**: Uses OpenTofu/Terraform variables and outputs to dynamically configure interconnected resources and applications.
*   **Modular Approach**: Separates concerns into distinct Terraform modules for better organization and reusability.
