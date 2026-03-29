# 🏗️ AWS Three-Tier Architecture

![AWS](https://img.shields.io/badge/AWS-Cloud-orange?style=for-the-badge&logo=amazon-aws)
![VPC](https://img.shields.io/badge/VPC-Multi--AZ-blue?style=for-the-badge&logo=amazon-aws)
![Aurora](https://img.shields.io/badge/Database-Amazon%20Aurora-blue?style=for-the-badge&logo=amazon-aws)
![EC2](https://img.shields.io/badge/Compute-Amazon%20EC2-orange?style=for-the-badge&logo=amazon-aws)
![ELB](https://img.shields.io/badge/Load%20Balancer-ELB-purple?style=for-the-badge&logo=amazon-aws)

A highly available, fault-tolerant **three-tier web application architecture** on AWS, spanning **two Availability Zones (AZ1 & AZ2)** within a single **VPC**. This setup separates concerns into Web, Application, and Database tiers for maximum scalability and security.

---

## 📐 Architecture Overview

```
                          ┌─────────────────────────────────────────────────────────────────┐
                          │                          VPC                                     │
                          │                                                                  │
                          │   ┌─── Web Tier ────┐   ┌─── App Tier ────┐   ┌── DB Tier ───┐ │
                          │   │  (Public Subnet) │   │ (Private Subnet)│   │(Private Subnet│ │
                          │   │                  │   │                 │   │               │ │
           ┌──────────┐   │   │  AZ1 ┌────────┐ │   │ AZ1 ┌────────┐ │   │  ┌──────────┐ │ │
           │ Internet │   │   │      │  EC2   │ │   │     │  EC2   │─┼───┼─▶│  Aurora  │ │ │
           │ Gateway  │───┼──▶│ ELB  └────────┘ │   │ ELB └────────┘ │   │  │ Primary  │ │ │
           └──────────┘   │   │      ┌────────┐ │   │     ┌────────┐ │   │  └──────────┘ │ │
                          │   │  AZ2 │  EC2   │ │   │ AZ2 │  EC2   │─┼───┼─▶┌──────────┐ │ │
                          │   │      └────────┘ │   │     └────────┘ │   │  │  Aurora  │ │ │
                          │   └─────────────────┘   └────────────────┘   │  │ Replica  │ │ │
                          │                                               │  └──────────┘ │ │
                          │                                               └───────────────┘ │
                          └─────────────────────────────────────────────────────────────────┘
```

---

## 🗂️ Table of Contents

- [Architecture Overview](#-architecture-overview)
- [Architecture Components](#-architecture-components)
- [Tier Breakdown](#-tier-breakdown)
  - [Web Tier](#1️⃣-web-tier)
  - [App Tier](#2️⃣-app-tier)
  - [Database Tier](#3️⃣-database-tier)
- [Network Design](#-network-design)
- [High Availability & Fault Tolerance](#-high-availability--fault-tolerance)
- [Security Design](#-security-design)
- [Traffic Flow](#-traffic-flow)
- [Prerequisites](#-prerequisites)
- [Deployment Steps](#-deployment-steps)
- [Cost Considerations](#-cost-considerations)
- [Best Practices](#-best-practices)

---

## 🧩 Architecture Components

| Component | Service | Tier | Subnet Type |
|---|---|---|---|
| 🌐 Entry Point | Internet Gateway | Edge | — |
| ⚖️ Load Balancer | Elastic Load Balancing (ELB) | Web | Public |
| 🖥️ Web Servers | Amazon EC2 (×2) | Web | Public |
| ⚙️ App Servers | Amazon EC2 (×2) | App | Private |
| 🗄️ Primary DB | Amazon Aurora | Database | Private |
| 📖 Read Replica | Amazon Aurora Replica | Database | Private |

---

## 🏛️ Tier Breakdown

### 1️⃣ Web Tier

> **Location:** Public Subnets — AZ1 & AZ2  
> **Access:** Publicly reachable via Internet Gateway

The Web Tier is the entry point for all user traffic. It hosts the front-facing EC2 instances behind an **Elastic Load Balancer (ELB)**.

```
Internet ──▶ Internet Gateway ──▶ ELB ──▶ EC2 (AZ1 - Public Subnet)
                                      └──▶ EC2 (AZ2 - Public Subnet)
```

**Key responsibilities:**
- Serve static content and UI assets
- Handle HTTP/HTTPS termination
- Forward dynamic requests to the App Tier
- Absorb traffic spikes with auto-scaling

**AWS Services Used:**
- `Amazon EC2` — Web server compute (e.g., Nginx / Apache)
- `Elastic Load Balancer (ELB)` — Distributes incoming traffic across AZs
- `Internet Gateway` — Enables internet connectivity to the VPC

---

### 2️⃣ App Tier

> **Location:** Private Subnets — AZ1 & AZ2  
> **Access:** Internal only (no direct internet exposure)

The Application Tier handles all business logic. It receives requests from the Web Tier via an **internal ELB** and communicates with the Database Tier.

```
Web EC2 ──▶ Internal ELB ──▶ App EC2 (AZ1 - Private Subnet)
                         └──▶ App EC2 (AZ2 - Private Subnet)
```

**Key responsibilities:**
- Process business logic and API calls
- Authenticate and authorize requests
- Query the Database Tier
- Never directly exposed to the internet

**AWS Services Used:**
- `Amazon EC2` — Application server compute (e.g., Node.js / Java / Python)
- `Internal ELB` — Balances load between App Tier instances

---

### 3️⃣ Database Tier

> **Location:** Private Subnets — AZ1 & AZ2  
> **Access:** Internal only (accessible only from App Tier)

The Database Tier provides persistent, highly available storage using **Amazon Aurora** with a primary instance and a read replica.

```
App EC2 ──▶ Aurora Primary DB (AZ1 - Private Subnet)
        └──▶ Aurora Read Replica (AZ2 - Private Subnet)
```

**Key responsibilities:**
- Store and manage application data
- Handle read/write separation (writes → Primary, reads → Replica)
- Automatic failover with Aurora Multi-AZ
- Continuous backup and point-in-time recovery

**AWS Services Used:**
- `Amazon Aurora Primary` — Handles all write operations
- `Amazon Aurora Read Replica` — Offloads read traffic, provides failover

---

## 🌐 Network Design

```
VPC (e.g., 10.0.0.0/16)
│
├── AZ1
│   ├── Public Subnet  (10.0.1.0/24)  ── Web Tier EC2
│   ├── Private Subnet (10.0.2.0/24)  ── App Tier EC2
│   └── Private Subnet (10.0.3.0/24)  ── Aurora Primary DB
│
└── AZ2
    ├── Public Subnet  (10.0.4.0/24)  ── Web Tier EC2
    ├── Private Subnet (10.0.5.0/24)  ── App Tier EC2
    └── Private Subnet (10.0.6.0/24)  ── Aurora Read Replica
```

| Subnet | CIDR (Example) | AZ | Purpose |
|---|---|---|---|
| Public Subnet 1 | 10.0.1.0/24 | AZ1 | Web EC2 |
| Public Subnet 2 | 10.0.4.0/24 | AZ2 | Web EC2 |
| Private Subnet 1 | 10.0.2.0/24 | AZ1 | App EC2 |
| Private Subnet 2 | 10.0.5.0/24 | AZ2 | App EC2 |
| Private Subnet 3 | 10.0.3.0/24 | AZ1 | Aurora Primary |
| Private Subnet 4 | 10.0.6.0/24 | AZ2 | Aurora Replica |

---

## 🔁 High Availability & Fault Tolerance

This architecture is designed to survive the complete failure of a single Availability Zone:

| Failure Scenario | Impact | Recovery |
|---|---|---|
| AZ1 goes down | Web & App EC2 in AZ1 unreachable | ELB routes all traffic to AZ2 automatically |
| AZ2 goes down | Web & App EC2 in AZ2 unreachable | ELB routes all traffic to AZ1 automatically |
| Primary DB fails | Writes temporarily unavailable | Aurora auto-promotes Read Replica to Primary |
| Single EC2 fails | One instance down | ELB health check removes it; traffic continues |

---

## 🔐 Security Design

Security is enforced at every tier using **Security Groups** and **Network ACLs**:

```
┌─────────────────────────────────────────────────────┐
│                Security Group Rules                  │
│                                                      │
│  Internet Gateway                                    │
│       │ Allows: HTTP (80), HTTPS (443) from 0.0.0.0/0│
│       ▼                                              │
│  Web Tier (Public Subnet)                            │
│       │ Allows: traffic only TO App Tier SG          │
│       ▼                                              │
│  App Tier (Private Subnet)                           │
│       │ Allows: traffic only FROM Web Tier SG        │
│       │ Allows: outbound only TO DB Tier SG          │
│       ▼                                              │
│  DB Tier (Private Subnet)                            │
│       Allows: traffic only FROM App Tier SG          │
│       Port: 3306 (MySQL) or 5432 (PostgreSQL)        │
└─────────────────────────────────────────────────────┘
```

**Principles applied:**
- ✅ **Least Privilege** — Each tier only accepts traffic from the tier directly above it
- ✅ **No direct DB access** — Database is never exposed beyond the App Tier
- ✅ **Private subnets** — App and DB tiers have no public IPs
- ✅ **Encrypted data** — Aurora supports encryption at rest and in transit

---

## 🚦 Traffic Flow

Step-by-step request lifecycle:

```
Step 1: User sends HTTPS request
        User Browser ──▶ Internet Gateway

Step 2: ELB receives and balances traffic
        Internet Gateway ──▶ ELB (Public Subnet)

Step 3: ELB forwards to Web EC2 instance
        ELB ──▶ EC2 (AZ1 or AZ2, Public Subnet)

Step 4: Web EC2 forwards dynamic request to App Tier
        Web EC2 ──▶ Internal ELB ──▶ App EC2 (Private Subnet)

Step 5: App EC2 queries the database
        App EC2 ──▶ Aurora Primary DB  (for writes)
        App EC2 ──▶ Aurora Read Replica (for reads)

Step 6: Response travels back up the chain
        DB ──▶ App EC2 ──▶ Web EC2 ──▶ ELB ──▶ User
```

---

## ✅ Prerequisites

Before deploying, ensure you have the following:

- [ ] An active **AWS Account**
- [ ] **AWS CLI** installed and configured (`aws configure`)
- [ ] Sufficient **IAM permissions** (EC2, VPC, RDS, ELB)
- [ ] An **EC2 Key Pair** for SSH access
- [ ] Basic knowledge of **VPC, Subnets, and Security Groups**

---

## 🚀 Deployment Steps

### Step 1 — Create the VPC

1. Go to **AWS Console → VPC → Create VPC**
2. Set CIDR block: `10.0.0.0/16`
3. Enable **DNS hostnames** and **DNS resolution**

### Step 2 — Create Subnets

Create **6 subnets** across 2 AZs:

| # | Name | CIDR | AZ | Type |
|---|---|---|---|---|
| 1 | web-public-az1 | 10.0.1.0/24 | AZ1 | Public |
| 2 | web-public-az2 | 10.0.4.0/24 | AZ2 | Public |
| 3 | app-private-az1 | 10.0.2.0/24 | AZ1 | Private |
| 4 | app-private-az2 | 10.0.5.0/24 | AZ2 | Private |
| 5 | db-private-az1 | 10.0.3.0/24 | AZ1 | Private |
| 6 | db-private-az2 | 10.0.6.0/24 | AZ2 | Private |

### Step 3 — Set Up Internet Gateway & Route Tables

1. **Create and attach** an Internet Gateway to the VPC
2. Create a **Public Route Table** → add route `0.0.0.0/0 → IGW`
3. Associate the **public subnets** with the public route table
4. Create a **Private Route Table** (no IGW route) for private subnets

### Step 4 — Configure Security Groups

Create three security groups:

**SG-Web (Web Tier)**
```
Inbound:  HTTP (80) from 0.0.0.0/0
          HTTPS (443) from 0.0.0.0/0
Outbound: All traffic to SG-App
```

**SG-App (App Tier)**
```
Inbound:  All traffic from SG-Web
Outbound: MySQL/Aurora (3306) to SG-DB
```

**SG-DB (Database Tier)**
```
Inbound:  MySQL/Aurora (3306) from SG-App
Outbound: All traffic (for patch updates via NAT)
```

### Step 5 — Launch EC2 Instances

**Web Tier (×2):**
1. AMI: Amazon Linux 2 (or your preferred OS)
2. Instance type: `t3.micro` (or as needed)
3. Subnet: `web-public-az1` and `web-public-az2`
4. Security Group: `SG-Web`
5. Enable **Auto-assign Public IP**
6. Install and configure your web server (Nginx/Apache)

**App Tier (×2):**
1. AMI: Amazon Linux 2
2. Instance type: `t3.micro`
3. Subnet: `app-private-az1` and `app-private-az2`
4. Security Group: `SG-App`
5. **Disable** Auto-assign Public IP
6. Install and configure your application runtime

### Step 6 — Set Up Elastic Load Balancers

**External ELB (Web Tier):**
1. Go to **EC2 → Load Balancers → Create**
2. Type: **Application Load Balancer**
3. Scheme: **Internet-facing**
4. Subnets: Select both **public subnets**
5. Target Group: Register both **Web EC2 instances**
6. Listener: HTTP (80) / HTTPS (443)

**Internal ELB (App Tier):**
1. Type: **Application Load Balancer**
2. Scheme: **Internal**
3. Subnets: Select both **private app subnets**
4. Target Group: Register both **App EC2 instances**

### Step 7 — Create Amazon Aurora Database

1. Go to **RDS → Create Database**
2. Engine: **Amazon Aurora** (MySQL or PostgreSQL compatible)
3. Template: **Production**
4. Multi-AZ: **Enable**
5. DB Subnet Group: Create with `db-private-az1` and `db-private-az2`
6. Security Group: `SG-DB`
7. Note the **Primary endpoint** (writes) and **Reader endpoint** (reads)

### Step 8 — Configure App Tier to Connect to DB

Update your application's database configuration:

```bash
# Example environment variables for your App EC2
DB_WRITE_HOST=<aurora-primary-endpoint>
DB_READ_HOST=<aurora-reader-endpoint>
DB_PORT=3306
DB_NAME=myappdb
DB_USER=admin
DB_PASSWORD=<your-secure-password>
```

### Step 9 — Test the Architecture

```bash
# 1. Test ELB DNS resolves
curl http://<external-elb-dns-name>

# 2. SSH into Web EC2 (via bastion or EC2 Instance Connect)
ssh -i your-key.pem ec2-user@<web-ec2-public-ip>

# 3. Test connectivity to App Tier from Web EC2
curl http://<internal-elb-dns>

# 4. Test DB connectivity from App EC2
mysql -h <aurora-primary-endpoint> -u admin -p
```

---

## 💰 Cost Considerations

| Service | Typical Cost Factor |
|---|---|
| EC2 (×4 instances) | Instance type & hours |
| ELB (×2) | Per LCU + hourly |
| Amazon Aurora | Per ACU + storage |
| Data Transfer | Outbound internet traffic |
| NAT Gateway | If added for private subnet outbound |

> 💡 **Tip:** Use **AWS Cost Explorer** and set a **Billing Alert** before deploying to production.

---

## 📋 Best Practices

- 🔒 **Never store secrets in code** — Use **AWS Secrets Manager** or **Parameter Store** for DB credentials
- 📈 **Enable Auto Scaling** on EC2 instances in Web and App Tiers to handle variable load
- 🛡️ **Enable AWS WAF** on the external ELB to protect against common web exploits
- 📊 **Set up CloudWatch** dashboards and alarms for CPU, memory, and DB metrics
- 🗂️ **Enable VPC Flow Logs** for network traffic visibility and security auditing
- 🔄 **Test failover regularly** — Simulate AZ failures to verify HA behavior
- 💾 **Enable automated Aurora backups** with a minimum 7-day retention window
- 🌍 **Use Route 53** for DNS management and health-check-based failover

---

## 📎 Reference Architecture

![AWS Three-Tier Architecture](./architecture-diagram.png)

> ℹ️ *Place your architecture screenshot in the repo root as `architecture-diagram.png` to render the image above.*

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).



> Built with ❤️ on AWS | Designed for High Availability & Production Workloads
