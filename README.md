<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=260&section=header&text=CLOUD%20PORTFOLIO%20DEPLOYMENT&fontSize=34&fontColor=ffffff&fontAlignY=38&desc=AWS%20%20%E2%80%A2%20%20TERRAFORM%20%20%E2%80%A2%20%20JENKINS&descSize=14&descAlignY=58&animation=twinkling&color=0:050816,18:00e5ff,48:2563eb,78:a855f7,100:090b1a&stroke=00e5ff&strokeWidth=2" width="100%" alt="CLOUD PORTFOLIO DEPLOYMENT"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=16&duration=2800&pause=900&color=00e5ff&center=true&vCenter=true&width=760&lines=AWS%20%20%E2%80%A2%20%20TERRAFORM%20%20%E2%80%A2%20%20JENKINS" alt="Animated project tagline"/>

[![GitHub](https://img.shields.io/badge/OPEN%20SOURCE-0B1020?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rahulbonkur/nginx-terraform-jenkins) [![Profile](https://img.shields.io/badge/ENGINEER-RAHUL%20BONKUR-111827?style=for-the-badge&logo=github&logoColor=00e5ff)](https://github.com/rahulbonkur)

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
