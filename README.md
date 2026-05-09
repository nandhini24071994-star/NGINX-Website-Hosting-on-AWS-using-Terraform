# NGINX Website Hosting on AWS using Terraform

## Project Overview
This project demonstrates automated provisioning of AWS infrastructure using Terraform to host a website with NGINX on an EC2 instance.

The infrastructure setup includes automated compute provisioning, web server installation, networking configuration, and website deployment using Infrastructure as Code (IaC).

## Features
- Automated AWS infrastructure provisioning using Terraform
- Deployed and configured NGINX web server on EC2
- Hosted a static website using NGINX
- Configured networking and security settings
- Improved infrastructure consistency and automation
- Managed infrastructure code using Git and GitHub

## AWS Services Used
- Amazon EC2
- AWS VPC
- Security Groups
- AWS IAM

## Terraform Concepts Implemented
- EC2 Provisioning
- User Data Scripts
- Infrastructure Automation
- Terraform Variables
- State Management

## Project Structure
- `main.tf` – Main infrastructure configuration
- `variables.tf` – Variable declarations
- `outputs.tf` – Output values
- `README.md` – Project documentation
- `.gitignore` – Prevents Terraform generated files from being pushed

## Terraform Workflow
1. Initialize Terraform
   terraform init

2. Validate Terraform Configuration
   terraform validate

3. Preview Infrastructure Changes
   terraform plan

4. Apply Infrastructure
   terraform apply

5. Destroy Infrastructure
   terraform destroy

## Key Learning Outcomes
- Hands-on experience with Terraform automation
- Automated NGINX deployment on AWS EC2
- Infrastructure provisioning using Infrastructure as Code (IaC)
- Web hosting and cloud infrastructure management

## Tools & Technologies
- Terraform
- AWS
- NGINX
- Git
- GitHub

