# ⚡ AWS Quick Start Deployment Guide

**Read Time**: 20 minutes | **Deployment Time**: 20-30 minutes

---

## Table of Contents

1. [Before You Start](#before-you-start)
2. [AWS Setup](#aws-setup)
3. [5-Step Deployment](#5-step-deployment)
4. [Verification](#verification)
5. [Useful Commands](#useful-commands)

---

## Before You Start

### Prerequisites Checklist

```
✓ AWS Account created
✓ Access Key ID & Secret Access Key obtained
✓ Terraform installed (version 1.5+)
✓ AWS CLI installed (version 2.x)
✓ Git installed (version 2.x)
✓ ACM certificates created in AWS
✓ Domain name ready (yourdomain.com)
✓ Text editor available (VS Code, nano, vim)
```

### Verify Installations

```bash
terraform --version
# Output: Terraform v1.5.x

aws --version
# Output: aws-cli/2.x.x

git --version
# Output: git version 2.x.x
```

---

## AWS Setup

### Step 1: Create AWS Account & Get Credentials

**If you don't have an AWS account:**
1. Visit https://aws.amazon.com
2. Click "Create an AWS Account"
3. Follow setup wizard
4. Verify email address

**Get your Access Keys:**
1. Login to AWS Console: https://console.aws.amazon.com/
2. Click your account name (top right) → "Security credentials"
3. Click "Access keys" → "Create New Access Key"
4. **SAVE** Access Key ID & Secret Access Key (you won't see secret key again!)

### Step 2: Setup AWS Credentials Locally

**Method A: AWS CLI (RECOMMENDED)**

```bash
aws configure

# When prompted, enter:
AWS Access Key ID [None]: YOUR_ACCESS_KEY_ID
AWS Secret Access Key [None]: YOUR_SECRET_ACCESS_KEY
Default region name [None]: ap-south-1
Default output format [None]: json

# Verify setup
aws sts get-caller-identity
# Should show your AWS Account ID
```

**Method B: Environment Variables**

```bash
export AWS_ACCESS_KEY_ID="YOUR_ACCESS_KEY_ID"
export AWS_SECRET_ACCESS_KEY="YOUR_SECRET_ACCESS_KEY"
export AWS_DEFAULT_REGION="ap-south-1"

# Verify
aws sts get-caller-identity
```

**Method C: Credentials File**

```bash
# Edit ~/.aws/credentials
nano ~/.aws/credentials

# Add:
[default]
aws_access_key_id = YOUR_ACCESS_KEY_ID
aws_secret_access_key = YOUR_SECRET_ACCESS_KEY
```

### Step 3: Create ACM Certificates

**You MUST create these certificates before deployment:**

```bash
# Certificate for ALB (ap-south-1)
aws acm request-certificate \
  --domain-name yourdomain.com \
  --subject-alternative-names api.yourdomain.com broker.yourdomain.com partner.yourdomain.com \
  --validation-method DNS \
  --region ap-south-1

# Certificate for CloudFront (must be in us-east-1)
aws acm request-certificate \
  --domain-name yourdomain.com \
  --subject-alternative-names "*.yourdomain.com" \
  --validation-method DNS \
  --region us-east-1

# Go to AWS Console → ACM → Certificates
# Validate each certificate using DNS method
# Copy ARNs and save them
```

**Get Certificate ARNs:**
```bash
# List certificates
aws acm list-certificates --region ap-south-1
aws acm list-certificates --region us-east-1

# Copy the ARNs you'll need them in terraform.tfvars
```

### ⚠️ CRITICAL: AWS Credentials Security

**IMPORTANT:**
- ✅ Credentials stored in `~/.aws/credentials` (LOCAL, SECURE)
- ✅ AWS CLI automatically uses these credentials
- ❌ NEVER put credentials in `terraform.tfvars`
- ❌ NEVER commit credentials to git
- ❌ NEVER share credentials in messages/emails

---

## 5-Step Deployment

### Step 1: Prepare Working Directory

```bash
# Create project folder
mkdir -p ~/projects/algo-trading
cd ~/projects/algo-trading

# Clone or download package
git clone https://github.com/your-org/algo-trading-platform.git .
# OR
# Download and extract ZIP file

# Verify structure
ls -la
# Should show: terraform/, docs/, scripts/, README.md, etc.
```

### Step 2: Customize terraform.tfvars

```bash
# Open configuration file
nano terraform/terraform.tfvars

# Required changes (MUST DO):
web_domain = "yourdomain.com"                    # Your domain
db_password = "YourSecurePassword123!"           # Strong password (8+ chars)
certificate_arn_ap_south_1 = "arn:aws:acm:ap-south-1:..."
certificate_arn_us_east_1 = "arn:aws:acm:us-east-1:..."
ops_email = "devops@yourcompany.com"             # Notification email

# Optional changes (edit if needed):
app_name = "algo-trading"
environment = "prod"
ecs_desired_capacity = 5                         # Number of running tasks
instance_type_large = "c6g.xlarge"               # EC2 instance type
cloudwatch_log_retention_days = 7                # Log retention (3, 7, 14, 30)

# Save file (Ctrl+O, Enter, Ctrl+X in nano)
```

**Example terraform.tfvars:**

```hcl
# AWS Configuration
aws_region = "ap-south-1"
app_name   = "algo-trading"
environment = "prod"

# Domain & Certificates (REQUIRED)
web_domain = "example.com"
certificate_arn_ap_south_1 = "arn:aws:acm:ap-south-1:123456789012:certificate/abcd-1234-efgh-5678"
certificate_arn_us_east_1  = "arn:aws:acm:us-east-1:123456789012:certificate/ijkl-9999-mnop-8888"

# Database (REQUIRED)
db_password = "MySecurePassword123!"
db_username = "admin"
db_name     = "tradingdb"

# Operations (REQUIRED)
ops_email = "devops@example.com"

# Scaling
ecs_desired_capacity = 5
ecs_min_capacity     = 3
ecs_max_capacity     = 8

# Monitoring
cloudwatch_log_retention_days = 7
enable_detailed_metrics       = true

# Tags
tags = {
  Project     = "algo-trading"
  Environment = "production"
  ManagedBy   = "Terraform"
  Owner       = "platform-team"
}
```

### Step 3: Initialize Terraform

```bash
cd terraform/

# Initialize Terraform
terraform init

# Output should show:
# Initializing the backend...
# Initializing modules...
# Terraform has been successfully initialized!

# Validate configuration
terraform validate

# Output should show:
# Success! The configuration is valid.

# Format code (optional but recommended)
terraform fmt -recursive
```

### Step 4: Review Deployment Plan

```bash
# Create execution plan
terraform plan -out=tfplan

# Output shows all resources that will be created
# Review carefully and check:
# ✓ Number of resources (~50)
# ✓ Service configurations
# ✓ No errors or warnings
# ✓ Region is ap-south-1
```

**Plan Output Example:**

```
Terraform will perform the following actions:

  # module.vpc.aws_vpc.main will be created
  + resource "aws_vpc" "main" {
      + id                           = (known after apply)
      + cidr_block                   = "10.0.0.0/16"
      + ...
    }

  # module.rds.aws_db_instance.main will be created
  + resource "aws_db_instance" "main" {
      + id                           = (known after apply)
      + identifier                   = "algo-trading-db"
      + ...
    }

  ... (many more resources) ...

Plan: 50 to add, 0 to change, 0 to destroy.

Saved the plan to: tfplan
```

### Step 5: Deploy Infrastructure

```bash
# Apply the plan
terraform apply tfplan

# This takes 20-30 minutes
# DO NOT interrupt the process!

# Output shows progress:
# module.vpc.aws_vpc.main: Creating...
# module.vpc.aws_vpc.main: Creation complete after 2s
# module.rds.aws_db_instance.main: Creating...
# ... (many more resources) ...
# Apply complete! Resources: 50 added, 0 changed, 0 destroyed.
```

**What happens during deployment:**

```
Time    Activity
0-2min  VPC, subnets, security groups created
2-5min  Database created (longest single step)
5-10min ECS cluster and services launched
10-15min Load balancer and CloudFront configured
15-20min Lambda functions and monitoring setup
20-30min Final configurations and testing
```

---

## Verification

### Step 1: Check Outputs

```bash
# Display all outputs
terraform output

# Output shows:
# alb_dns_name = "algo-trading-alb-123456.ap-south-1.elb.amazonaws.com"
# api_endpoint = "https://api.yourdomain.com"
# ecs_cluster_name = "algo-trading-prod"
# rds_endpoint = "algo-trading-db.xxxxx.ap-south-1.rds.amazonaws.com"
# ... more outputs ...

# Save outputs to file
terraform output -json > outputs.json
```

### Step 2: Verify in AWS Console

**Check EC2 Instances:**
```bash
aws ec2 describe-instances --region ap-south-1 | grep InstanceType

# Should show 9 instances of various types
```

**Check RDS Database:**
```bash
aws rds describe-db-instances --region ap-south-1

# Should show 1 running database instance
```

**Check ECS Cluster:**
```bash
aws ecs describe-clusters --cluster algo-trading-prod --region ap-south-1

# Should show cluster status as ACTIVE
```

### Step 3: Test Endpoints

```bash
# Test API endpoint (wait for DNS propagation, ~5-10 minutes)
curl -I https://api.yourdomain.com

# Expected response:
# HTTP/2 200
# Server: ...
```

### Step 4: Check CloudWatch Logs

```bash
# View real-time logs
aws logs tail /ecs/algo-trading-prod/api-service --follow

# Shows container logs as they're generated
```

### Step 5: Verify Security

```bash
# Check security groups
aws ec2 describe-security-groups --region ap-south-1 --filters "Name=tag:Name,Values=algo-trading*"

# Check encryption
aws rds describe-db-instances --region ap-south-1 --query 'DBInstances[0].StorageEncrypted'
# Should return: true

# Check VPC setup
aws ec2 describe-vpcs --region ap-south-1 --filters "Name=cidr-block,Values=10.0.0.0/16"
```

---

## Useful Commands

### Terraform Commands

```bash
# Show current state
terraform state list

# Show specific resource
terraform state show 'module.rds.aws_db_instance.main'

# Refresh state (sync with AWS)
terraform refresh

# Output specific value
terraform output alb_dns_name

# Format code
terraform fmt -recursive

# Destroy infrastructure (WARNING!)
terraform destroy

# Destroy specific resource
terraform destroy -target='module.rds.aws_db_instance.main'
```

### AWS CLI Commands

```bash
# Check credentials
aws sts get-caller-identity

# List all instances
aws ec2 describe-instances --region ap-south-1

# Check instance status
aws ec2 describe-instance-status --region ap-south-1

# List RDS instances
aws rds describe-db-instances --region ap-south-1

# Get RDS endpoint
aws rds describe-db-instances --query 'DBInstances[0].Endpoint.Address'

# List ECS clusters
aws ecs list-clusters --region ap-south-1

# List ECS services
aws ecs list-services --cluster algo-trading-prod --region ap-south-1

# Get ECS service details
aws ecs describe-services --cluster algo-trading-prod --services api-service

# View logs
aws logs tail /ecs/algo-trading-prod --follow

# Filter logs
aws logs filter-log-events --log-group-name /ecs/algo-trading-prod --query 'events[*].message'

# Get cost estimate
aws ce get-cost-and-usage \
  --time-period Start=2024-01-01,End=2024-01-31 \
  --granularity MONTHLY \
  --metrics UnblendedCost
```

### SSH into EC2 Instance

```bash
# Get instance ID
INSTANCE_ID=$(aws ec2 describe-instances \
  --filters Name=tag:Name,Values=algo-trading \
  --query 'Reservations[0].Instances[0].InstanceId' \
  --output text)

# SSH into instance (if you have key pair)
ssh -i ~/your-key.pem ec2-user@$INSTANCE_ID
```

### Database Commands

```bash
# Get database endpoint
aws rds describe-db-instances \
  --query 'DBInstances[0].Endpoint.Address' \
  --output text

# Connect to database (requires psql installed)
psql -h <endpoint> -U admin -d tradingdb

# Create database backup
aws rds create-db-snapshot \
  --db-instance-identifier algo-trading-db \
  --db-snapshot-identifier algo-trading-backup-$(date +%Y%m%d)

# List snapshots
aws rds describe-db-snapshots

# Restore from snapshot
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier algo-trading-db-restore \
  --db-snapshot-identifier algo-trading-backup-20240624
```

---

## Quick Troubleshooting

**Q: terraform init fails**
```
A: Check AWS credentials
aws sts get-caller-identity
# If error, run: aws configure
```

**Q: Certificate not found error**
```
A: Create certificate first
aws acm request-certificate \
  --domain-name yourdomain.com \
  --region ap-south-1
# Wait for validation and get ARN
```

**Q: terraform apply fails**
```
A: Review error message carefully
terraform plan -out=tfplan  # Get more details
# Check: domain, certificates, permissions
```

**Q: Endpoint not responding**
```
A: Wait for DNS propagation (5-10 minutes)
curl -I https://api.yourdomain.com
# Check in AWS Console if ALB is healthy
```

**Q: How to scale up/down?**
```
A: Edit terraform.tfvars
ecs_desired_capacity = 6  # Changed from 5
terraform plan
terraform apply
```

---

## Next Steps

1. ✅ **Deployment Complete!**
2. 📖 Read: `docs/AWS_DEPLOYMENT_GUIDANCE.md` (Operations guide)
3. 📊 Review: `docs/COST_ANALYSIS.md` (Optimize costs)
4. 🔒 Security: `docs/SECURITY.md` (Best practices)
5. 🚨 Monitoring: `docs/MONITORING.md` (Alerts setup)
6. 💾 Backup: `docs/DISASTER_RECOVERY.md` (Recovery plan)
7. 👥 Team: `HANDOFF_DOCUMENT.md` (Pass to DevOps team)

---

## Deployment Summary

| Item | Details |
|------|---------|
| **Time Required** | 20-30 minutes |
| **Resources Created** | ~50 AWS services |
| **Initial Cost** | ₹184,749/month |
| **Potential Savings** | 40% with optimization |
| **Backup Strategy** | Automated daily |
| **Recovery Time** | 1 hour (database) |
| **Monitoring** | CloudWatch dashboards |
| **Security** | VPC + WAF + encryption |

---

## Keep This Information Safe

```
terraform.tfstate file
├─ Contains all resource details
├─ MUST be kept secure
├─ Store in secure backup
└─ DO NOT commit to git

outputs.json file
├─ Contains endpoint URLs
├─ Database connections
├─ Security group IDs
└─ Share with team securely

AWS Credentials
├─ Stored in ~/.aws/credentials
├─ DO NOT share
├─ DO NOT commit to git
├─ Rotate regularly
└─ Never expire (good practice: rotate annually)
```

---

**Congratulations! Your infrastructure is deployed!** 🎉

**Next**: Read `docs/AWS_DEPLOYMENT_GUIDANCE.md` for operations guide.

For issues: Check `docs/TROUBLESHOOTING.md` or contact DevOps team.
