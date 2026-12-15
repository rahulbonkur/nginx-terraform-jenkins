<div align="center">

<img src="https://capsule-render.vercel.app/api?type=slice&height=245&section=header&text=CLOUD%20PORTFOLIO%20DEPLOYMENT&fontSize=32&fontColor=ffffff&fontAlignY=40&desc=AWS%20%E2%80%A2%20TERRAFORM%20%E2%80%A2%20JENKINS&descSize=13&descAlignY=60&animation=fadeIn&color=0:071b18,35:10b981,70:06b6d4,100:a3e635&stroke=10b981&strokeWidth=1" width="100%" alt="CLOUD PORTFOLIO DEPLOYMENT"/>

[![SOURCE](https://img.shields.io/badge/SOURCE%20CODE-0b1020?style=for-the-badge&logo=github&logoColor=a3e635)](https://github.com/rahulbonkur/nginx-terraform-jenkins) &nbsp; [![ENGINEER](https://img.shields.io/badge/ENGINEER-RAHUL%20BONKUR-111827?style=for-the-badge&logo=github&logoColor=10b981)](https://github.com/rahulbonkur)

</div>

---

![AWS](https://img.shields.io/badge/Cloud-AWS-232F3E?logo=amazonaws&logoColor=white)
![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform&logoColor=white)
![Jenkins](https://img.shields.io/badge/CI%2FCD-Jenkins-D24939?logo=jenkins&logoColor=white)
![Nginx](https://img.shields.io/badge/Web_Server-Nginx-009639?logo=nginx&logoColor=white)

This project automates the provisioning of an AWS web server and deployment of a portfolio website using Terraform and Jenkins.

## Architecture

```mermaid
flowchart TD
    A[Git push] --> B[Jenkins pipeline]
    B --> C[Terraform init]
    C --> D[Terraform validate]
    D --> E[Terraform plan]
    E --> F[Terraform apply]
    F --> G[VPC and public subnet]
    G --> H[EC2 instance]
    H --> I[User data installs Nginx]
    I --> J[Portfolio website served over HTTP]
```

## Infrastructure

The Terraform configuration defines:

- A VPC with DNS support and hostnames enabled.
- A public subnet and internet gateway.
- A public route table and subnet association.
- A security group for web and SSH access.
- An EC2 instance with a user-data script that installs and enables Nginx and writes the portfolio page.

**AWS region configured in the pipeline:** `ap-south-1` (Mumbai).

## CI/CD pipeline

<details>
<summary>View Jenkins stages</summary>

1. Checkout source code.
2. Initialise Terraform.
3. Validate the configuration.
4. Generate a Terraform plan.
5. Apply the infrastructure configuration.
6. Display Terraform outputs after a successful deployment.

</details>

## Technology stack

| Tool | Role |
|---|---|
| AWS EC2, VPC, subnet, IGW, security groups | Cloud infrastructure |
| Terraform | Infrastructure as Code |
| Jenkins | Pipeline automation |
| Nginx | Web server |
| Linux user data | Instance bootstrap |

## Deploy

Prerequisites: AWS CLI credentials, Terraform CLI, Jenkins with Terraform installed, and an existing EC2 key pair matching the configured key name.

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

Review the plan before applying. The current security group configuration allows SSH from `0.0.0.0/0`; restrict SSH ingress to your trusted IP range before using this beyond a temporary lab. Do not commit private keys or cloud credentials.

## Cleanup

```bash
terraform destroy
```

---
Maintained by **Rahul Bonkur**.
