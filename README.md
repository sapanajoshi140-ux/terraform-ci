# Terraform CI/CD with GitHub Actions & AWS OIDC

## Overview

This project demonstrates Infrastructure as Code (IaC) using Terraform with GitHub Actions and AWS OIDC authentication. The infrastructure consists of a simple EC2 instance deployed through Terraform, with automated CI/CD workflows handling planning and deployment.

---

## Architecture

```text
Pull Request
    ↓
Terraform Plan
    ↓
Code Review
    ↓
Merge to Main
    ↓
Terraform Apply
    ↓
AWS EC2 Instance
```

---

## Features

- Terraform Infrastructure as Code
- AWS EC2 provisioning
- Remote state stored in Amazon S3
- GitHub Actions CI/CD
- OIDC authentication
- No AWS access keys stored in GitHub
- Automated Terraform Plan and Apply

---

## Successful GitHub Actions Pipeline

The workflow successfully completed:

- Checkout repository
- Authenticate to AWS using OIDC
- Setup Terraform
- Terraform Init
- Terraform Format Check
- Terraform Validate
- Terraform Plan

<img width="466" height="746" alt="Screenshot 2026-09-08 105438" src="https://github.com/user-attachments/assets/3adc918c-9f72-46cf-89fa-2eb30c4755f2" />


---

## Terraform Plan Result

```text
Plan: 1 to add, 0 to change, 1 to destroy.
```

Terraform detected an AMI change and planned to replace the instance.

---

## Terraform Apply Result

Terraform successfully destroyed and recreated the EC2 instance.

```text
aws_instance.demo: Destroying...
aws_instance.demo: Destruction complete after 11s

aws_instance.demo: Creating...
aws_instance.demo: Creation complete after 56s

Resources: 1 added, 0 changed, 1 destroyed.
```



---
<img width="979" height="294" alt="Screenshot 2026-09-08 105414" src="https://github.com/user-attachments/assets/da1dc95f-2a98-412c-a390-5a5fb6749f9e" />


## Security

AWS authentication is performed using GitHub OIDC.

Benefits:

- No long-lived AWS credentials
- No Access Keys stored in GitHub Secrets
- Temporary credentials via AWS STS
- More secure CI/CD pipeline

---

## Technologies

- Terraform
- AWS EC2
- AWS IAM
- AWS OIDC
- Amazon S3
- GitHub Actions
- Linux

---

## Learning Outcomes

Through this project I learned:

- Terraform state management
- AWS EC2 provisioning
- GitHub Actions workflows
- OIDC-based authentication
- Automated infrastructure deployment
- Infrastructure lifecycle management

---

## Author

**Sapana Joshi**

Bachelor of Computer Technology Student

GitHub: https://github.com/sapanajoshi140-ux
