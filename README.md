# terraform-aws-marketplace-oe-patterns-discourse

Terraform module that wraps the [Discourse on AWS by FOSSonCloud](https://aws.amazon.com/marketplace/pp/prodview-nhgzw6qrtwsgo) AWS Marketplace pattern. Deploys a production-ready Discourse forum on AWS by provisioning the published CloudFormation template as a `aws_cloudformation_stack` resource.

> **Important:** You must subscribe to the [Discourse on AWS by FOSSonCloud](https://aws.amazon.com/marketplace/pp/prodview-nhgzw6qrtwsgo) Marketplace product before using this module. The module references the Marketplace-hosted CloudFormation template URL; the subscription gives your account access to the custom AMI referenced inside.

## Deploy with an AI agent

AI coding agents (Claude Code, Codex, Kiro, Cursor and others) can deploy this stack for you. Point your agent at the [deploy guide](https://fossoncloud.com/deploy/discourse/) ([Markdown](https://fossoncloud.com/deploy/discourse/index.md)), or install the [FOSSonCloud agent skill](https://github.com/ordinaryexperts/fossoncloud-agent-skills) and ask: "Install Discourse on AWS". The only step you do yourself is subscribing on AWS Marketplace.

## What gets deployed

- VPC with public and private subnets across two AZs (or bring your own)
- Application Load Balancer with ACM certificate for HTTPS
- Auto Scaling Group running Discourse (via `discourse_docker`)
- Aurora PostgreSQL cluster (multi-AZ)
- ElastiCache Redis cluster
- EFS for Discourse shared storage
- S3 bucket for user uploads
- SES domain identity with Easy DKIM
- Route53 DNS records
- CloudWatch Logs
- AWS Secrets Manager for credentials
- IAM roles with least-privilege permissions

## Usage

```hcl
module "discourse" {
  source = "github.com/ordinaryexperts/terraform-aws-marketplace-oe-patterns-discourse?ref=1.2.0"

  admin_emails                 = "admin@example.com"
  alb_certificate_arn          = "arn:aws:acm:us-east-1:123456789012:certificate/..."
  alb_ingress_cidr             = "0.0.0.0/0"
  dns_hostname                 = "discourse.example.com"
  dns_route53_hosted_zone_name = "example.com"
}
```

## Required variables

- `alb_certificate_arn` — ACM certificate ARN for HTTPS
- `alb_ingress_cidr` — CIDR block allowed to reach the ALB

Plus effectively-required to be useful:

- `admin_emails` — comma-separated emails that get admin access on first registration
- `dns_hostname` — the hostname users will hit
- `dns_route53_hosted_zone_name` — Route 53 zone (without trailing dot) matching the hostname

## Testing

Tests use Terraform's native test framework and deploy a real stack:

```bash
AWS_PROFILE=oe-patterns-test terraform init
AWS_PROFILE=oe-patterns-test terraform fmt -check
AWS_PROFILE=oe-patterns-test terraform validate
AWS_PROFILE=oe-patterns-test terraform test -verbose
```

## See also

- [Pattern source repo (CDK / Packer)](https://github.com/ordinaryexperts/aws-marketplace-oe-patterns-discourse)
- [AWS Marketplace listing](https://aws.amazon.com/marketplace/pp/prodview-nhgzw6qrtwsgo)
- [Upgrade workflow (internal)](https://github.com/ordinaryexperts/aws-marketplace-utilities/blob/main/UPGRADE.md)
