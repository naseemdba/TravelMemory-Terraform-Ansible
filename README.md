https://github.com/naseemdba/TravelMemory-Terraform-Ansible

# Travel Memory Application Deployment using Terraform and Ansible
## Project Overview

Travel Memory is a cloud-hosted web application that allows users to store and manage travel experiences, memories, and stories. This project demonstrates Infrastructure as Code (IaC) and configuration management practices using Terraform and Ansible on AWS.

The solution provisions a complete AWS infrastructure environment and deploys the Travel Memory application consisting of:

- Frontend Web Application
- Backend API Service
- MongoDB Database
- AWS Networking Components
- Automated Infrastructure Provisioning using Terraform
- Automated Configuration Management using Ansible

---

# Architecture Overview

```text
Internet Users
       |
       |
Internet Gateway
       |
Public Subnet (10.0.1.0/24)
       |
+---------------------+
| Web EC2 Instance    |
| Travel Memory App   |
+---------------------+
       |
       |
Security Group Rules
       |
Private Subnet (10.0.2.0/24)
       |
+---------------------+
| MongoDB EC2 Server  |
+---------------------+
       |
NAT Gateway
       |
Internet Access for Updates
```

---

# Technologies Used

## Infrastructure

- AWS EC2
- AWS VPC
- AWS Internet Gateway
- AWS NAT Gateway
- AWS Route Tables
- AWS Security Groups
- AWS IAM Roles
- AWS Elastic IP

## Automation

- Terraform
- Ansible

## Application

- React Frontend
- Node.js Backend
- MongoDB

## Source Control

- Git
- GitHub

---

# AWS Resources Provisioned

## VPC

| Resource | Value |
|-----------|--------|
| VPC Name | travelmemory-vpc |
| CIDR Block | 10.0.0.0/16 |

---

## Public Subnet

| Resource | Value |
|-----------|--------|
| Name | public-subnet |
| CIDR Block | 10.0.1.0/24 |
| Availability Zone | us-east-1a |

---

## Private Subnet

| Resource | Value |
|-----------|--------|
| Name | private-subnet |
| CIDR Block | 10.0.2.0/24 |
| Availability Zone | us-east-1b |

---

## Compute Instances

### Web Server

| Property | Value |
|----------|--------|
| Instance Type | t2.micro |
| Name | travelmemory-web |
| Public Access | Enabled |

### Database Server

| Property | Value |
|----------|--------|
| Instance Type | t2.micro |
| Name | travelmemory-db |
| Public Access | Disabled |
| Location | Private Subnet |

---

# Network Components

## Internet Gateway

- travelmemory-igw
- Provides public internet access to the web server.

## NAT Gateway

- travelmemory-nat
- Allows private subnet instances to access external repositories for updates and package downloads.

## Route Tables

### Public Route Table
- Connected to Internet Gateway
- Associated with Public Subnet

### Private Route Table
- Connected to NAT Gateway
- Associated with Private Subnet

---

# Security Configuration

## Web Security Group

Allowed Inbound Ports:

| Port | Protocol | Purpose |
|--------|----------|----------|
| 22 | SSH | Administration |
| 80 | HTTP | Web Application |
| 443 | HTTPS | Secure Access |
| 3000 | React Application |
| 5000 | Backend API |

Outbound:
- All traffic allowed

---

## Database Security Group

Allowed Inbound Ports:

| Port | Source | Purpose |
|--------|----------|----------|
| 22 | 10.0.1.0/24 | SSH from Web Tier |
| 27017 | Web Security Group | MongoDB |

Outbound:
- All traffic allowed

---

# Terraform Implementation

Terraform was used to provision the complete AWS infrastructure.

## Terraform Commands

### Initialize

```bash
terraform init
```

### Validate

```bash
terraform validate
```

### Plan

```bash
terraform plan
```

### Apply

```bash
terraform apply
```

Terraform validation completed successfully and infrastructure resources were created without errors.

---

# Deployed Infrastructure Summary

Resources Created:

- VPC
- Public Subnet
- Private Subnet
- Internet Gateway
- NAT Gateway
- Elastic IP
- Route Tables
- Security Groups
- IAM Role
- IAM Instance Profile
- Web EC2 Instance
- Database EC2 Instance

Total Resources Created:

- 16 Resources Added
- 0 Changed
- 0 Destroyed

---

# Ansible Configuration

Ansible was used after Terraform provisioning to:

- Configure EC2 servers
- Install required software
- Configure MongoDB
- Deploy application components
- Standardize server configuration

### Example Execution

```bash
ansible-playbook playbook.yml -i inventory.ini
```

---

# Git Repository

Project source code was maintained and version controlled using Git and GitHub.

Repository Structure:

```text
TravelMemory-Terraform-Ansible
│
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── terraform.tfvars
│
├── ansible/
│   ├── inventory.ini
│   ├── playbook.yml
│   └── roles/
│
├── frontend/
│
├── backend/
│
└── README.md
```

---

# Application Verification

## Infrastructure Validation

Verified successfully:

- Terraform Validate
- Terraform Plan
- Terraform Apply
- EC2 Instances Running
- Route Tables Created
- Security Groups Applied
- NAT Gateway Operational
- Internet Gateway Connected

---

## Frontend Validation

The Travel Memory application was successfully accessed through the browser.

Verified Features:

- Home Page Loading
- Experience Creation
- Memory Storage
- User Interface Functionality

---

# Screenshots Included

The repository includes deployment evidence for:

- Terraform Validation
- Terraform Plan
- Terraform Apply
- Terraform Outputs
- AWS EC2 Instances
- Security Groups
- Internet Gateway
- NAT Gateway
- Route Tables
- GitHub Repository
- Travel Memory Frontend
- Travel Experience Creation

---

# Learning Outcomes

This project demonstrates practical experience with:

- Infrastructure as Code (Terraform)
- Configuration Management (Ansible)
- AWS Networking
- EC2 Deployment
- MongoDB Hosting
- Security Group Management
- GitHub Version Control
- Full Stack Application Deployment
- Cloud Infrastructure Automation

---

# Future Improvements

- Application Load Balancer (ALB)
- Auto Scaling Group
- AWS RDS MongoDB Alternative
- SSL Certificate with ACM
- Route53 DNS
- CI/CD Pipeline using GitHub Actions
- Docker Containerization
- Kubernetes Deployment (EKS)
- Monitoring with CloudWatch

---

# Author
Naseem Sheikh
--
Project Status: Successfully Deployed and Tested
