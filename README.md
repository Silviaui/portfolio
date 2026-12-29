# portfolio
Professional DevOps Engineer Portfolio – Google Cloud Platform, Linux, Cloud Infrastructure and Automation.

# Terraform GCP Infrastructure Deployment

![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC)
![Google Cloud](https://img.shields.io/badge/Cloud-GCP-4285F4)
![Ubuntu](https://img.shields.io/badge/OS-Ubuntu-E95420)

## Project Overview

This project demonstrates Infrastructure as Code (IaC)
using Terraform to provision and manage infrastructure
on Google Cloud Platform (GCP).

The infrastructure includes a Compute Engine virtual
machine running Ubuntu, custom VPC networking,
firewall rules, Cloud Storage and optional IAM
role assignments.

The project also references an existing default VPC
network to demonstrate working with both default
and custom networking environments.

## Project Objectives

- Automate cloud infrastructure provisioning.
- Deploy an Ubuntu virtual machine.
- Configure custom VPC networking.
- Reference an existing default VPC.
- Configure restricted firewall access.
- Provision a Cloud Storage bucket.
- Manage IAM permissions using Terraform.
- Practice reusable Infrastructure as Code.

## Technologies Used

| Technology | Purpose |
|---|---|
| Terraform | Infrastructure automation |
| Google Cloud Platform | Cloud infrastructure |
| Compute Engine | Virtual machine deployment |
| Ubuntu 24.04 | Operating system |
| VPC | Network configuration |
| Cloud Storage | Object storage |
| IAM | Identity and access management |
| Git & GitHub | Version control |

## Infrastructure Components

### 1. Compute Engine

Provisioned an Ubuntu virtual machine
using Google Compute Engine.

### 2. VPC Networking

Worked with:
- Existing default VPC.
- Custom VPC network.
- Custom subnet configuration.

### 3. Firewall Rules

Configured an ingress firewall rule
that restricts SSH access to a specified
trusted IP range.

### 4. Cloud Storage

Provisioned a Cloud Storage bucket with:
- Uniform bucket-level access.
- Public access prevention.
- Object versioning.

### 5. IAM

Configured optional project-level IAM
role assignments using Terraform.

## Architecture

Terraform communicates with Google Cloud
Platform to manage the infrastructure.

The deployment includes:

- Compute Engine Ubuntu VM.
- Custom VPC and subnet.
- Existing default VPC reference.
- Restricted SSH firewall rule.
- Cloud Storage bucket.
- Optional IAM role assignments.

## Repository Structure

```text
terraform-gcp-infrastructure/
├── README.md
├── versions.tf
├── provider.tf
├── variables.tf
├── main.tf
├── outputs.tf
├── terraform.tfvars.example
├── .gitignore
└── screenshots/
```

## Prerequisites

- Google Cloud account.
- Google Cloud project.
- Terraform CLI.
- Google Cloud CLI.
- Appropriate Google Cloud IAM permissions.

Enable the required Google Cloud APIs
before deploying the infrastructure:

- Compute Engine API
- Cloud Storage API
- Cloud Resource Manager API

## Configuration

Clone the repository:

```bash
git clone https://github.com/Silviaui/terraform-gcp-infrastructure.git

cd terraform-gcp-infrastructure
```

Authenticate with Google Cloud:

```bash
gcloud auth application-default login
```

Copy the example configuration:

```bash
cp terraform.tfvars.example terraform.tfvars
```

Update the project ID, region, zone,
bucket prefix and trusted SSH CIDR.

## Terraform Workflow

Initialize Terraform:

```bash
terraform init
```

Format the configuration:

```bash
terraform fmt -recursive
```

Validate the configuration:

```bash
terraform validate
```

Review planned changes:

```bash
terraform plan
```

After reviewing the plan and confirming
the resources and costs:

```bash
terraform apply
```

View deployment outputs:

```bash
terraform output
```

Remove the test infrastructure when
it is no longer required:

```bash
terraform destroy
```

## Security Considerations

- Do not commit credentials or private keys.
- Restrict SSH access to trusted IP ranges.
- Apply least-privilege IAM permissions.
- Prevent public access to storage buckets.
- Protect Terraform state files.
- Review planned infrastructure changes
  before applying them.

## Screenshots

Project screenshots will be added here
to demonstrate the infrastructure deployment.

## Key Learning Outcomes

- Infrastructure as Code with Terraform.
- Google Cloud infrastructure provisioning.
- Compute Engine administration.
- VPC and subnet configuration.
- Firewall and network security.
- Cloud Storage management.
- IAM role management.
- Terraform configuration and validation.

## Author

**Silvia**

GitHub: https://github.com/Silviaui

Portfolio: https://silviaui.github.io/portfolio/
