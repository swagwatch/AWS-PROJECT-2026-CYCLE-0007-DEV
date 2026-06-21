# AWS Public SaaS Platform — US-EAST-1 (Virginia) — Development Environment

## Overview

This blueprint provisions a production-grade, cloud-native **Public SaaS Platform** on AWS in the `us-east-1` (Northern Virginia) region. It is designed for teams building internet-facing SaaS products that require auto-scaling compute, managed relational storage, robust API management, async messaging, and enterprise-grade security — all under a balanced cost posture.

The architecture targets **99.9% availability**, uses **auto-scaling** to handle variable demand, and classifies data as **public**, with no regulatory compliance overhead. The development environment (`dev`) is the initial deployment target, with staging and production environments available for promotion via the CloudGods Delivery Engine.

---

## Architecture Summary

| Attribute | Value |
|-----------|-------|
| **Blueprint ID** | `tpl_c98c0b7264f4` |
| **Provider** | AWS |
| **Region** | us-east-1 (Northern Virginia) |
| **Environment** | Development (dev) |
| **Workload Type** | Public SaaS Platform |
| **Availability Target** | 99.9% |
| **Scalability Model** | Auto-scaling |
| **Cost Posture** | Balanced |
| **Data Classification** | Public |
| **Disaster Recovery** | None (Single Region) |
| **Compliance** | None |
| **Estimated Monthly Cost** | $450.00 USD |

---

## Architecture Diagram (Mermaid)

```mermaid
graph TB
    subgraph Internet["🌐 Internet"]
        Users["SaaS Users / API Clients"]
    end

    subgraph AWS_Edge["AWS Edge Layer"]
        WAF["AWS WAF & Shield\nDDoS Protection + Web ACL"]
        APIGW["AWS API Gateway\nREST API / Rate Limiting / Auth"]
    end

    subgraph VPC["AWS VPC — us-east-1 (10.0.0.0/16)"]
        subgraph Public_Subnets["Public Subnets (AZ-a, AZ-b)"]
            ALB["Application Load Balancer"]
            NAT["NAT Gateways (x2)"]
            IGW["Internet Gateway"]
        end

        subgraph Private_Subnets["Private Subnets (AZ-a, AZ-b)"]
            subgraph ECS_Cluster["ECS Fargate Cluster"]
                SVC1["App Service\n(Fargate Tasks)"]
                SVC2["Worker Service\n(Fargate Tasks)"]
                ASG["Auto Scaling\nTarget Tracking"]
            end
        end

        subgraph Data_Subnets["Data Subnets (AZ-a, AZ-b)"]
            Aurora["RDS Aurora\nCluster (Writer + Reader)"]
        end
    end

    subgraph AWS_Services["AWS Managed Services"]
        S3["AWS S3\nObject Storage + Static Assets"]
        SQS["AWS SQS\nAsync Task Queues"]
        SM["AWS Secrets Manager\nCredentials + API Keys"]
        CW["AWS CloudWatch\nMetrics + Logs + Alarms"]
    end

    Users -->|HTTPS| WAF
    WAF -->|Filtered Traffic| APIGW
    APIGW -->|REST Calls| ALB
    ALB -->|Route| SVC1
    SVC1 -->|DB Queries| Aurora
    SVC1 -->|Enqueue Tasks| SQS
    SQS -->|Dequeue| SVC2
    SVC2 -->|DB Writes| Aurora
    SVC1 -->|Read/Write Objects| S3
    SVC2 -->|Read/Write Objects| S3
    SVC1 -->|Fetch Secrets| SM
    SVC2 -->|Fetch Secrets| SM
    ECS_Cluster -->|Emit Metrics + Logs| CW
    Aurora -->|Emit Metrics| CW
    ASG <-->|Scale Based on CW Metrics| CW
    NAT -->|Outbound| IGW
    IGW <-->|Inbound/Outbound| Internet
```

---

## Service Architecture

### 1. Networking — AWS VPC

The foundation of the architecture is a dedicated **Amazon VPC** in `us-east-1` spanning **two Availability Zones** for redundancy.

**Subnet Design:**

| Subnet Tier | AZs | CIDR Example | Purpose |
|-------------|-----|--------------|---------|
| Public | us-east-1a, us-east-1b | 10.0.0.0/24, 10.0.1.0/24 | ALB, NAT Gateways, IGW |
| Private | us-east-1a, us-east-1b | 10.0.10.0/24, 10.0.11.0/24 | ECS Fargate Tasks |
| Data | us-east-1a, us-east-1b | 10.0.20.0/24, 10.0.21.0/24 | RDS Aurora |

**Key Components:**
- **Internet Gateway (1):** Provides inbound/outbound internet connectivity for public subnets
- **NAT Gateways (2):** One per AZ for highly available outbound internet access from private subnets
- **Route Tables (3):** Public, private, and data-tier routing rules
- **Security Groups (4):** ALB, ECS tasks, Aurora, and VPC endpoints
- **NACLs:** Stateless subnet-level traffic filtering

**Design Decisions:**
- ECS tasks run in private subnets — never directly exposed to the internet
- Aurora instances run in isolated data subnets with no direct internet routing
- NAT Gateways are deployed per-AZ to avoid cross-AZ traffic costs and single points of failure

---

### 2. Compute — AWS ECS (Fargate)

**Amazon ECS with AWS Fargate** provides serverless container orchestration for the SaaS application workloads.

**Cluster Design:**

| Component | Configuration |
|-----------|---------------|
| Launch Type | Fargate (serverless) |
| Services | App Service (API handlers), Worker Service (async jobs) |
| Auto Scaling | Target tracking — CPU 70%, Memory 75% |
| Min Tasks | 1 per service |
| Max Tasks | 10 per service |
| Task Networking | awsvpc mode (dedicated ENI per task) |

**Why Fargate over EC2:**
- No EC2 instance management, patching, or capacity planning
- Per-task billing aligns with balanced cost posture
- Native VPC networking isolates task traffic
- Faster scaling — no warm-up time for EC2 instances

**Application Services:**
- **App Service:** Handles synchronous API requests routed from ALB. Queries Aurora for data, responds to clients, and enqueues async tasks to SQS.
- **Worker Service:** Pulls messages from SQS queues, processes background jobs (e.g., email delivery, report generation, webhook calls), and writes results to Aurora/S3.

**Tradeoff Note:** For teams with Kubernetes expertise or multi-cluster requirements, EKS is a viable alternative but adds operational complexity and cost (~$0.10/hr per cluster).

---

### 3. Database — AWS RDS Aurora

**Amazon RDS Aurora** provides a fully managed, MySQL/PostgreSQL-compatible relational database with enterprise-grade performance and availability.

**Cluster Configuration:**

| Setting | Value |
|---------|-------|
| Engine | Aurora MySQL or PostgreSQL (compatible) |
| Cluster Type | Provisioned (or Serverless v2 for dev cost savings) |
| Writer Instance | db.r6g.large (1 writer) |
| Reader Instance | db.r6g.large (1 reader, same AZ as writer) |
| Multi-AZ | Yes (Aurora replicates across AZs automatically) |
| Storage | Auto-scaling, starts at 10 GB |
| Backup Retention | 7 days |
| Encryption | At-rest encryption via AWS KMS (default key) |

**Connectivity:**
- Accessible only from private subnets via Security Group rules
- ECS tasks connect using the **cluster writer endpoint** (writes) and **reader endpoint** (reads)
- Credentials injected at runtime from **AWS Secrets Manager**

**Tradeoff Note:** Aurora costs more than standard RDS MySQL/PostgreSQL but provides 5x read throughput, automatic failover in ~30s, and storage auto-scaling. For development, Aurora Serverless v2 can reduce costs by scaling to near-zero when idle.

---

### 4. Storage — AWS S3

**Amazon S3** serves as the primary object store for the SaaS platform.

**Bucket Design:**

| Bucket | Purpose | Access |
|--------|---------|--------|
| `cool-saas-assets-dev` | Static assets, frontend build artifacts | Public read via CloudFront (optional) |
| `cool-saas-data-dev` | User uploads, generated reports, exports | Private, ECS task access only |

**Configuration:**
- Versioning enabled on data bucket
- Server-side encryption (SSE-S3) enabled by default
- Lifecycle policies: transition objects to S3-IA after 30 days, Glacier after 90 days
- Access logging enabled for audit trail
- Bucket policies restrict access to ECS task IAM roles

---

### 5. Security — AWS WAF & Shield + Secrets Manager

#### AWS WAF & Shield

**AWS WAF** is deployed on the API Gateway to filter malicious web traffic before it reaches application services.

**WAF Configuration:**

| Rule Group | Protection |
|------------|-----------|
| AWS Managed Rules (Core) | OWASP Top 10 — SQLi, XSS, LFI |
| AWS Managed Rules (Known Bad Inputs) | Log4j, Spring4Shell exploits |
| Rate-Based Rules | 2,000 requests/5 min per IP |
| IP Reputation List | Block known malicious IPs |

**AWS Shield Standard** is automatically applied at no cost, providing always-on DDoS protection against network and transport layer attacks.

#### AWS Secrets Manager

All application credentials are stored and rotated in **AWS Secrets Manager**.

| Secret | Contents |
|--------|----------|
| `cool-saas/dev/aurora` | Aurora username, password, host, port |
| `cool-saas/dev/api-keys` | Third-party API keys |
| `cool-saas/dev/app-config` | Application-specific secrets |

- Automatic rotation configured for Aurora credentials (every 30 days)
- ECS task IAM roles granted `secretsmanager:GetSecretValue` via least-privilege policy
- Secrets never baked into container images or environment variables in plaintext

---

### 6. Monitoring — AWS CloudWatch

**Amazon CloudWatch** provides unified observability across all services in the architecture.

**Monitoring Coverage:**

| Resource | Metrics Collected |
|----------|-------------------|
| ECS Services | CPUUtilization, MemoryUtilization, RunningTaskCount |
| RDS Aurora | DatabaseConnections, ReadLatency, WriteLatency, FreeableMemory |
| API Gateway | Count, Latency, 4XXError, 5XXError |
| SQS Queues | ApproximateNumberOfMessagesVisible, ApproximateAgeOfOldestMessage |
| ALB | RequestCount, TargetResponseTime, HTTPCode_ELB_5XX |

**Alarms:**

| Alarm | Threshold | Action |
|-------|-----------|--------|
| ECS CPU High | > 80% for 5 min | Scale out ECS tasks |
| Aurora Connections High | > 80% max_connections | Page on-call |
| SQS Queue Depth High | > 1,000 messages | Scale worker tasks |
| API Gateway 5XX Rate | > 5% for 2 min | Page on-call |

**Log Groups:**
- `/ecs/cool-saas-app-dev` — Application logs
- `/ecs/cool-saas-worker-dev` — Worker logs
- `/aws/rds/cluster/cool-saas-aurora-dev/postgresql` — Aurora slow query logs
- `/aws/apigateway/cool-saas-dev` — API access logs

---

### 7. Integration — AWS API Gateway + AWS SQS

#### AWS API Gateway

**Amazon API Gateway** serves as the managed entry point for all SaaS API consumers.

**Configuration:**

| Setting | Value |
|---------|-------|
| API Type | REST API (HTTP API for lower latency is an alternative) |
| Stages | `dev` |
| Throttling | 1,000 RPS burst, 500 RPS steady-state |
| Authorization | IAM or JWT (Cognito integration optional) |
| CORS | Enabled for SaaS frontend domains |
| Caching | Disabled in dev (enable in prod for GET endpoints) |
| WAF | Associated WAF Web ACL applied |

API Gateway routes requests to the **Application Load Balancer** via VPC Link, keeping ECS tasks fully within the private subnet.

#### AWS SQS

**Amazon SQS** decouples the App Service from the Worker Service, enabling reliable async processing.

**Queue Design:**

| Queue | Type | Purpose |
|-------|------|---------|
| `cool-saas-tasks-dev` | Standard | Main async job queue |
| `cool-saas-tasks-dlq-dev` | Standard (DLQ) | Failed message retention (14 days) |

**Configuration:**
- Visibility timeout: 300 seconds (matches max worker processing time)
- Message retention: 4 days
- Dead-letter queue after 3 failed processing attempts
- Long polling enabled (20 seconds) to reduce empty receives

---

## Resource Inventory

| Resource | Count | Notes |
|----------|-------|-------|
| VPCs | 1 | us-east-1, multi-AZ |
| Internet Gateways | 1 | Attached to VPC |
| NAT Gateways | 2 | One per AZ |
| Route Tables | 3 | Public, private, data |
| Security Groups | 4 | ALB, ECS, Aurora, VPC endpoints |
| ECS Clusters | 1 | Fargate launch type |
| ECS Services | 2 | App + Worker |
| RDS Aurora Clusters | 1 | Writer + Reader instance |
| S3 Buckets | 2 | Assets + Data |
| WAF Web ACLs | 1 | Attached to API Gateway |
| Secrets Manager Secrets | 3 | Aurora, API keys, app config |
| CloudWatch Dashboards | 1 | Unified SaaS platform view |
| API Gateway APIs | 1 | REST API |
| SQS Queues | 2 | Task queue + DLQ |

---

## Cost Estimate

| Service | Monthly Estimate |
|---------|-----------------|
| NAT Gateways (2) | ~$65 |
| ECS Fargate (2 services, avg 2 tasks each) | ~$80 |
| RDS Aurora (writer + reader, db.r6g.large) | ~$180 |
| S3 (50 GB storage + requests) | ~$5 |
| API Gateway (1M requests) | ~$10 |
| WAF (Web ACL + rules + requests) | ~$25 |
| Secrets Manager (3 secrets) | ~$2 |
| CloudWatch (metrics + logs + dashboards) | ~$20 |
| SQS (1M requests) | ~$1 |
| Data Transfer | ~$62 |
| **Total Estimated** | **~$450/month** |

> Costs vary based on actual traffic and data volumes. Development environment costs can be reduced by using Aurora Serverless v2 (scales to near-zero when idle) and reducing NAT Gateway data transfer.

---

## Security Posture

| Control | Implementation |
|---------|---------------|
| Network Isolation | ECS and Aurora in private subnets, no direct internet access |
| Web Application Firewall | AWS WAF on API Gateway with managed rule groups |
| DDoS Protection | AWS Shield Standard (automatic) |
| Secret Management | AWS Secrets Manager with automatic rotation |
| Encryption at Rest | S3 SSE-S3, Aurora KMS encryption |
| Encryption in Transit | TLS 1.2+ enforced on ALB, API Gateway, Aurora |
| Least Privilege IAM | ECS task roles scoped to required services only |
| Audit Logging | API Gateway access logs, CloudWatch log retention |

---

## Assumptions & Design Decisions

1. **Single Region:** No cross-region DR is configured. For production workloads requiring higher DR, consider adding a Pilot Light or Warm Standby in `us-west-2`.
2. **Development Environment:** All services are provisioned in the `dev` namespace. Staging and production environments can be added via the CloudGods `add_blueprint_environment` tool.
3. **No User Authentication Layer:** AWS Cognito is not included. If the SaaS platform requires user sign-up/sign-in, add Cognito as an additional service and integrate with API Gateway authorizers.
4. **No CDN Layer:** AWS CloudFront is not included. For static asset delivery and edge caching, adding CloudFront in front of S3 and API Gateway is recommended for production.
5. **No CI/CD Pipeline:** AWS ECR and CodePipeline are not included. Container images should be built and pushed to ECR by an external CI/CD system (e.g., GitHub Actions) before ECS deployment.
6. **Auto Scaling Baseline:** ECS auto-scaling is configured with conservative defaults (min 1, max 10 tasks). Adjust based on load testing results before promoting to production.

---

## Anti-Patterns Avoided

| Anti-Pattern | How Avoided |
|-------------|-------------|
| Publicly accessible database | Aurora placed in isolated data subnets, no public IP |
| Hardcoded credentials | All secrets stored in Secrets Manager, never in code or env vars |
| Single AZ deployment | VPC, Aurora, and NAT Gateways span two AZs |
| Unfiltered internet traffic | WAF + Shield applied at API Gateway edge |
| Monolithic scaling | App and Worker services scale independently based on their own metrics |

---

## Next Steps

1. **Add Staging Environment:** `add_blueprint_environment(blueprint_id: "tpl_c98c0b7264f4", environment_name: "staging")`
2. **Add Production Environment:** `add_blueprint_environment(blueprint_id: "tpl_c98c0b7264f4", environment_name: "production")`
3. **Deploy via CloudGods Delivery Engine** using this blueprint as the infrastructure template
4. **Consider adding:** AWS Cognito (user auth), AWS CloudFront (CDN/edge caching), AWS ECR (container registry), AWS X-Ray (distributed tracing)

---

*Generated by CloudGods.io — AWS Principal Cloud Architect Blueprint Generator*
*Blueprint ID: `tpl_c98c0b7264f4` | Region: us-east-1 | Environment: Development*

