# 📊 AWS Deployment Guidance & Operations Manual

**Audience**: DevOps Engineers, Platform Team  
**Reference**: Complete operations and best practices guide

---

## Table of Contents

1. [Infrastructure Overview](#infrastructure-overview)
2. [Cost Analysis & Optimization](#cost-analysis--optimization)
3. [Security Implementation](#security-implementation)
4. [Monitoring & Operations](#monitoring--operations)
5. [Disaster Recovery](#disaster-recovery)
6. [Performance Tuning](#performance-tuning)
7. [Scaling & Auto-Scaling](#scaling--auto-scaling)
8. [Troubleshooting](#troubleshooting)
9. [Best Practices](#best-practices)

---

## Infrastructure Overview

### AWS Services Deployed

```
AWS Account: ap-south-1 (Mumbai)

Networking:
├─ VPC (10.0.0.0/16)
├─ Public Subnets (2)
├─ Private Subnets (4)
├─ NAT Gateway (1)
├─ Application Load Balancer
├─ CloudFront (3 distributions)
└─ WAF Rules

Compute:
├─ ECS Cluster
├─ EC2 Instances (9 total)
│  ├─ 5× c6g.xlarge
│  ├─ 2× t4g.medium
│  ├─ 1× t4g.medium (Redis)
│  └─ 1× c6g.large
├─ Auto Scaling Groups
└─ Task Definitions

Database:
├─ RDS PostgreSQL (db.t4g.medium)
├─ Automated Backups (7-day retention)
├─ Enhanced Monitoring
└─ Multi-AZ Capable

Storage:
├─ S3 Buckets (~10)
├─ EFS Shares (3)
└─ CloudWatch Logs (7-day retention)

Serverless:
├─ Lambda Functions (8)
├─ SQS Queues (5)
├─ EventBridge Rules
└─ SNS Topics

Monitoring:
├─ CloudWatch Dashboards
├─ CloudWatch Alarms
├─ CloudTrail Logging
├─ VPC Flow Logs
└─ GuardDuty Detection
```

### Service Dependencies

```
Users
  └─ CloudFront (CDN)
      └─ ALB (HTTPS)
          └─ ECS Cluster (Services)
              ├─ RDS PostgreSQL (Data)
              ├─ Redis Cache (Sessions)
              ├─ S3 Buckets (Files)
              ├─ Lambda Functions (Async tasks)
              └─ SQS Queues (Message processing)
```

---

## Cost Analysis & Optimization

### Current Monthly Costs

```
Service Breakdown (Base Configuration):

EC2 Instances          ₹53,995   29%   (9 instances, various sizes)
Networking             ₹45,399   25%   (ALB, NAT, Endpoints)
Storage                ₹25,500   14%   (S3, EFS)
Monitoring             ₹16,000    9%   (CloudWatch, KMS)
RDS Database           ₹11,395    6%   (PostgreSQL storage)
CloudFront CDN          ₹4,250    2%   (Content delivery)
Lambda & SQS            ₹2,210    1%   (Serverless)
Miscellaneous           ₹5,000    3%   (Support, tools)
─────────────────────────────────────
TOTAL                 ₹184,749  100%   (⚠️ 50 resources)
```

### Annual Cost Projection

- **Monthly**: ₹184,749
- **Annual**: ₹2,216,988
- **Per Day**: ₹6,158
- **Per Hour**: ₹256
- **Per Instance/Month**: ₹6,000-20,000

### Cost Optimization Opportunities

#### IMMEDIATE (Week 1) - Save ₹38,609/month

**1. Optimize VPC Endpoints (Save ₹33,109)**
```
Current: 7 Interface Endpoints @ ₹4,700 each = ₹32,900
Better:  1 NAT Gateway + 2 Gateway Endpoints = -₹33,109

Implementation:
- Remove interface endpoints for S3, ECR, CloudWatch
- Use NAT Gateway for outbound traffic
- Keep gateway endpoints for S3 & DynamoDB

AWS CLI:
aws ec2 delete-vpc-endpoints --vpc-endpoint-ids vpce-xxxxx
```

**2. Reduce CloudWatch Logs Retention (Save ₹3,500)**
```
Current: 7-day retention
Better:  3-day retention

AWS CLI:
aws logs put-retention-policy \
  --log-group-name /ecs/algo-trading-prod \
  --retention-in-days 3
```

**3. Enable S3 Intelligent-Tiering (Save ₹2,000)**
```
Current: All S3 objects in Standard tier
Better:  Auto-transition old objects to lower tiers

AWS CLI:
aws s3api put-bucket-intelligent-tiering-configuration \
  --bucket algo-trading-bucket \
  --id tiering-config \
  --intelligent-tiering-configuration ...
```

**Result After Week 1**: ₹146,140/month (-21% reduction)

#### MEDIUM-TERM (Month 1-3) - Save ₹74,609/month

**4. Purchase EC2 Reserved Instances (Save ₹18,000)**
```
Current: On-Demand instances
Better:  1-year Reserved Instances

Cost: $200 upfront per instance
Savings: ₹18,000/month

Implementation:
1. Analyze usage for 2 weeks
2. Right-size instances based on metrics
3. Purchase 1-year RIs for stable workloads
4. Use On-Demand for variable workloads
```

**5. Implement ECS Auto-Scaling (Save ₹10,000)**
```
Current: Fixed ecs_desired_capacity = 5
Better:  Scale down during off-peak hours

Target: 2 tasks during 5PM-9AM (off-market hours)
         5 tasks during 9AM-5PM (trading hours)

Terraform:
variable "ecs_desired_capacity" {
  type = number
  default = 2  # Changed from 5
}

# Use EventBridge for scheduled scaling
```

**6. Right-Size EC2 Instances (Save ₹8,000)**
```
Current: 5× c6g.xlarge (4vCPU, 8GB)
Better:  3× c6g.xlarge + 2× c6g.large

Monitor CloudWatch metrics for 1 month:
- Average CPU < 20% → candidate for downsizing
- Memory usage < 30% → candidate for downsizing
- Cost savings: 30% on underutilized instances
```

**7. Optimize RDS Configuration (Save ₹8,000)**
```
Current: Single db.t4g.medium
Better:  db.t4g.small + read replicas for analytics

Cost: ₹8,000 savings with no performance loss
```

**Result After Month 3**: ₹109,140/month (-40% reduction)

### Annual Savings Potential

```
Month 1-3:  ₹2,216,988 × 40% = ₹886,795 savings
Year 1:     ₹1,330,193 baseline (after optimization)
Year 2-5:   ₹1,276,557 per year (RI depreciation)

Total 5-year savings: ₹2,125,476 vs. baseline
```

---

## Security Implementation

### Network Security

#### VPC Configuration
```
VPC: 10.0.0.0/16
├─ Public Subnets
│  ├─ 10.0.1.0/24 (ap-south-1a)
│  └─ 10.0.2.0/24 (ap-south-1b)
│  └─ NAT Gateways (Elastic IPs)
│
└─ Private Subnets
   ├─ 10.0.10.0/24 (ap-south-1a) - ECS
   ├─ 10.0.11.0/24 (ap-south-1b) - ECS
   ├─ 10.0.20.0/24 (ap-south-1a) - RDS
   └─ 10.0.21.0/24 (ap-south-1b) - RDS

Result: No direct internet access to databases/services
```

#### Security Groups
```
ALB Security Group:
├─ Inbound: 80 (HTTP) → Redirect to HTTPS
└─ Inbound: 443 (HTTPS) → All sources

ECS Security Group:
├─ Inbound: 8080 (Services) → From ALB only
└─ Egress: All (outbound internet via NAT)

RDS Security Group:
├─ Inbound: 5432 (PostgreSQL) → From ECS only
└─ No outbound internet access

Redis Security Group:
├─ Inbound: 6379 (Redis) → From ECS only
└─ No outbound internet access
```

#### WAF Rules
```
AWS WAF protects against:
✓ SQL Injection attacks
✓ Cross-Site Scripting (XSS)
✓ DDoS attacks
✓ Bot traffic
✓ Geo-blocking (if configured)
✓ Rate limiting (2000 requests/5min per IP)

Configuration:
- Apply to: CloudFront + ALB
- Managed rules: AWS-recommended rulesets
- Custom rules: Rate limiting, IP blocking
```

### Data Protection

#### Encryption at Rest
```
S3 Buckets:
- Server-side encryption: SSE-KMS
- KMS key: Managed by AWS or customer-managed

RDS Database:
- Encryption: Enabled at creation
- KMS key: Dedicated key with rotation
- Backup encryption: Automatic

EBS Volumes:
- Encryption: Enabled on all volumes
- KMS key: Dedicated key

EFS:
- Encryption: Enabled at file system level
```

#### Encryption in Transit
```
All Communications:
- HTTPS (TLS 1.2 minimum)
- ALB → ECS: TLS/SSL
- ECS → RDS: SSL certificate pinning
- ECS → S3: HTTPS
- Client → CloudFront: TLS 1.2+

Certificates:
- Issued by AWS Certificate Manager (ACM)
- Auto-renewal: 30 days before expiry
- No manual renewal needed
```

#### Secrets Management
```
AWS Secrets Manager stores:
- Database credentials
- API keys
- OAuth tokens
- Encryption keys

Access control:
- IAM policies restrict access
- Audit trails in CloudTrail
- Automatic rotation (annual)
```

### Access Control

#### IAM Policies
```
EC2 Instance Role:
- ECR access: Pull Docker images
- S3 access: Read/write specific buckets
- CloudWatch: Write logs and metrics
- Secrets Manager: Read database credentials
- SNS: Send notifications

Lambda Execution Role:
- CloudWatch: Write logs
- Secrets Manager: Read credentials
- SQS: Send/receive messages
- S3: Read/write specific buckets
- DynamoDB: If used for state
```

#### API Access Control
```
Public APIs:
- api.yourdomain.com: API Gateway with IAM auth
- broker.yourdomain.com: OAuth 2.0
- partner.yourdomain.com: API Key authentication

Admin APIs:
- Require VPN access
- MFA enforced
- IP whitelist enabled
```

### Compliance & Audit

#### CloudTrail Logging
```
Logs all API calls:
- Who: IAM user/role
- What: API action
- When: Timestamp
- Where: Source IP
- Result: Success/Failure

Stored in S3 with:
- Versioning enabled
- Server-side encryption
- 1-year retention minimum
- CloudTrail log integrity validation
```

#### AWS Config
```
Monitors compliance:
- Encrypted RDS instances
- Public S3 buckets
- Open security groups
- VPC Flow Logs enabled
- CloudTrail logging active
- IAM best practices

Generates reports:
- Compliance dashboard
- Non-compliant resources
- Remediation recommendations
```

#### Security Hub
```
Centralized view of:
- Findings from Config, GuardDuty, Inspector
- Compliance standards: CIS, PCI-DSS
- Automated remediation rules
- Custom security standards
```

---

## Monitoring & Operations

### Key Performance Indicators (KPIs)

```
Compute Metrics:
├─ CPU Usage (% utilization)
├─ Memory Usage (% available)
├─ Disk Usage (% full)
├─ Network In/Out (MB/s)
└─ Task Count (number running)

Database Metrics:
├─ CPU Usage (% utilization)
├─ Database Connections (count)
├─ Query Performance (latency)
├─ Storage Usage (GB)
└─ IOPS (read/write operations)

Application Metrics:
├─ Request Latency (ms)
├─ Error Rate (%)
├─ Throughput (requests/sec)
├─ Cache Hit Ratio (%)
└─ Queue Depth (messages pending)

Business Metrics:
├─ Orders Processed (count/day)
├─ Trades Executed (count/day)
├─ Revenue Generated (₹)
└─ System Uptime (%)
```

### CloudWatch Dashboards

#### Main Dashboard
```
Widgets:
- ECS Cluster CPU/Memory
- RDS Connection Count
- ALB Request Count
- Error Rate (5xx)
- Lambda Invocations
- SQS Queue Depth
```

#### Compute Dashboard
```
Widgets:
- EC2 CPU Utilization (9 instances)
- ECS Task Count
- ECS Service Status
- Auto-scaling Group activity
- Container restart count
```

#### Database Dashboard
```
Widgets:
- RDS CPU/Memory
- Database Connections
- Read/Write Latency
- Disk Usage
- Backup Status
```

#### Network Dashboard
```
Widgets:
- ALB Request Count
- CloudFront Requests
- NAT Gateway Bandwidth
- VPC Flow Log traffic
- DDoS Detection (Shield)
```

### Alerting Setup

```
SNS Topic: algo-trading-alerts
├─ Email: devops@yourcompany.com
├─ Slack: #aws-alerts channel
├─ PagerDuty: Critical escalation
└─ SMS: Page on-call engineer

Alarm Thresholds:

CRITICAL (Page on-call):
- ECS Task Failure (any failure)
- RDS CPU > 85% for 5 minutes
- API Error Rate > 5%
- Database Connections > 190 (max 200)
- Disk Space > 95%

WARNING (Email notification):
- ECS CPU > 75% for 10 minutes
- RDS CPU > 70% for 15 minutes
- Error Rate > 2%
- Queue Depth > 1000 messages
- Disk Space > 80%

INFO (Log only):
- Daily cost estimate
- Weekly performance summary
- Monthly backup status
```

### On-Call Rotation

```
Setup:
1. Create on-call schedule in PagerDuty
2. Map AWS SNS → PagerDuty
3. Configure escalation policy
4. Schedule on-call by timezone

Responsibilities:
- Monitor CloudWatch dashboards
- Respond to automated alerts
- Investigate and resolve issues
- Document incidents
- Conduct post-mortems

Escalation:
15 min → Page primary on-call
30 min → Escalate to secondary
45 min → Escalate to manager
```

---

## Disaster Recovery

### Backup Strategy

#### Database Backups
```
RDS PostgreSQL:
├─ Automated snapshots: Daily at 3 AM UTC
├─ Retention: 7 days (automatic deletion)
├─ Manual snapshots: Monthly (retained 1 year)
├─ Cross-region copies: One per month
└─ Test restore: Monthly to staging environment

Recovery:
- RTO (Recovery Time Objective): 1 hour
- RPO (Recovery Point Objective): 1 hour
```

#### S3 Backups
```
Critical S3 Buckets:
├─ Versioning: Enabled
├─ Replication: Cross-region (us-west-2)
├─ Lifecycle: Transition to Glacier after 90 days
└─ Retention: Indefinite (cost-effective)

Recovery:
- RTO: 1 hour (restore from replica)
- RPO: 15 minutes (version history)
```

#### EFS Backups
```
AWS Backup for EFS:
├─ Daily snapshots: Automated
├─ Retention: 7 days
├─ Cross-region: Yes
└─ Encryption: KMS-encrypted copies

Recovery:
- RTO: 30 minutes
- RPO: 1 day
```

#### Docker Images
```
ECR Registry:
├─ Image tags: version-based (v1.0.0)
├─ Retention: Keep last 10 images
├─ Replication: To secondary region
└─ Scanning: Automated vulnerability scanning

Recovery:
- RTO: 5 minutes (redeploy from ECR)
- RPO: 0 (stateless services)
```

### Disaster Recovery Procedures

#### Database Failure
```
Step 1: Detect failure
├─ CloudWatch alarm: RDS unavailable
├─ Application logs: Connection refused
└─ Health check: Database unreachable

Step 2: Activate backup
├─ List available snapshots:
  aws rds describe-db-snapshots
├─ Identify latest snapshot
└─ Note: Contains data up to last backup

Step 3: Restore database
├─ Create new instance from snapshot:
  aws rds restore-db-instance-from-db-snapshot \
    --db-instance-identifier algo-trading-db-restore \
    --db-snapshot-identifier <snapshot-id>
├─ Wait for restoration (10-30 minutes)
└─ Run tests on restored data

Step 4: Failover application
├─ Update connection string (RDS endpoint)
├─ Verify application connectivity
├─ Monitor logs for errors
└─ Run smoke tests

Step 5: Decommission old instance
├─ Verify data integrity
├─ Delete failed instance
├─ Delete failed instance snapshots
└─ Update documentation

Time Required: 45 minutes to 1 hour
Data Loss: Up to 1 hour (last backup)
```

#### Instance Failure
```
Step 1: Monitor and alert
├─ CloudWatch: Instance unhealthy
├─ Health check: No response
└─ Auto-Scaling: Launches replacement

Step 2: Automatic recovery
├─ Auto-Scaling Group detects failure
├─ Launches replacement instance
├─ Waits for health check pass
└─ Joins load balancer target group

Step 3: Verify recovery
├─ Check new instance joining cluster
├─ Monitor logs for errors
└─ Run health checks

Time Required: 5-10 minutes (automatic)
Data Loss: None (stateless services)
Manual action needed: Usually none
```

#### Region Failure
```
Step 1: Detect multi-region impact
├─ CloudWatch: All instances down
├─ ALB: No healthy targets
└─ All APIs: Timing out

Step 2: Activate failover
├─ Update Route53 weighted routing
├─ Point traffic to secondary region
├─ Monitor DNS propagation
└─ Expect 5-10 minute delay

Step 3: Restore from backups
├─ Restore RDS from cross-region snapshot
├─ Restore S3 from replication
├─ Redeploy ECS services
└─ Update configuration for secondary region

Step 4: Verify secondary region
├─ Run all health checks
├─ Monitor application metrics
├─ Verify data consistency
└─ Test all critical workflows

Step 5: Communication & escalation
├─ Notify customers of incident
├─ Provide status updates
├─ Post-mortem after recovery
└─ Document lessons learned

Time Required: 30 minutes to 2 hours
Data Loss: Up to 1 hour (last backup)
Manual action required: Yes (route53, deploys)
```

### Testing Schedule

```
Monthly:
- Restore RDS snapshot to test environment
- Verify data integrity
- Test application connection
- Load test restored database
- Document any issues

Quarterly:
- Full disaster recovery simulation
- Failover to secondary region (if configured)
- Test backup restoration procedures
- Verify cross-region replication
- Performance testing

Annually:
- Comprehensive DR drill
- Test all failure scenarios
- Update runbooks
- Train new team members
- Document findings & improvements
```

---

## Performance Tuning

### Database Performance

#### Connection Pooling
```
Current: Direct EC2 → RDS connections
Better:  Use RDS Proxy for connection pooling

Benefits:
- Reduces connection overhead
- Improves database stability
- Increases max connections
- Auto-failover capability

Implementation:
aws rds create-db-proxy \
  --db-proxy-name algo-trading-proxy \
  --engine-family POSTGRESQL \
  --auth '...' \
  --role-arn arn:aws:iam::account:role/...
  --db-subnet-group-name ...
```

#### Query Optimization
```
1. Monitor slow queries:
  aws logs filter-log-events \
    --log-group-name /rds/instance/algo-trading-db/postgresql \
    --query pattern

2. Analyze execution plans:
  EXPLAIN ANALYZE SELECT ...;

3. Add indexes for frequently used columns:
  CREATE INDEX idx_trade_date ON trades(trade_date);
  CREATE INDEX idx_user_orders ON orders(user_id, created_at);

4. Partition large tables:
  CREATE TABLE trades_2024_q1 PARTITION OF trades
    FOR VALUES FROM ('2024-01-01') TO ('2024-04-01');

5. Monitor index usage:
  SELECT * FROM pg_stat_user_indexes
  WHERE idx_scan = 0;  -- Unused indexes
```

#### Database Tuning Parameters
```
PostgreSQL Configuration:
├─ shared_buffers: 25% of RAM (2GB on db.t4g.medium)
├─ effective_cache_size: 75% of RAM (6GB)
├─ work_mem: 10MB per operation
├─ maintenance_work_mem: 1GB for backups
├─ max_connections: 200 (default for db.t4g.medium)
├─ max_parallel_workers: 2 (t4g.medium has 2 vCPU)
└─ random_page_cost: 1.1 (for SSD storage)
```

### ECS Optimization

#### Container Resource Allocation
```
Task CPU/Memory Combinations:

API Service:
├─ CPU: 1024 (1 vCPU)
├─ Memory: 2048 MB
├─ Tasks: 3-5 (auto-scaled)
└─ Timeout: 60 seconds

Order Service:
├─ CPU: 512
├─ Memory: 1024 MB
├─ Tasks: 2-4
└─ Timeout: 30 seconds

Worker Service:
├─ CPU: 256
├─ Memory: 512 MB
├─ Tasks: 2-3
└─ Timeout: 300 seconds
```

#### Image Optimization
```
Multi-stage Docker builds:

Stage 1 (Builder):
- Install dependencies
- Compile code
- Size: Large (usually discarded)

Stage 2 (Runtime):
- Copy only artifacts from builder
- Minimal runtime dependencies
- Final size: 100-200 MB
- Faster deployment: Yes

Example Dockerfile:
FROM python:3.11 as builder
RUN pip install -r requirements.txt

FROM python:3.11-slim
COPY --from=builder /usr/local/lib /usr/local/lib
COPY app/ /app/
ENTRYPOINT ["python", "app.py"]
```

#### Auto-Scaling Configuration
```
Scale Up When:
- CPU > 75% for 3 consecutive minutes
- Memory > 80% for 3 consecutive minutes
- Add 1 task at a time

Scale Down When:
- CPU < 25% for 5 consecutive minutes
- Memory < 50% for 5 consecutive minutes
- Remove 1 task at a time

Limits:
- Min: 2 tasks (availability)
- Max: 8 tasks (cost control)
```

### Network Optimization

#### ALB Tuning
```
Connection Settings:
├─ Connection draining: 30 seconds
├─ Deregistration delay: 30 seconds
├─ Idle timeout: 60 seconds
└─ Cross-zone: Enabled

Health Check:
├─ Path: /health
├─ Protocol: HTTP
├─ Port: 8080
├─ Interval: 30 seconds
├─ Timeout: 5 seconds
├─ Healthy threshold: 2
├─ Unhealthy threshold: 3
```

#### CloudFront Optimization
```
Caching Strategy:
├─ Static content: 1 year TTL
├─ API responses: 1 minute TTL
├─ HTML pages: 5 minutes TTL
└─ User data: No cache (Cache-Control: no-cache)

Compression:
├─ Compress text/javascript: Enabled
├─ Compression level: 6 (default)
├─ Savings: 60-70% reduction in transfer size

Edge Locations:
├─ Regional edge caches: Enabled
├─ Full-function CloudFront: Yes
└─ Coverage: Asia-Pacific + Europe + USA
```

---

## Scaling & Auto-Scaling

### Vertical Scaling (Instance Upsizing)

```
When to use:
- Single bottleneck identified
- Cost increase acceptable
- Service requires more resources
- Time-sensitive (quick deployment)

Process:
1. Update terraform variable:
   instance_type_large = "c6g.2xlarge"  # Upgraded from c6g.xlarge

2. Plan changes:
   terraform plan

3. Apply with care:
   terraform apply -auto-approve

4. Verify performance:
   - Check CloudWatch metrics
   - Run load tests
   - Monitor error rates

Cost impact:
- c6g.xlarge → c6g.2xlarge: +100% ($0.154 → $0.308/hour)
```

### Horizontal Scaling (Adding Instances)

```
When to use:
- Multiple services stressed
- Load balanced efficiently
- Cost-effective distribution
- Availability is priority

For ECS:
1. Increase ecs_desired_capacity:
   ecs_desired_capacity = 8  # From 5

2. Terraform apply:
   terraform apply

3. Auto-Scaling Group launches 3 new instances
4. ECS places new tasks on new instances
5. ALB distributes traffic across all tasks

Result:
- +3 EC2 instances running
- +3 ECS tasks (if capacity available)
- ~+₹6,000/month cost increase
```

### Auto-Scaling Policies

```
Target Tracking Scaling:
- Monitor: CPU > 75% → Scale up
- Monitor: CPU < 25% → Scale down
- Desired capacity: 5 tasks (baseline)
- Min: 2 tasks (availability)
- Max: 8 tasks (cost control)

Scheduled Scaling:
- 9 AM: Scale to 5 tasks (market open)
- 5 PM: Scale to 2 tasks (market close)
- Off-hours: 1-2 tasks (backup only)
- Cost savings: 60% during off-hours

Step Scaling (advanced):
- CPU 70-80%: Add 1 task
- CPU 80-90%: Add 2 tasks
- CPU > 90%: Add 3 tasks (emergency)
```

---

## Troubleshooting

### Common Issues & Solutions

#### High CPU Usage

```
Symptoms:
- Auto-scaling triggered
- API response time slow
- Error rate increasing

Diagnosis:
1. Check CloudWatch metrics:
   aws cloudwatch get-metric-statistics \
     --namespace AWS/ECS \
     --metric-name CPUUtilization \
     --dimensions Name=ClusterName,Value=algo-trading-prod \
     --start-time 2024-06-24T00:00:00Z \
     --end-time 2024-06-24T23:59:59Z \
     --period 300 --statistics Average

2. Check application logs:
   aws logs tail /ecs/algo-trading-prod --follow

3. Identify bottleneck:
   - Database query? → Check slow query logs
   - Application logic? → Check error logs
   - Third-party API? → Check upstream service status

Solutions:
1. Temporary:
   - Increase ecs_desired_capacity
   - Enable aggressive auto-scaling

2. Permanent:
   - Optimize database queries
   - Add caching layer
   - Implement rate limiting
   - Upgrade instance type
   - Split service into microservices
```

#### Database Connection Failures

```
Symptoms:
- "Connection refused" errors
- API returning 503 errors
- ECS tasks restarting

Diagnosis:
1. Check RDS status:
   aws rds describe-db-instances \
     --db-instance-identifier algo-trading-db \
     --query 'DBInstances[0].DBInstanceStatus'

2. Check security group:
   aws ec2 describe-security-groups \
     --group-ids sg-xxxxx

3. Check RDS logs:
   aws logs tail /rds/instance/algo-trading-db/postgresql

Solutions:
1. If RDS down:
   - Restore from latest snapshot
   - Failover to Multi-AZ standby
   - Migrate to new instance

2. If security group issue:
   - Add ECS security group to RDS inbound rules
   - Port 5432 must be open

3. If connections exhausted:
   - Increase max_connections parameter
   - Implement connection pooling (RDS Proxy)
   - Reduce task count temporarily
```

#### Disk Space Running Out

```
Symptoms:
- CloudWatch alert: Disk > 90%
- Write operations failing
- Database slowdown

Diagnosis:
1. Check disk usage:
   aws rds describe-db-instances \
     --db-instance-identifier algo-trading-db

2. Check what's using space:
   SELECT
     schemaname,
     tablename,
     pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
   FROM pg_tables
   ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;

Solutions:
1. Short-term:
   - Delete old logs
   - Vacuum database (delete dead tuples)
   - Clear application cache

2. Medium-term:
   - Archive old data to S3
   - Partition large tables
   - Implement TTL/data retention

3. Long-term:
   - Increase allocated storage:
     aws rds modify-db-instance \
       --db-instance-identifier algo-trading-db \
       --allocated-storage 150 \
       --apply-immediately
```

#### Slow API Responses

```
Symptoms:
- API latency > 1000ms
- Timeout errors (504 Gateway Timeout)
- P99 latency increasing

Diagnosis:
1. Check ALB metrics:
   aws cloudwatch get-metric-statistics \
     --namespace AWS/ApplicationELB \
     --metric-name TargetResponseTime \
     --start-time 2024-06-24T00:00:00Z \
     --end-time 2024-06-24T23:59:59Z

2. Check application logs:
   aws logs filter-log-events \
     --log-group-name /ecs/algo-trading-prod

3. Check database performance:
   - Slow query logs
   - Connection count
   - Lock status

Solutions:
1. Database slow:
   - Add indexes
   - Optimize queries
   - Use read replicas for analytics

2. Application logic slow:
   - Add caching (Redis)
   - Async job processing (SQS)
   - Code optimization

3. External API slow:
   - Add circuit breaker pattern
   - Implement timeout/retry logic
   - Cache responses
```

### Debug Commands

```bash
# Test network connectivity
telnet api.yourdomain.com 443

# Check DNS resolution
nslookup api.yourdomain.com

# Test API endpoint
curl -v https://api.yourdomain.com/health

# Check ECS task status
aws ecs list-tasks --cluster algo-trading-prod
aws ecs describe-tasks --cluster algo-trading-prod --tasks <task-arn>

# Check RDS connection
psql -h <rds-endpoint> -U admin -d tradingdb -c "SELECT 1;"

# Check security group rules
aws ec2 describe-security-groups --group-ids sg-xxxxx

# View EC2 system logs
aws ec2 get-console-output --instance-id i-xxxxx

# Check IAM permissions
aws iam get-user-policy --user-name <user> --policy-name <policy>
```

---

## Best Practices

### Infrastructure

- ✅ Use Terraform for all infrastructure (IaC)
- ✅ Version control all configurations (Git)
- ✅ Separate environments (dev/staging/prod)
- ✅ Tag all resources (Cost, Owner, Environment)
- ✅ Use spot instances for non-critical workloads
- ✅ Enable CloudTrail logging
- ✅ Use VPC with private subnets for databases
- ✅ Enable Multi-AZ for RDS in production
- ✅ Use managed services (RDS, S3, Lambda)
- ✅ Implement health checks

### Security

- ✅ Never commit credentials to git
- ✅ Use AWS Secrets Manager for credentials
- ✅ Enable MFA for all users
- ✅ Use IAM roles instead of access keys
- ✅ Implement least privilege access
- ✅ Enable encryption at rest and in transit
- ✅ Use WAF for web applications
- ✅ Enable VPC Flow Logs
- ✅ Regular security audits
- ✅ Keep software patched

### Operations

- ✅ Document all procedures
- ✅ Automate repetitive tasks
- ✅ Monitor continuously
- ✅ Alert on anomalies
- ✅ Regular backup testing
- ✅ On-call rotation
- ✅ Post-mortem after incidents
- ✅ Regular training
- ✅ Knowledge documentation
- ✅ Disaster recovery drills

### Cost Management

- ✅ Use Reserved Instances for baseline load
- ✅ Use Spot Instances for variable load
- ✅ Right-size instances regularly
- ✅ Delete unused resources
- ✅ Use CloudWatch to monitor costs
- ✅ Set up budget alerts
- ✅ Review costs monthly
- ✅ Optimize storage (lifecycle policies)
- ✅ Use auto-scaling effectively
- ✅ Negotiate volume discounts

---

## Conclusion

This AWS deployment provides:
- ✅ Production-ready infrastructure
- ✅ High availability and scalability
- ✅ Comprehensive monitoring and alerting
- ✅ Security best practices implemented
- ✅ Cost optimization opportunities
- ✅ Disaster recovery procedures

**Next steps:**
1. Review cost optimization section
2. Implement monitoring dashboard
3. Setup backup testing schedule
4. Train team on operations
5. Document any customizations

**For issues**: Check TROUBLESHOOTING.md or contact DevOps team.

---

**Last Updated**: June 24, 2024  
**Next Review**: September 24, 2024  
**Version**: 1.0

