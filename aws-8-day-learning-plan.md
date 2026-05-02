# ☁️ AWS 8-Day Learning Plan

> A structured, scenario-driven guide to mastering AWS fundamentals — from first principles to interview readiness.

---

## 📅 Table of Contents

| Day | Topic |
|-----|-------|
| [Day 1](#day-1-introduction-to-aws) | Introduction to AWS |
| [Day 2](#day-2-identity-and-access-management-iam) | IAM – Identity and Access Management |
| [Day 3](#day-3-ec2--elastic-compute-cloud) | EC2 – Elastic Compute Cloud |
| [Day 4](#day-4-vpc--virtual-private-cloud) | VPC – Virtual Private Cloud |
| [Day 5](#day-5-security-in-aws) | Security in AWS |
| [Day 6](#day-6-route-53--dns-management) | Route 53 – DNS Management |
| [Day 7](#day-7-secure-vpc-setup) | Secure VPC Setup |
| [Day 8](#day-8-interview-questions--review) | Interview Questions & Review |

---

## Day 1: Introduction to AWS

### 🔍 What is AWS?

**Amazon Web Services (AWS)** is the world's most comprehensive and broadly adopted cloud platform, offering over 200 fully featured services from data centers globally. AWS provides on-demand cloud computing resources — including compute power, storage, databases, networking, analytics, machine learning, and more — on a **pay-as-you-go** pricing model.

**Core Concepts:**

- **Cloud Computing:** Delivery of IT resources over the internet instead of owning physical hardware.
- **Regions:** Geographic locations (e.g., `us-east-1`, `ap-south-1`) where AWS clusters its data centers.
- **Availability Zones (AZs):** Isolated data centers within a Region. Each Region has 2–6 AZs for redundancy.
- **Edge Locations:** Sites used by Amazon CloudFront (CDN) to cache content closer to users.
- **Global Infrastructure:** AWS spans 30+ Regions and 90+ AZs worldwide (as of 2024).

**AWS Service Categories:**

| Category | Examples |
|----------|----------|
| Compute | EC2, Lambda, ECS |
| Storage | S3, EBS, Glacier |
| Database | RDS, DynamoDB, Aurora |
| Networking | VPC, Route 53, CloudFront |
| Security | IAM, KMS, Shield |
| Monitoring | CloudWatch, CloudTrail |

**AWS Shared Responsibility Model:**

```
┌─────────────────────────────────────────────┐
│            CUSTOMER RESPONSIBILITY           │
│  Data, IAM, OS config, App security, etc.   │
├─────────────────────────────────────────────┤
│              AWS RESPONSIBILITY              │
│  Hardware, Networking, Physical Security,   │
│  Hypervisor, Managed service infrastructure │
└─────────────────────────────────────────────┘
```

---

### 🧩 Scenario-Based Question

**Scenario:**
Your company's on-premises data center hosts a monolithic web application that experiences unpredictable traffic spikes — sometimes 10x normal load — during product launches. The infrastructure team is tired of over-provisioning expensive hardware that sits idle 90% of the time.

> **Question:** How would migrating to AWS help solve these problems? Which core AWS concepts would you leverage?

---

### ✅ Detailed Answer

**Solution Overview:**

Migrating to AWS addresses the core problems through three key pillars:

**1. Elasticity & Auto Scaling**
- Use **EC2 Auto Scaling Groups** to automatically add or remove instances based on real-time traffic.
- Define a minimum (e.g., 2 instances) and maximum (e.g., 20 instances) capacity.
- During a product launch spike, AWS spins up additional instances within minutes, then terminates them when traffic normalizes.

**2. Pay-as-You-Go Pricing**
- On-premises hardware must be purchased upfront for peak load, sitting idle otherwise.
- AWS charges only for what you consume — eliminating the cost of idle hardware.
- Use **Reserved Instances** for predictable baseline load and **On-Demand/Spot Instances** for spikes.

**3. High Availability with Regions & AZs**
- Deploy the application across **multiple AZs** in a Region (e.g., `ap-south-1a` and `ap-south-1b`).
- Use an **Application Load Balancer (ALB)** to distribute traffic across AZs.
- If one AZ fails, traffic automatically routes to healthy instances in another AZ.

**Architecture Sketch:**

```
           Internet
               │
       [Route 53 DNS]
               │
  [Application Load Balancer]
       ┌───────┴────────┐
  [AZ-1: EC2 x2]   [AZ-2: EC2 x2]
       └───────┬────────┘
         [RDS Multi-AZ]
```

**Key Takeaway:** AWS eliminates capital expenditure (CapEx) in favor of operational expenditure (OpEx), and its elastic infrastructure matches supply to demand automatically — exactly what a traffic-volatile workload needs.

---

## Day 2: Identity and Access Management (IAM)

### 🔍 What is IAM?

**AWS IAM (Identity and Access Management)** is a global AWS service that enables you to securely control access to AWS resources. It lets you manage **who** (authentication) can do **what** (authorization) in your AWS environment.

**Core IAM Components:**

- **Users:** Individual identities (people or apps) with long-term credentials (username + password, access keys).
- **Groups:** Collections of users. Attach policies to groups to manage permissions at scale.
- **Roles:** Identities assumed temporarily by trusted entities (EC2 instances, Lambda, cross-account access). No long-term credentials.
- **Policies:** JSON documents that define permissions. Can be AWS-managed, customer-managed, or inline.

**Policy Structure:**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::my-bucket/*",
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "us-east-1"
        }
      }
    }
  ]
}
```

**IAM Best Practices:**

- ✅ Enable **MFA** for root and all privileged users
- ✅ Follow the **Principle of Least Privilege**
- ✅ Never use root account for daily operations
- ✅ Use **IAM Roles** for EC2/Lambda instead of embedding access keys
- ✅ Rotate credentials regularly
- ✅ Use **IAM Access Analyzer** to identify overly permissive policies

---

### 🧩 Scenario-Based Question

**Scenario:**
You have a development team of 10 engineers. 3 are senior engineers who need full EC2 and S3 access. The remaining 7 are junior engineers who should only be able to **read** S3 buckets but **cannot** delete or write. Additionally, an EC2 instance runs a backup script that needs to upload files to S3 every night.

> **Question:** Design an IAM structure to securely accommodate all three groups without embedding credentials anywhere.

---

### ✅ Detailed Answer

**IAM Design:**

**Step 1: Create Groups with Policies**

```
Group: Senior-Engineers
  └── Policy: AmazonEC2FullAccess (AWS Managed)
  └── Policy: AmazonS3FullAccess (AWS Managed)

Group: Junior-Engineers
  └── Policy: S3ReadOnlyCustomPolicy (Customer Managed)
```

**Custom S3 Read-Only Policy for Junior Engineers:**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::*",
        "arn:aws:s3:::*/*"
      ]
    },
    {
      "Effect": "Deny",
      "Action": [
        "s3:DeleteObject",
        "s3:PutObject",
        "s3:DeleteBucket"
      ],
      "Resource": "*"
    }
  ]
}
```

**Step 2: Create an IAM Role for EC2 Backup**

```
IAM Role: EC2-Backup-Role
  Trust Policy: ec2.amazonaws.com (allows EC2 to assume this role)
  Permission Policy:
    - s3:PutObject on arn:aws:s3:::backup-bucket/*
```

Attach this role to the EC2 instance — **no access keys needed**, ever.

**Step 3: Assign Users to Groups**

```
Senior Engineers → Senior-Engineers group
Junior Engineers → Junior-Engineers group
EC2 Instance     → Attach EC2-Backup-Role
```

**Why Roles over Access Keys?**
- Roles provide **temporary credentials** automatically rotated by AWS STS.
- No risk of credentials being leaked in code, config files, or environment variables.
- Auditable via **CloudTrail** for every API call made.

---

## Day 3: EC2 – Elastic Compute Cloud

### 🔍 What is EC2?

**Amazon EC2 (Elastic Compute Cloud)** provides resizable virtual servers (called **instances**) in the cloud. It is the backbone of compute on AWS, giving you complete control over the operating system, networking, and storage.

**Key EC2 Concepts:**

| Concept | Description |
|---------|-------------|
| **Instance Types** | Define CPU, RAM, network (e.g., `t3.micro`, `c5.4xlarge`, `r6g.large`) |
| **AMI** | Amazon Machine Image — blueprint for the instance (OS + pre-installed software) |
| **Key Pairs** | SSH credentials (public key stored in AWS, private key kept locally) |
| **Security Groups** | Virtual firewall controlling inbound/outbound traffic at instance level |
| **EBS Volumes** | Persistent block storage attached to instances (survives reboots) |
| **Elastic IP** | Static public IPv4 address that persists even when instances are stopped |
| **User Data** | Bootstrap scripts that run on first launch |

**EC2 Purchasing Options:**

| Type | Use Case | Cost |
|------|----------|------|
| On-Demand | Unpredictable workloads | Highest |
| Reserved (1–3 yr) | Steady-state workloads | Up to 72% savings |
| Spot Instances | Fault-tolerant batch jobs | Up to 90% savings |
| Dedicated Hosts | Compliance / licensing | Highest |
| Savings Plans | Flexible commitment | Up to 66% savings |

**EC2 Instance Lifecycle:**

```
Pending → Running → Stopping → Stopped → Terminated
                 ↘ Rebooting ↗
```

---

### 🧩 Scenario-Based Question

**Scenario:**
You are deploying a Node.js web application on an EC2 instance. The app must:
- Start automatically when the instance boots
- Be accessible on port 3000 from the internet
- Not require manual SSH to configure the runtime environment

> **Question:** How do you configure the EC2 instance to install Node.js, clone the app, and start it automatically on every launch — without logging into the server?

---

### ✅ Detailed Answer

**Solution: EC2 User Data Script**

When launching the instance, provide the following **User Data** script (runs as root on first boot):

```bash
#!/bin/bash
# Update packages
yum update -y

# Install Node.js 18 (Amazon Linux 2)
curl -fsSL https://rpm.nodesource.com/setup_18.x | bash -
yum install -y nodejs git

# Clone the application
cd /home/ec2-user
git clone https://github.com/your-org/your-app.git app
cd app
npm install

# Install PM2 to manage the process
npm install -g pm2

# Start the app and persist it across reboots
pm2 start index.js --name "my-app"
pm2 startup systemd -u ec2-user --hp /home/ec2-user
pm2 save

# (Optional) redirect port 80 → 3000 without running Node as root
iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 3000
```

**Security Group Configuration:**

```
Inbound Rules:
  Type: Custom TCP | Port: 3000 | Source: 0.0.0.0/0  (or use port 80 if using iptables redirect)
  Type: SSH        | Port: 22   | Source: Your-IP/32  (restrict SSH to your IP only)

Outbound Rules:
  All traffic → 0.0.0.0/0 (allow all outbound)
```

**Why PM2?**
- PM2 is a production-grade Node.js process manager.
- It restarts the app automatically on crash.
- With `pm2 startup`, it registers a systemd service so the app starts on every OS reboot — not just the first launch.

**User Data vs. SSH:**
- User Data runs once at launch — perfect for immutable infrastructure.
- Combine with an **AMI** (bake in Node.js) or **Launch Templates** for reproducible deployments across Auto Scaling Groups.

---

## Day 4: VPC – Virtual Private Cloud

### 🔍 What is a VPC?

**Amazon VPC (Virtual Private Cloud)** lets you provision a logically isolated section of the AWS cloud where you launch resources in a virtual network you define. You have full control over IP ranges, subnets, routing, and gateways.

**Core VPC Components:**

| Component | Purpose |
|-----------|---------|
| **VPC** | Isolated network with a CIDR block (e.g., `10.0.0.0/16`) |
| **Subnets** | Subdivisions of VPC CIDR; scoped to a single AZ |
| **Public Subnet** | Has route to Internet Gateway — resources can reach/be reached from internet |
| **Private Subnet** | No direct internet route — used for databases, app servers |
| **Internet Gateway (IGW)** | Enables internet access for public subnets |
| **NAT Gateway** | Allows private subnet instances to initiate outbound internet connections |
| **Route Tables** | Rules that determine where network traffic is directed |
| **Security Groups** | Stateful firewall at the instance/ENI level |
| **Network ACLs (NACLs)** | Stateless firewall at the subnet level |
| **VPC Peering** | Private connection between two VPCs |
| **VPN Gateway** | Connects on-premises network to VPC over IPsec |

**Subnet CIDR Planning Example:**

```
VPC: 10.0.0.0/16  (65,536 IPs)
  ├── Public Subnet AZ-1:  10.0.1.0/24  (256 IPs)
  ├── Public Subnet AZ-2:  10.0.2.0/24  (256 IPs)
  ├── Private Subnet AZ-1: 10.0.10.0/24 (256 IPs)
  └── Private Subnet AZ-2: 10.0.20.0/24 (256 IPs)
```

---

### 🧩 Scenario-Based Question

**Scenario:**
You are building a 3-tier web application:
- **Tier 1:** Web servers (need internet access)
- **Tier 2:** Application servers (internal only, need to download software updates from the internet)
- **Tier 3:** Database (no internet access, ever)

> **Question:** Design a VPC architecture that enforces this network isolation. What AWS components would you use for each tier, and why?

---

### ✅ Detailed Answer

**VPC Architecture Design:**

```
VPC: 10.0.0.0/16
│
├── [Public Subnet: 10.0.1.0/24] ──── AZ-1
│       Web Servers (EC2)
│       ALB (Application Load Balancer)
│       NAT Gateway
│       ↕ Internet Gateway
│
├── [Private Subnet: 10.0.10.0/24] ── AZ-1
│       App Servers (EC2)
│       (outbound via NAT Gateway → internet for updates)
│
└── [Isolated Subnet: 10.0.20.0/24] ─ AZ-1
        RDS Database
        (No route to internet, ever)
```

**Component Breakdown:**

**Tier 1 – Web Servers (Public Subnet):**
- Attached to **Internet Gateway** via Route Table: `0.0.0.0/0 → IGW`
- **Security Group:** Allow port 80/443 inbound from `0.0.0.0/0`; allow SSH only from your IP
- Hosts the ALB; web servers respond to public traffic

**Tier 2 – App Servers (Private Subnet):**
- Route Table: `0.0.0.0/0 → NAT Gateway` (allows outbound-only internet)
- **Security Group:** Allow inbound only from Tier 1 Security Group (not from internet)
- Cannot be reached from the internet; can reach the internet via NAT for updates/patches

**Tier 3 – Database (Isolated Subnet):**
- Route Table: **No default route** (`0.0.0.0/0` entry removed entirely)
- **Security Group:** Allow inbound port 5432 (PostgreSQL) or 3306 (MySQL) **only** from Tier 2 Security Group
- Completely isolated — zero internet exposure

**NACL Layer (Defense-in-Depth):**

```
Isolated Subnet NACL:
  Inbound:  Allow TCP 5432 from 10.0.10.0/24 (App Subnet)
  Outbound: Allow TCP ephemeral ports to 10.0.10.0/24
  Deny all other traffic (default rule)
```

**Key Principle:** Security Groups are stateful (return traffic auto-allowed); NACLs are stateless (must explicitly allow both directions). Use both for defense-in-depth.

---

## Day 5: Security in AWS

### 🔍 Security in AWS – Core Services & Concepts

AWS security is multi-layered, covering identity, infrastructure, data, and threat detection. Key security services include:

| Service | Purpose |
|---------|---------|
| **IAM** | Access control for users, roles, and policies |
| **KMS** | Key Management Service — create and control encryption keys |
| **AWS Shield** | DDoS protection (Standard: free; Advanced: paid) |
| **AWS WAF** | Web Application Firewall — filter malicious HTTP requests |
| **GuardDuty** | Intelligent threat detection using ML (analyzes VPC flow logs, DNS, CloudTrail) |
| **Security Hub** | Centralized security findings dashboard |
| **Macie** | AI-powered sensitive data discovery in S3 (PII, credit cards) |
| **Inspector** | Automated vulnerability scanning for EC2 and container images |
| **CloudTrail** | Audit log of every API call made in your account |
| **Config** | Tracks AWS resource configuration changes over time |
| **Secrets Manager** | Store and auto-rotate secrets (DB passwords, API keys) |
| **Certificate Manager (ACM)** | Free SSL/TLS certificates for AWS resources |

**Encryption in AWS:**

- **In Transit:** Use TLS (ACM for certificates on ALB/CloudFront)
- **At Rest:** Enable S3 SSE-S3, SSE-KMS, or SSE-C; EBS encryption; RDS encryption
- **Key Hierarchy:** CMK (Customer Master Key) in KMS → Data Encryption Keys (DEKs) → Encrypted data

---

### 🧩 Scenario-Based Question

**Scenario:**
Your security audit reveals that:
1. Developer access keys are hard-coded in Lambda function code
2. S3 buckets containing customer PII are publicly readable
3. There is no alerting when someone logs in from an unusual geography

> **Question:** Identify the AWS security failures and prescribe a remediation plan using AWS-native services.

---

### ✅ Detailed Answer

**Issue 1: Hard-coded Access Keys in Lambda**

- **Risk:** Keys are exposed if code is committed to version control or decompiled.
- **Remediation:**
  - Delete the exposed keys immediately via IAM → revoke compromised credentials
  - Assign an **IAM Execution Role** to the Lambda function with only the permissions it needs
  - Use **AWS Secrets Manager** for any third-party API keys (with automatic rotation)
  - Enable **GuardDuty** — it will flag the exposed key if used from unexpected locations

```
Lambda Function
  └── IAM Execution Role (e.g., lambda-s3-read-role)
        └── Policy: S3:GetObject on specific bucket ARN only
```

**Issue 2: Public S3 Buckets with PII**

- **Risk:** Anyone on the internet can read sensitive customer data — GDPR/CCPA violation risk.
- **Remediation:**
  - Enable **S3 Block Public Access** at the account level (blocks all public ACLs/policies)
  - Enable **Amazon Macie** to scan existing buckets and classify sensitive data
  - Apply **bucket policies** allowing access only to specific IAM roles/principals
  - Enable **S3 Server-Side Encryption** with KMS (SSE-KMS)
  - Turn on **S3 Access Logging** and ship to a separate audit bucket

```json
{
  "Effect": "Deny",
  "Principal": "*",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::customer-data-bucket/*",
  "Condition": {
    "Bool": { "aws:SecureTransport": "false" }
  }
}
```

**Issue 3: No Geo-Based Login Alerting**

- **Risk:** Compromised credentials used from foreign IPs go undetected.
- **Remediation:**
  - Enable **Amazon GuardDuty** — automatically detects `UnauthorizedAccess:IAMUser/ConsoleLoginSuccess.B` (login from unusual location)
  - Create a **CloudWatch Events Rule** → trigger **SNS** → email/Slack alert on GuardDuty findings
  - Enable **CloudTrail** with log file validation and ship logs to S3 + CloudWatch Logs
  - Set **IAM Condition** to deny console login from non-approved IP ranges

```json
{
  "Effect": "Deny",
  "Action": "aws:*",
  "Resource": "*",
  "Condition": {
    "NotIpAddress": {
      "aws:SourceIp": ["203.0.113.0/24"]
    }
  }
}
```

---

## Day 6: Route 53 – DNS Management

### 🔍 What is Route 53?

**Amazon Route 53** is a highly available, scalable, cloud-based DNS (Domain Name System) web service. The name refers to TCP/UDP port 53, the standard DNS port. Route 53 performs three main functions: **domain registration**, **DNS routing**, and **health checking**.

**Key Concepts:**

- **Hosted Zone:** Container for DNS records for a domain. Public (internet) or Private (VPC-internal).
- **Record Types:**

| Record | Purpose |
|--------|---------|
| `A` | Maps domain → IPv4 address |
| `AAAA` | Maps domain → IPv6 address |
| `CNAME` | Maps domain → another domain name (not for apex/root) |
| `Alias` | AWS-specific — maps to AWS resource (ALB, CloudFront, S3). Works at apex. |
| `MX` | Mail exchange server |
| `TXT` | Verification and SPF/DKIM records |
| `NS` | Name server records |

**Routing Policies:**

| Policy | Use Case |
|--------|---------|
| **Simple** | Single resource, no health checks |
| **Weighted** | A/B testing, canary deployments (e.g., 90% v1, 10% v2) |
| **Latency-based** | Route to lowest-latency region for the user |
| **Failover** | Active-passive DR setup |
| **Geolocation** | Route based on user's geographic location |
| **Geoproximity** | Route based on location + bias (Traffic Flow only) |
| **Multi-Value** | Return multiple healthy IPs (simple load balancing with health checks) |

---

### 🧩 Scenario-Based Question

**Scenario:**
Your SaaS application is deployed in two AWS Regions: `us-east-1` (primary) and `eu-west-1` (DR). Normally, all traffic should go to `us-east-1`. If the primary Region fails health checks, traffic must automatically failover to `eu-west-1` — with zero manual intervention.

> **Question:** Configure a Route 53 setup to achieve automatic DNS-based failover between two regions.

---

### ✅ Detailed Answer

**Route 53 Failover Configuration:**

**Step 1: Create Health Checks**

```
Health Check 1 (Primary):
  Protocol: HTTPS
  Endpoint: alb-us-east-1.amazonaws.com (your primary ALB DNS)
  Path: /health
  Interval: 10 seconds
  Failure threshold: 3 consecutive failures

Health Check 2 (Secondary):
  Same settings for eu-west-1 ALB
```

**Step 2: Create DNS Records**

```
Hosted Zone: myapp.com

Record 1:
  Name:          myapp.com
  Type:          A (Alias)
  Alias Target:  ALB in us-east-1
  Routing Policy: Failover
  Failover Type:  PRIMARY
  Health Check:   Health Check 1 (us-east-1)
  TTL:            60 seconds

Record 2:
  Name:          myapp.com
  Type:          A (Alias)
  Alias Target:  ALB in eu-west-1
  Routing Policy: Failover
  Failover Type:  SECONDARY
  Health Check:   Health Check 2 (eu-west-1)
  TTL:            60 seconds
```

**Failover Flow:**

```
User DNS query for myapp.com
         │
    Route 53 evaluates Health Check 1
         │
   ┌─────┴──────────────────┐
   │ Primary HEALTHY         │ Primary UNHEALTHY
   │                         │
   ↓                         ↓
us-east-1 ALB          eu-west-1 ALB
(normal traffic)       (automatic failover)
```

**Important Considerations:**
- Use **low TTL (60s)** so DNS caches expire quickly during failover events.
- Use **Alias records** (not CNAME) for AWS resources — they are free, resolve faster, and work at the zone apex (`myapp.com` not just `www.myapp.com`).
- Health checks can monitor **CloudWatch alarms** (not just HTTP endpoints) — useful for checking app-level metrics like database connectivity.
- Combine with **Route 53 Application Recovery Controller** for multi-AZ and multi-region recovery at scale.

---

## Day 7: Secure VPC Setup

### 🔍 What is a Secure VPC Setup?

A **Secure VPC Setup** is an architectural pattern that combines multiple AWS networking and security controls into a hardened, production-grade environment. It goes beyond basic VPC creation to enforce defense-in-depth, network segmentation, encryption in transit, and complete auditability.

**Secure VPC Pillars:**

| Pillar | Controls |
|--------|---------|
| **Network Segmentation** | Public/Private/Isolated subnets, Security Groups, NACLs |
| **Access Control** | Bastion Host or AWS Systems Manager Session Manager |
| **Traffic Monitoring** | VPC Flow Logs → CloudWatch/S3 |
| **Threat Detection** | GuardDuty analyzing VPC Flow Logs |
| **Connectivity** | VPN/Direct Connect for on-premises; VPC Peering/Transit Gateway for multi-VPC |
| **Endpoint Security** | VPC Endpoints (Gateway/Interface) to keep traffic off the internet |

**VPC Endpoints — Key Concept:**

Without VPC Endpoints, private subnet resources accessing S3 or DynamoDB send traffic out through the NAT Gateway → internet → AWS. With **Gateway Endpoints** (for S3/DynamoDB), traffic stays entirely within AWS's private network — more secure and cheaper (no NAT data charges).

---

### 🧩 Scenario-Based Question

**Scenario:**
A financial services company requires:
1. EC2 instances in a private subnet must access S3 **without any data leaving the AWS network**
2. Engineers should be able to access private EC2 instances for debugging **without opening port 22 to the internet**
3. All network traffic in the VPC must be **logged and retained for 90 days** for compliance

> **Question:** Design a secure, compliant VPC configuration that meets all three requirements.

---

### ✅ Detailed Answer

**Requirement 1: Private S3 Access via VPC Gateway Endpoint**

```
# Terraform-style pseudocode for clarity
resource "aws_vpc_endpoint" "s3" {
  vpc_id            = aws_vpc.main.id
  service_name      = "com.amazonaws.ap-south-1.s3"
  vpc_endpoint_type = "Gateway"
  route_table_ids   = [aws_route_table.private.id]
}
```

- This adds a route to the private subnet's route table: `S3 prefix list → vpce-xxxxx`
- All S3 traffic from private instances routes through AWS backbone — **never touches the internet**
- Apply an **Endpoint Policy** to restrict which S3 buckets can be accessed:

```json
{
  "Statement": [{
    "Effect": "Allow",
    "Principal": "*",
    "Action": ["s3:GetObject", "s3:PutObject"],
    "Resource": "arn:aws:s3:::company-data-bucket/*"
  }]
}
```

**Requirement 2: SSH-less Access with AWS Systems Manager Session Manager**

- **No bastion host needed** — eliminates attack surface of an internet-facing SSH server
- **No port 22 open** on Security Groups — zero inbound rules needed for management access
- Setup:
  1. Attach **AmazonSSMManagedInstanceCore** IAM policy to the EC2 IAM Role
  2. Create **VPC Interface Endpoints** for SSM (3 endpoints required):
     - `com.amazonaws.region.ssm`
     - `com.amazonaws.region.ssmmessages`
     - `com.amazonaws.region.ec2messages`
  3. Engineers connect via: `aws ssm start-session --target i-0abc123def456`

```
Engineer's Machine
      │
   AWS Console / CLI
      │
   SSM Service (via VPC Interface Endpoint)
      │
   EC2 Instance (private subnet, NO port 22 open)
```

**Requirement 3: VPC Flow Logs for 90-Day Compliance**

```
# Enable VPC Flow Logs
Destination: CloudWatch Logs Group  →  /vpc/flowlogs/prod
             (or S3 bucket with lifecycle policy)

Log Format: ${version} ${account-id} ${interface-id} ${srcaddr} 
            ${dstaddr} ${srcport} ${dstport} ${protocol} 
            ${packets} ${bytes} ${start} ${end} ${action} ${log-status}

Retention:
  CloudWatch Log Group retention: 90 days
  (or S3 lifecycle: transition to Glacier after 30 days, retain 90 days total)
```

- Enable **GuardDuty** to continuously analyze these flow logs for anomalies (port scanning, crypto mining, exfiltration patterns).
- Create **CloudWatch Metric Filters** to alert on rejected traffic patterns (e.g., sudden spike in REJECT actions).

**Complete Secure VPC Architecture:**

```
VPC: 10.0.0.0/16
│
├── Public Subnet ──────── ALB, NAT Gateway
│       ↕ IGW
│
├── Private Subnet ─────── EC2 App Servers
│       ↕ NAT Gateway (outbound only, for OS patches)
│       ↕ VPC Endpoint (Gateway) → S3
│       ↕ VPC Endpoint (Interface) → SSM, SSM Messages, EC2 Messages
│
└── Isolated Subnet ─────── RDS, ElastiCache
        No internet route

Monitoring: VPC Flow Logs → CloudWatch Logs (90-day retention)
Detection:  GuardDuty → SecurityHub → SNS Alerts
Access:     SSM Session Manager (no SSH, no bastion)
```

---

## Day 8: Interview Questions & Review

### 🔍 Overview

This final day consolidates all topics into a focused interview preparation session. Questions span from foundational concepts to advanced architectural scenarios — the types commonly asked in **Cloud Engineer**, **DevOps Engineer**, and **Solutions Architect** interviews.

---

### ❓ Question 1: IAM Roles vs Users

**Q: When would you use an IAM Role instead of an IAM User? Give a real-world example.**

**Answer:**

Use **IAM Roles** when the entity is an AWS service or application (not a human), or when temporary credentials are needed.

| Scenario | Solution |
|----------|---------|
| EC2 instance needs to read from S3 | IAM Role attached to EC2 |
| Lambda function writes to DynamoDB | IAM Execution Role for Lambda |
| Cross-account access | Role in Account B, trusted by Account A |
| Federated SSO login (Okta/AD) | Role assumed via SAML/OIDC |
| Human developer daily work | IAM User in appropriate Group |

**Real-world Example:** Instead of storing AWS access keys in your EC2 app's `~/.aws/credentials`, attach an IAM Role to the instance. The AWS SDK automatically retrieves temporary credentials from the **Instance Metadata Service (IMDS)** — no key management, no rotation, no leak risk.

---

### ❓ Question 2: How Does a NAT Gateway Work?

**Q: Explain the difference between an Internet Gateway and a NAT Gateway. When would you use each?**

**Answer:**

| Feature | Internet Gateway | NAT Gateway |
|---------|-----------------|-------------|
| Direction | Bidirectional | Outbound only |
| Used for | Public subnets | Private subnets |
| Public IP required | Yes (on instance) | Managed by AWS |
| Cost | Free | ~$0.045/hr + data |

**Internet Gateway (IGW):**
- Allows resources in **public subnets** to send and receive traffic from the internet.
- Instance must have a public/Elastic IP and a route table entry: `0.0.0.0/0 → igw-xxxxx`

**NAT Gateway:**
- Allows resources in **private subnets** to initiate outbound connections (OS updates, API calls) without being reachable from the internet.
- Lives in a **public subnet** with its own Elastic IP.
- Private subnet route table: `0.0.0.0/0 → nat-xxxxx`

```
Private EC2 → NAT Gateway (public subnet) → IGW → Internet
Internet → IGW → ??? (NAT blocks inbound — private EC2 is unreachable)
```

---

### ❓ Question 3: S3 Consistency Model

**Q: A developer complains that immediately after uploading a file to S3, their application can't find it. What would you investigate?**

**Answer:**

Since **December 2020, Amazon S3 provides strong read-after-write consistency** for all operations — PUTs, GETs, and LISTs. This means after a successful `PutObject`, any subsequent `GetObject` or `ListObjects` will immediately reflect the new file.

**Possible Root Causes to Investigate:**

1. **Application-side caching:** The app might be caching a previous `ListObjects` result. Check for in-memory or CDN cache layers.
2. **CDN/CloudFront caching:** If S3 is behind CloudFront, the CDN might be serving a cached response. Use cache invalidation or set short TTLs for dynamic content.
3. **Race condition in code:** The upload might not have completed before the read was triggered (check for proper `await`/callback handling).
4. **Wrong bucket/key:** Verify the upload and read operations target the exact same bucket name and object key (S3 keys are case-sensitive).
5. **Cross-region:** If the upload hit a different Region than the read due to misconfiguration, the file would not be found.

---

### ❓ Question 4: High Availability Architecture

**Q: Design a highly available, auto-scaling web application on AWS that can handle 10x traffic spikes without downtime.**

**Answer:**

```
                    [Route 53]
                         │
              [CloudFront CDN] ← Static assets from S3
                         │
         [Application Load Balancer]
         (Multi-AZ, HTTPS with ACM cert)
                         │
        ┌────────────────┴────────────────┐
   [AZ-1: Private Subnet]          [AZ-2: Private Subnet]
   [EC2 Auto Scaling Group]        [EC2 Auto Scaling Group]
   Min: 2, Max: 20 instances       Min: 2, Max: 20 instances
                         │
         [RDS Aurora (Multi-AZ)]
         Writer: AZ-1 | Reader: AZ-2
                         │
         [ElastiCache Redis]
         (Session store, query cache)
```

**Auto Scaling Policy:**
- Scale out when CPU > 60% for 2 consecutive minutes
- Scale in when CPU < 20% for 10 minutes (conservative to avoid thrashing)
- Use **Target Tracking** on `ALBRequestCountPerTarget` metric for traffic-based scaling

**Additional HA Measures:**
- ALB health checks remove unhealthy instances within 30 seconds
- RDS Multi-AZ automatic failover in ~30–60 seconds
- S3 + CloudFront for static assets (99.99% availability SLA)
- Route 53 health checks with failover to a DR region if needed

---

### ❓ Question 5: Security Group vs NACL

**Q: A security team asks you to block a specific malicious IP address (`203.0.113.99`) from accessing any resource in a subnet. Should you use a Security Group or a Network ACL?**

**Answer:**

Use a **Network ACL (NACL)** — here's why:

| Feature | Security Group | NACL |
|---------|---------------|------|
| Level | Instance/ENI | Subnet |
| State | Stateful | Stateless |
| Deny rules | ❌ No (allow only) | ✅ Yes |
| Rule order | All rules evaluated | Rules evaluated in order (lowest # first) |

**Security Groups cannot DENY** — they are allow-only. An IP not in any allow rule is implicitly denied, but you cannot explicitly block a specific IP while allowing all others.

**NACL Solution:**

```
NACL Rule:
  Rule #:   50
  Type:     All Traffic
  Protocol: All
  Port:     All
  Source:   203.0.113.99/32
  Action:   DENY

Rule #:   100
  Type:     HTTP/HTTPS
  Protocol: TCP
  Port:     80, 443
  Source:   0.0.0.0/0
  Action:   ALLOW
```

> Rule 50 is evaluated before Rule 100. Traffic from the malicious IP hits Rule 50 and is denied before reaching the allow rules.

**Remember:** NACLs are stateless — you must also add an **outbound DENY rule** for the same IP (for any traffic you may be sending back to it), though in practice blocking inbound is usually sufficient.

---

### 📋 Quick-Reference Cheat Sheet

```
IAM:       Users > Groups > Policies | Roles for services | MFA always
EC2:       AMI + Instance Type + SG + Key Pair + User Data
VPC:       CIDR → Subnets → Route Tables → IGW/NAT → SG + NACL
S3:        Block Public Access | SSE-KMS | Versioning | Lifecycle
Route 53:  Hosted Zone → Records → Routing Policy → Health Checks
Security:  GuardDuty + CloudTrail + Config + Macie + Inspector
Failover:  Route53 Failover → ALB Multi-AZ → RDS Multi-AZ → Auto Scaling
Costs:     On-Demand > RI 1yr > RI 3yr | Spot = cheapest for tolerant workloads
```

---

## 🎓 Learning Resources

- [AWS Official Documentation](https://docs.aws.amazon.com)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [AWS Certified Solutions Architect – Associate](https://aws.amazon.com/certification/certified-solutions-architect-associate/)
- [AWS Free Tier](https://aws.amazon.com/free/) — Practice everything hands-on
- [AWS Architecture Center](https://aws.amazon.com/architecture/)

---

> ⭐ **Tip:** After reading each day's content, spin up the relevant services in a **Free Tier account** and build the architectures yourself. Hands-on practice is the fastest path from understanding to mastery.

---

*Generated as part of an 8-Day AWS Learning Plan | GitHub-Ready Markdown*
