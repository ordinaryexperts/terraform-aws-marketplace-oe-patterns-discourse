# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Terraform module that wraps the [Discourse on AWS by FOSSonCloud](https://aws.amazon.com/marketplace/pp/prodview-nhgzw6qrtwsgo) AWS Marketplace Pattern. The module provisions Discourse infrastructure on AWS by deploying a CloudFormation stack from a pre-built template URL.

**Important:** Users must subscribe to the AWS Marketplace product before using this module:
https://aws.amazon.com/marketplace/pp/prodview-nhgzw6qrtwsgo

## Architecture

The module is a CloudFormation stack wrapper (`main.tf:11`) that:
- Creates a CloudFormation stack using a fixed template URL hosted in S3 (via AWS Marketplace)
- Passes Terraform variables as CloudFormation parameters
- Provisions a complete Discourse deployment including VPC, Aurora PostgreSQL, Redis, EFS, ALB, and Auto Scaling Group
- Supports both creating new infrastructure or using existing VPC/subnets

The infrastructure is defined in the CloudFormation template (not in this repo), but this module provides a Terraform interface to it. The template URL is updated for each new pattern release per the Upgrade Workflow in [aws-marketplace-utilities/UPGRADE.md](https://github.com/ordinaryexperts/aws-marketplace-utilities/blob/main/UPGRADE.md) (Phase 8).

## Common Commands

### Initialize Terraform
```bash
terraform init
```

### Validate and Format
```bash
terraform fmt        # Format code
terraform fmt -check # Check formatting without changes
terraform validate   # Validate configuration
```

### Testing
```bash
terraform test       # Run all tests (uses tests/discourse.tftest.hcl)
```

Tests use Terraform's native test framework with two phases:
1. `setup_tests` - Creates a random prefix for resource naming (tests/setup/main.tf)
2. `provision_discourse` - Deploys the stack with test configuration and validates outputs

### Deploy/Manage
```bash
terraform plan       # Preview changes
terraform apply      # Apply changes
terraform destroy    # Destroy infrastructure
```

## Key Configuration Notes

### Required Variables
- `alb_certificate_arn` - ACM certificate ARN for HTTPS (required)
- `alb_ingress_cidr` - CIDR block to restrict ALB access (required)
- `admin_emails` - comma-separated admin emails (required for initial setup)
- `dns_hostname` / `dns_route53_hosted_zone_name` - DNS config (required)

### VPC Configuration
The module supports two modes:
1. **Create new VPC:** Leave `vpc_id` empty, configure CIDR blocks via `vpc_*_cidr` variables
2. **Use existing VPC:** Set `vpc_id` and `vpc_*_subnet*_id` variables

### Plugin list obsolescence

The `plugin_commands_list` variable historically accepted `discourse-math` and `discourse-cakeday`. Both are now **bundled with Discourse core** and MUST NOT be git-cloned — bootstrap fails with exit 128 if you include them.

### CloudFormation Integration
- Stack timeout: 120 minutes (`main.tf:19-22`)
- Requires `CAPABILITY_NAMED_IAM` capability (`main.tf:16`)
- All Terraform variables map directly to CloudFormation parameters (`main.tf:24-60`)

### Test Account Specifics
The test configuration (`tests/discourse.tftest.hcl`) includes:
- Test domain: `test.patterns.ordinaryexperts.com`
- `ses_create_domain_identity = false` - identity already exists in the test account
- Runs in `oe-patterns-test` AWS account (343218188409)

## CI/CD

GitHub Actions workflow (`.github/workflows/main.yml`) should run on:
- Push to main
- Pull requests to main
- Weekly schedule (to catch upstream marketplace template drift)

Workflow steps: init → fmt check → validate → test
