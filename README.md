# Terraform Docker Nginx

A Terraform-based Infrastructure as Code (IaC) project that automates the deployment of an Nginx Docker container.

## Overview

This project demonstrates how Terraform can be used to manage Docker infrastructure through code. Terraform provisions the Nginx Docker image and creates a running container automatically.

## Technologies Used

- Terraform
- Docker
- Nginx

## Architecture

```
Terraform
    |
    ↓
Docker Provider
    |
    ↓
Nginx Docker Image
    |
    ↓
Nginx Container
    |
    ↓
Browser Access
```

## Features

- Configured Docker provider with Terraform
- Automated Nginx image provisioning
- Automated Docker container creation
- Port mapping configuration
- Infrastructure management using Terraform lifecycle commands

## Project Structure

```
terraform_docker_nginx/
│
├── main.tf
├── README.md
└── .gitignore
```

## Terraform Commands Used

Initialize Terraform:

```bash
terraform init
```

Validate configuration:

```bash
terraform validate
```

Preview changes:

```bash
terraform plan
```

Create infrastructure:

```bash
terraform apply
```

Remove infrastructure:

```bash
terraform destroy
```

## Result

Successfully deployed an Nginx Docker container using Terraform and accessed the application through the browser.

## Skills Learned

- Infrastructure as Code (IaC)
- Terraform Providers and Resources
- Docker Container Automation
- Terraform Workflow Management
- Infrastructure Provisioning