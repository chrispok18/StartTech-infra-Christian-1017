# StartTech — Infrastructure as Code (Terraform)

> **AltSchool Africa Cloud Engineering — Assessment 3** · infrastructure repo
> Application and pipelines: [StartTech-Christian-1017](https://github.com/chrispok18/StartTech-Christian-1017)

![Architecture](architecture.png)

## Modules
| Module | Creates |
|---|---|
| `networking` | VPC 10.0.0.0/16 · public subnets 10.0.1.0/24, 10.0.2.0/24 · private subnets 10.0.101.0/24, 10.0.102.0/24 · IGW · NAT gateway · route tables |
| `compute` | ALB (:80) + target group (:8080, `/health`) · EC2 security group (8080 from ALB only) · IAM role/instance profile (CloudWatch) · launch template · Auto Scaling Group (min 1, max 2) |
| `cache` | ElastiCache Redis replication group · subnet group · SG allowing 6379 from the API SG only |
| `storage` | Private, versioned, encrypted S3 frontend bucket · CloudFront distribution with **Origin Access Control** · bucket policy that only CloudFront can read |
| `monitoring` | CloudWatch log group `/starttech/prod/backend` |

## How to deploy
```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars   # adjust values
terraform init -backend-config=...             # S3 backend (partial configuration)
terraform plan -out=tfplan && terraform apply tfplan
```
Outputs (ALB DNS, CloudFront domain, bucket names, ASG name) feed the CI/CD secrets in the application repo.

## Cost and teardown
Main costs: NAT gateway, ALB, ElastiCache node, EC2 instances. Empty the S3 buckets, then `terraform destroy`.

## What I would improve
CloudWatch alarms and a dashboard, HTTPS (ACM), a NAT gateway per AZ for production, Redis auth/TLS in transit.

---
**Christian Aryee** · Cloud & DevOps Engineer · [Portfolio](https://chrispok18.github.io) · [LinkedIn](https://linkedin.com/in/caryee) · [Medium](https://medium.com/@chrispok18)
