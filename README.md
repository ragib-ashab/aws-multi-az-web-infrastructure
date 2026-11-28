# Highly Available Multi-AZ Web Infrastructure on AWS

A fault-tolerant, auto-scaling two-tier PHP/MariaDB web application architecture deployed in `us-east-1` across two Availability Zones on AWS. Migrated from a single-instance monolithic setup to eliminate single points of failure across the compute and database tiers while enforcing network isolation, secrets management, and automated storage lifecycle policies.

## Architecture Overview

![AWS Multi-AZ Architecture](architecture/multi-az-architecture.png)

```mermaid
graph TD
    Internet((Internet)) --> IGW[Internet Gateway]
    IGW --> ALB[Application Load Balancer]
    IGW --> Bastion[Bastion Host]
    IGW --> NAT[Single NAT Gateway]

    subgraph VPC ["CafeVPC (10.0.0.0/16 — us-east-1)"]
        subgraph AZ1 ["Availability Zone 1 (us-east-1a)"]
            subgraph Pub1 ["Public Subnet (10.0.1.0/24)"]
                Bastion
                NAT
            end
            subgraph Priv1 ["Private Subnet (10.0.2.0/24)"]
                EC2_1["EC2 Web Tier (ASG)"]
                RDS_Standby[(MariaDB RDS Standby)]
            end
        end

        subgraph AZ2 ["Availability Zone 2 (us-east-1b)"]
            subgraph Pub2 ["Public Subnet (10.0.11.0/24)"]
                ALB_Node[ALB Multi-AZ Entry]
            end
            subgraph Priv2 ["Private Subnet (10.0.12.0/24)"]
                EC2_2["EC2 Web Tier (ASG)"]
                RDS_Primary[(MariaDB RDS Primary)]
            end
        end
    end

    ALB --> EC2_1
    ALB --> EC2_2
    Bastion -. SSH .-> EC2_1
    Bastion -. SSH .-> EC2_2
    EC2_1 -. Outbound Updates .-> NAT
    EC2_2 -. Outbound Updates .-> NAT
    EC2_1 --> RDS_Primary
    EC2_2 --> RDS_Primary
    RDS_Primary -. Synchronous Replication .-> RDS_Standby
    EC2_1 --> Managed["Secrets Manager · S3 · CloudWatch · SSM"]
    EC2_2 --> Managed
```

## Core Components & Design Decisions

* **Network Isolation (2-AZ VPC):** Custom VPC (`10.0.0.0/16`) partitioned into **4 subnets** (2 public, 2 private) across `us-east-1a` and `us-east-1b`. Public subnets host only the internet-facing Application Load Balancer (ALB), Bastion Host, and NAT Gateway; application servers and databases run strictly inside private subnets with no public IP addresses.
* **Defense-in-Depth Security Groups:** Configured **4 chained security groups** restricting lateral movement strictly by source security group ID:
  1. **ALB SG (`cafe-alb-sg`):** Accepts public HTTP (`80`) traffic from the internet (`0.0.0.0/0`).
  2. **Bastion SG (`cafe-bastion-sg`):** Restricts SSH (`22`) strictly to a single trusted administrator IP (`/32`).
  3. **Web Tier SG (`cafe-web-sg`):** Accepts HTTP (`80`) exclusively from `cafe-alb-sg` and SSH (`22`) exclusively from `cafe-bastion-sg`.
  4. **Database SG (`cafe-db-sg`):** Accepts MariaDB (`3306`) exclusively from `cafe-web-sg`.
* **Compute & Auto Scaling:** Deployed `t3.micro` EC2 instances across both private subnets using a versioned **Launch Template (`cafe-lt`)** backed by a pre-configured **custom AMI (`cafe-web-AMI`)**. Managed by an Auto Scaling Group (`min: 2`, `desired: 2`, `max: 4`) registered to an ALB target group performing HTTP health checks on `/cafe/menu.php` (30s interval, 5s timeout, 5 healthy / 2 unhealthy threshold).
* **Highly Available Database:** Provisioned a **Multi-AZ Amazon RDS (MariaDB 11.8.3, `db.t3.micro`)** instance with synchronous standby replication across AZs, **KMS encryption at rest**, **storage autoscaling** (20 GiB baseline up to 1,000 GiB), and **7-day automated backups** for point-in-time recovery.
* **Secrets & Identity Management:** Stored **7 application and database parameters** (`/cafe/dbUrl`, `/cafe/dbUser`, `/cafe/dbPassword`, `/cafe/dbName`, `/cafe/currency`, `/cafe/timeZone`, `/cafe/showServerInfo`) in **AWS Secrets Manager**. Attached an **IAM Instance Profile** (`LabRole`) to EC2 instances for runtime retrieval from Secrets Manager and Amazon S3 without hardcoded credentials.
* **S3 Storage & Cost-Optimization Trade-offs:**
  * Enabled **S3 Bucket Versioning** for static web assets (`logo.png`) paired with a lifecycle policy (`Cleanup`) that keeps current versions in S3 Standard while transitioning **noncurrent versions to S3 Standard-IA after 30 days** and **permanently deleting them after 365 days**.
  * Deployed a **single NAT Gateway** in `us-east-1a` shared by both private subnets to eliminate duplicate hourly NAT charges while reserving per-AZ NAT deployment for production workloads with strict outbound SLA requirements.

## Validation & Fault-Tolerance Testing

* **Application & Database Migration Verification:** Validated end-to-end reads and writes through the ALB DNS endpoint—browsing the menu, placing live orders, and querying historical records migrated from the legacy database back to 2020.
* **Zero-Downtime EC2 Failover:** Intentionally stopped/terminated an active web server instance in `us-east-1b` while submitting live transactions through the ALB; confirmed immediate unhealthy target draining, uninterrupted traffic routing to the healthy AZ, and automatic replacement launch by the Auto Scaling Group.
* **Elastic Auto-Scaling Stress Test:** Connected to a private EC2 target via **AWS Systems Manager Session Manager** to generate sustained CPU load against a **10% Average CPU target-tracking policy** (30-second warm-up). Peak utilization (~19.3%–22.8%) triggered CloudWatch `AlarmHigh`, scaling capacity from **2 → 3 → 4 instances**, followed by automated scale-in back to **2 instances** once CPU returned to idle (~0%).

## Documentation

* [Full Architecture & Testing Report (PDF)](docs/architecture-report.pdf)
