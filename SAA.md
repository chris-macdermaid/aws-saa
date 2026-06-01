# AWS Solutions Architect Associate (SAA-C03) Cram Guide

---

# Exam Strategy

## Read the Last Sentence First

Many AWS questions are long.

Read:

```text
Which solution is MOST cost-effective?
Which solution requires the LEAST operational overhead?
Which solution provides the HIGHEST availability?
```

before reading the scenario.

---

## AWS Favors

- Managed Services
- Serverless
- Least Operational Overhead
- Auto Scaling
- Multi-AZ
- High Availability

---

## Common AWS Exam Patterns

| Requirement | Usually Wants |
|------------|------------|
| Least administration | Managed Service |
| Temporary credentials | IAM Role |
| Unpredictable traffic | Auto Scaling / On-Demand |
| Global users | CloudFront |
| Read-heavy | Cache |
| Analytics | Athena / Redshift |
| Archive | Glacier |

---

# IAM

## Core Concepts

| Object | Purpose |
|----------|----------|
| User | Person |
| Group | Collection of users |
| Role | Temporary credentials |
| Policy | Permissions |

---

## Policy Types

| Type | Attached To | Principal? |
|--------|--------|--------|
| Identity Policy | User/Group/Role | No |
| Resource Policy | Resource | Usually Yes |
| Trust Policy | Role | Yes |

---

## IAM Policy JSON Structure

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "OptionalStatementId",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-bucket/*",
      "Condition": { "StringEquals": { "aws:RequestedRegion": "us-east-1" } }
    }
  ]
}
```

| Element | Required? | Notes |
|---------|-----------|-------|
| `Version` | Recommended | Always use `"2012-10-17"` (older `2008-10-17` lacks policy variables) |
| `Statement` | Yes | Array of one or more permission statements |
| `Sid` | No | Human-readable statement identifier |
| `Effect` | Yes | `"Allow"` or `"Deny"` — nothing else |
| `Action` | Yes* | Service action(s) e.g. `s3:PutObject`, `ec2:*`, `["s3:Get*","s3:List*"]` |
| `Resource` | Yes* | ARN(s) the action applies to; `"*"` means all resources |
| `Principal` | Resource/trust policies only | Who the policy applies to (IAM identity policies omit this) |
| `Condition` | No | Fine-grained conditions (MFA, IP range, time, tags, etc.) |

**Not-variants** (advanced — can appear on exam):

| Element | Meaning |
|---------|---------|
| `NotAction` | Match every action **except** the listed ones |
| `NotResource` | Match every resource **except** the listed ones |
| `NotPrincipal` | Match every principal **except** the listed ones (use carefully) |

Exam trap: `NotAction` with `Effect: Allow` = allow everything *except* those actions (common in permission boundary / break-glass policies).

---

## Most Important Rules

### Explicit Deny Wins

```text
Default Deny
↓
Allow
↓
Explicit Deny Wins
```

---

### Cross Account Access

Use:

```text
AssumeRole
```

Never share credentials.

---

### AWS Service Needs Access

Use:

```text
IAM Role
```

Not access keys.

---

## SCP

Service Control Policy

Used by:

```text
AWS Organizations
```

Controls:

```text
Maximum permissions
```

---

# VPC

## Core Concepts

| Concept | Meaning |
|----------|----------|
| VPC | Private network |
| Subnet | Portion of VPC |
| Route Table | Traffic rules |
| CIDR | IP range |

---

## CIDR Notation

CIDR = **Classless Inter-Domain Routing**. Written as `x.x.x.x/prefix`.

The **prefix** (slash number) tells you how many bits are the **network** portion. The remaining bits are the **host** portion.

```text
Total IPs = 2 ^ (32 - prefix)
```

### Quick Reference Table

| CIDR | Total IPs | AWS Usable IPs* | Common Use |
|------|-----------|-----------------|------------|
| /28 | 16 | **11** | Smallest allowed subnet |
| /27 | 32 | 27 | Small subnet |
| /26 | 64 | 59 | Small subnet |
| /25 | 128 | 123 | Medium subnet |
| /24 | 256 | **251** | Standard subnet (most common) |
| /23 | 512 | 507 | Larger subnet |
| /22 | 1,024 | 1,019 | Large subnet |
| /20 | 4,096 | 4,091 | Large subnet |
| /18 | 16,384 | 16,379 | Very large |
| /16 | 65,536 | **65,531** | Largest allowed VPC |

*AWS reserves 5 IPs per subnet — subtract 5 from total.

### Why AWS Reserves 5 IPs (exam question)

For subnet `10.0.0.0/24`, AWS reserves:

```text
10.0.0.0   — Network address
10.0.0.1   — VPC router
10.0.0.2   — AWS DNS resolver
10.0.0.3   — Reserved for future use
10.0.0.255 — Network broadcast (not used in AWS, but reserved)
```

Exam trap: "need 29 usable hosts → use /27 (32 - 5 = 27), NOT /28 (16 - 5 = 11)"

---

## CIDR Math on the Exam — How to Solve It

**Step 1:** Read the prefix → compute `2^(32-prefix)`
**Step 2:** Subtract 5 (AWS reserved)
**Step 3:** Compare to requirement

Example: "You need 100 instances. What is the smallest valid subnet?"
- /27 → 32 - 5 = 27 ❌ (too small)
- /25 → 128 - 5 = 123 ✅ (smallest that fits 100)

---

## AWS VPC CIDR Rules (exam favorites)

### VPC Allowed Block Sizes

```text
Minimum: /28  (16 IPs)
Maximum: /16  (65,536 IPs)
```

Anything outside /16–/28 is rejected.

### RFC 1918 Private Ranges (recommended)

```text
10.0.0.0/8       → 10.0.0.0 – 10.255.255.255
172.16.0.0/12    → 172.16.0.0 – 172.31.255.255
192.168.0.0/16   → 192.168.0.0 – 192.168.255.255
```

AWS does not require RFC 1918 but strongly recommends it. Public IP ranges can technically be used as VPC CIDRs but cause routing problems.

### Secondary CIDR Blocks

```text
Up to 4 secondary IPv4 CIDR blocks per VPC (5 total)
```

Rules:
- Cannot overlap with existing CIDRs in the VPC
- Cannot overlap with VPC peering partner CIDRs
- Cannot be a larger block that **contains** an existing CIDR
- 172.16.0.0/12 range secondary blocks have restrictions — check AWS docs

You **cannot resize** an existing CIDR block. Add a new secondary block instead.

### Non-Overlapping Rule — Critical for Peering

```text
If VPC A has 10.0.0.0/16
Then VPC B CANNOT use 10.0.0.0/24 (it overlaps)
VPC B must use a completely different range, e.g. 10.1.0.0/16
```

Overlapping CIDRs → peering connection **cannot be created**.
Transit Gateway also enforces this — non-overlapping CIDRs required.

### Subnet Rules

- Each subnet lives in **exactly one AZ** (cannot span AZs)
- Subnet CIDR must be within the VPC CIDR range
- Subnet CIDRs cannot overlap each other within the same VPC
- Subnets can be the same size as the VPC (one big subnet) or smaller

---

## CIDR Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Need 250 usable IPs in a subnet | /24 (256 - 5 = 251) |
| Need 10 usable IPs (smallest possible) | /28 (16 - 5 = 11) |
| Two VPCs need to peer; both have 10.0.0.0/16 | Cannot peer — overlapping CIDRs |
| VPC is full, need more IPs | Add a secondary CIDR block |
| How many IPs in a /23 subnet? | 512 total, 507 usable |
| Default VPC CIDR in AWS | 172.31.0.0/16 (with /20 subnets per AZ) |

---

## Public vs Private Subnet

### Public

Has route:

```text
0.0.0.0/0 → IGW
```

---

### Private

No route to Internet Gateway.

---

## Security Groups

- **Stateful** — return traffic is automatically allowed (no need for explicit outbound rule)
- **Instance/ENI level** — attached to network interfaces, not subnets
- **Allow rules only** — cannot explicitly deny; anything not allowed is implicitly denied
- Can reference other Security Groups as sources (not IP ranges only)
- Multiple SGs can be attached to one instance; rules are **unioned** (most permissive wins)
- No rule numbering — all rules evaluated before decision
- Changes take effect **immediately**

---

## NACL

- **Stateless** — return traffic must be explicitly allowed in both directions
- **Subnet level** — applies to all instances in the subnet
- **Allow and Deny** — can explicitly block specific IPs/ranges (SGs cannot)
- Rules processed in **ascending numerical order** — first match wins
- Last rule is always `* DENY ALL` (implicit, cannot delete)
- Default NACL: allows all inbound and outbound
- Custom NACL: denies all by default until rules added

### Rule Numbering (exam favorite)

```text
Rule 100 → ALLOW TCP 443 from 0.0.0.0/0
Rule 200 → DENY TCP from 203.0.113.0/24
Rule *   → DENY ALL (implicit)
```

- Rules evaluated **lowest number first**
- First match is applied — processing stops
- AWS recommends numbering in **increments of 100** (leaves room to insert rules)
- To block an IP **before** an allow rule, assign it a **lower rule number**

Exam trap: "block a specific IP" — use **NACL** (SGs cannot deny). Add DENY rule with a number **lower** than the ALLOW rule.

Exam trap: "ephemeral ports" — because NACLs are stateless, you must allow **outbound ephemeral ports (1024–65535)** in NACL rules for return traffic.

---

## Security Group vs NACL Comparison

| Feature | Security Group | NACL |
|---------|---------------|------|
| Level | Instance / ENI | Subnet |
| Stateful? | **Yes** — return traffic auto-allowed | **No** — return traffic needs explicit rule |
| Rules | Allow only | **Allow and Deny** |
| Rule evaluation | All rules evaluated, then decided | **Lowest number first, first match wins** |
| Default behavior | Deny all inbound, allow all outbound | Default NACL allows all; custom denies all |
| Block specific IP | ❌ Cannot deny | ✅ Add DENY rule |
| Ephemeral ports | Not needed (stateful) | **Must allow 1024–65535 outbound** |
| Multiple per resource | Yes (up to 5 per ENI) | One NACL per subnet |

Exam clue: "block a specific IP or IP range" → **NACL** (not Security Group)
Exam clue: "stateless, need to manage return traffic" → **NACL**

---

# Networking Connectivity

| Service | Purpose |
|----------|----------|
| IGW | Internet |
| NAT Gateway | Private subnet outbound Internet |
| VGW | VPN endpoint |
| Direct Connect | Dedicated circuit |
| VPC Peering | Connect 2 VPCs |
| Transit Gateway | Connect many VPCs |

---

## Peering vs Transit Gateway

### Peering

```text
VPC A ↔ VPC B
```

Not transitive.

---

### Transit Gateway

```text
VPC A
   |
TGW
   |
VPC B
   |
VPC C
```

Transitive.

---

# EC2

## Purchasing Options

| Option | Use Case |
|----------|----------|
| On-Demand | Flexible |
| Reserved | Predictable |
| Savings Plans | Flexible discounts |
| Spot | Cheapest |
| Dedicated Hosts | Licensing/compliance |

---

## Instance Store

- Temporary storage
- Lost when instance terminates

Use:

- Scratch space
- Temp files
- Caches

---

## EC2 Hibernation

**VERY important exam topic.**

When hibernating: RAM contents are saved to the EBS root volume, instance resumes later with RAM restored.

| Action | What Happens to RAM |
|--------|-------------------|
| Stop | RAM **lost** |
| **Hibernate** | RAM **preserved** (saved to EBS) |
| Terminate | Instance destroyed |

Key requirement: **Hibernation requires an EBS-backed root volume** (instance store alone won't work).

- Instance store is still ephemeral — hibernation preserves **RAM via EBS**, not instance store
- Root EBS volume must be encrypted
- Max hibernation duration: **60 days**

Exam clue: "preserve in-memory state / resume quickly from where it left off" → **Hibernation**
Exam clue: "stop vs hibernate" → Stop loses RAM, Hibernate saves RAM to EBS

---

# Elastic Load Balancers

## OSI Layer Reference

| LB | OSI Layer | Protocols |
|----|-----------|-----------|
| ALB | **Layer 7** (Application) | HTTP, HTTPS, gRPC, WebSocket |
| NLB | **Layer 4** (Transport) | TCP, UDP, TLS |
| GWLB | **Layer 3/4** (Network) | IP packets (GENEVE on 6081) |
| CLB (Classic) | Layer 4 + 7 (legacy) | HTTP/HTTPS/TCP |

Exam clue: "inspect HTTP headers / path / host / cookies" → **ALB (L7)**
Exam clue: "static IP / extreme performance / preserve client IP" → **NLB (L4)**
Exam clue: "insert 3rd-party firewall in traffic path" → **GWLB**

---

## ALB

Application Load Balancer — **Layer 7**.

Supports:

- HTTP / HTTPS / HTTP/2 / gRPC / WebSocket
- Path-based routing (`/api/*`)
- Host-based routing (`api.example.com`)
- Header-based and query-string routing
- Redirects (HTTP→HTTPS), fixed responses
- Target types: instance, IP, Lambda, ALB-as-target
- Authentication via Cognito or OIDC

---

## NLB

Network Load Balancer — **Layer 4**.

Supports:

- TCP, UDP, TLS
- Static IP per AZ (or Elastic IP)
- Millions of requests/sec, ultra-low latency
- Preserves client source IP (instance targets)
- Can be a target of Global Accelerator

---

## Gateway Load Balancer

**Layer 3** — operates on IP packets.

Used for:

- 3rd-party firewalls (Palo Alto, Fortinet, Check Point)
- IDS/IPS / DPI appliances
- Uses **GENEVE protocol on port 6081**
- Transparent — appears as a bump-in-the-wire

---

# Auto Scaling

Use when:

```text
Traffic changes
```

AWS loves Auto Scaling.

---

# S3

## Storage Classes

| Class | Min Storage | Retrieval Time | Use |
|-------|-------------|----------------|-----|
| Standard | None | Milliseconds | Frequent access |
| Standard-IA | 30 days | Milliseconds | Infrequent access |
| One Zone-IA | 30 days | Milliseconds | Re-creatable data (single AZ) |
| Intelligent Tiering | None | Milliseconds | Unknown access pattern |
| **Glacier Instant Retrieval** | 90 days | **Milliseconds** | Archive needing immediate access |
| **Glacier Flexible Retrieval** | 90 days | **Expedited 1–5 min / Standard 3–5 hr / Bulk 5–12 hr** | Archive, occasional retrieval |
| **Glacier Deep Archive** | 180 days | **Standard 12 hr / Bulk 48 hr** | Long-term archive (cheapest) |

Exam memorization:
- Glacier Instant = ms (like S3 Standard, but archive pricing)
- Glacier Flexible = minutes to hours (Expedited / Standard / Bulk tiers)
- Deep Archive = **12h standard, 48h bulk**
- Min storage durations cause **early-delete fees** if deleted before

---

## Exam Favorites

### Unknown Access Pattern

Answer:

```text
Intelligent Tiering
```

---

### Cheapest Storage

Answer:

```text
Deep Archive
```

---

### Immediate Retrieval Archive

Answer:

```text
Glacier Instant Retrieval
```

---

## Lifecycle Policies

Example:

```text
30 days → IA
90 days → Glacier
365 days → Deep Archive
```

---

# EBS vs EFS vs S3

| Service | Type |
|----------|----------|
| EBS | Block |
| EFS | File |
| S3 | Object |

---

## EBS

- Single AZ
- Attached to EC2

---

## EFS

- Shared file system
- Multi-AZ
- NFS

---

## S3

- Object storage
- Unlimited scale

---

# Databases

## Quick Recognition Table

| Requirement | Service |
|----------|----------|
| Relational | RDS / Aurora |
| Key-value | DynamoDB |
| MongoDB | DocumentDB |
| Cassandra | Keyspaces |
| Graph | Neptune |
| Time Series | Timestream |
| Ledger | QLDB |
| Redis Cache | ElastiCache |
| Durable Redis | MemoryDB |

---

# RDS

Use for:

- SQL
- Transactions
- Joins
- ACID

---

## Supported Engines (memorize all 7)

```text
1. MySQL
2. PostgreSQL
3. MariaDB
4. Oracle
5. SQL Server (Microsoft)
6. Aurora (MySQL-compatible / PostgreSQL-compatible)
7. IBM Db2
```

Exam trap: SQLite, MongoDB, Cassandra, DynamoDB are **NOT** RDS engines.

---

## Multi-AZ

Provides:

```text
High Availability
```

Not read scaling.

---

## Read Replica

Provides:

```text
Read Scaling
```

Not HA.

---

# Aurora

AWS-managed relational database. MySQL- and PostgreSQL-compatible.

Common exam answer.

## Aurora Storage Architecture

```text
Data replicated 6 ways across 3 AZs (6 copies, 3 AZs, 2 per AZ)
Can lose 2 copies and still write
Can lose 3 copies and still read
Self-healing storage
```

- Up to **15 read replicas** in the same region (vs RDS = 5)
- Failover in seconds (typically < 30s)
- Storage auto-grows in 10 GB increments up to 128 TB

## Aurora Global Database

- 1 primary region + up to **5 secondary regions**
- **< 1 second** cross-region replication
- Up to **16 read replicas per secondary region**
- RTO < 1 minute for cross-region failover
- Use for: global reads, low-latency global apps, region-level DR

Exam clue: "global app with cross-region DR + < 1s replication" → **Aurora Global Database**

---

# DynamoDB

## Core Concepts

| Term | Meaning |
|----------|----------|
| Table | Collection |
| Item | Row |
| Attribute | Column |
| Partition Key | Distribution key |
| Sort Key | Range queries |

---

## GSI

Alternative query path.

Exam clue:

```text
Need query by another attribute
```

Answer:

```text
GSI
```

---

## DAX

DynamoDB cache.

Exam clue:

```text
Read-heavy
Microsecond latency
```

Answer:

```text
DAX
```

---

## Global Tables

Multi-region active-active.

---

## Streams

Triggers events from:

- INSERT
- UPDATE
- DELETE

---

## TTL

Automatically delete old items.

---

# Analytics

## Athena

```text
SQL on S3
```

Serverless.

---

## Redshift

```text
Data Warehouse
```

Analytics and reporting.

---

## Redshift Spectrum

```text
Redshift querying S3
```

without loading data.

---

## Glue

```text
ETL
Data Catalog
```

---

## Kinesis

```text
Streaming Data
```

---

# Migration

## DMS — AWS Database Migration Service

Moves data from source DB to target DB with **minimal downtime**.

- Supports **CDC (Change Data Capture)** — continuously replicates changes so source stays live during migration (no downtime cutover)
- Source and target can be on-prem or on AWS
- Keeps source DB operational while migrating

## SCT — AWS Schema Conversion Tool

Converts database **schema** (tables, views, stored procedures) from one engine to another.

- Standalone desktop tool (not a managed service)
- Only needed when changing DB engines

## The Rule (memorize)

| Scenario | Solution |
|----------|----------|
| Same engine (MySQL → MySQL, Oracle → Oracle) | DMS only |
| Different engine (Oracle → Aurora PostgreSQL) | **SCT first** (convert schema) + **DMS with CDC** (migrate + replicate changes) |

Exam clue: "migrate Oracle to Aurora PostgreSQL with minimal downtime" → **SCT + DMS with CDC**
Exam clue: "migrate MySQL to RDS MySQL" → **DMS only** (same engine, no schema conversion needed)

---

## AWS Application Migration Service (MGN)

Formerly **CloudEndure Migration**. Lifts-and-shifts on-prem servers to AWS.

How it works:
```text
On-prem server disks
  → continuous replication
EBS volumes (block storage)
  → EC2 launch
```

- Continuously replicates server disks (block-level) into EBS
- Minimal cutover downtime (replication is ongoing)
- Underlying AWS storage = **EBS** (block storage, not EFS/S3/FSx)

Exam clue: "lift-and-shift on-prem servers to EC2" → **AWS MGN (Application Migration Service)**

### Why not the others:
| Option | Why wrong |
|--------|-----------|
| EFS | Shared file storage (not block replication) |
| S3 | Object storage |
| FSx for Windows | Windows SMB filesystem |

---

## Migration Service Mental Models

| Service | Mental Model |
|---------|-------------|
| **AWS DataSync** | Asynchronous managed transfer jobs (files/objects) |
| **AWS DMS** | Continuous DB replication / change capture |
| **AWS Storage Gateway** | Hybrid mounted storage (on-prem keeps using local protocol) |
| **AWS Snowball Edge** | Offline / physical transfer appliance |
| **AWS MGN** | Server lift-and-shift via block replication to EBS |

---

# Storage Migration

## DataSync

**One-time or scheduled bulk data transfer** between on-prem and AWS (or between AWS storage services). Uses an agent VM on-prem.

Mental model: **asynchronous transfer jobs** — scheduled or on-demand tasks, not real-time mounted storage, not continuous bidirectional sync.

Supports:

- NFS, SMB, HDFS, self-managed object storage
- Targets: S3, EFS, FSx (Windows, Lustre, NetApp, OpenZFS)
- Preserves file metadata and permissions
- Up to 10 Gbps throughput per agent
- Optimized: incremental transfer, compression, parallelization

**DataSync is NOT:**
- Real-time replication
- Mounted/hybrid storage (that's Storage Gateway)
- Physical transfer (that's Snowball)

Exam clue: "migrate or sync **large datasets** between on-prem NFS/SMB and AWS" → **DataSync**
Exam clue: "scheduled/asynchronous NFS/SMB/S3 movement" → **DataSync**

---

## Storage Gateway

**Ongoing hybrid storage** — keeps on-prem apps using local protocols while data lives in AWS.

| Type | Protocol | Purpose |
|------|----------|---------|
| S3 File Gateway | NFS / SMB | On-prem files cached locally, stored in S3 |
| FSx File Gateway | SMB | Low-latency on-prem cache for FSx for Windows |
| Volume Gateway (Cached) | iSCSI | Primary data in S3, hot data cached on-prem |
| Volume Gateway (Stored) | iSCSI | Primary data on-prem, async backup to S3 (EBS snapshots) |
| Tape Gateway | iSCSI VTL | Replace physical tape backups with S3/Glacier |

Exam clue: "on-prem app keeps using NFS/SMB/iSCSI but data lives in AWS" → **Storage Gateway**
Exam clue: "replace tape backups" → **Tape Gateway**

---

## DataSync vs Storage Gateway (key distinction)

| | DataSync | Storage Gateway |
|-|----------|-----------------|
| Pattern | One-time/scheduled migration or sync | Continuous hybrid access |
| On-prem still uses local protocol after? | No (it's a transfer) | Yes (NFS/SMB/iSCSI permanently) |
| Use case | Migrate dataset to S3/EFS/FSx | Cache + tier data, replace tape |

---

## Snow Family

Physical devices AWS ships to you for offline data transfer and/or edge compute. No network transfer.

| Device | Storage | Compute | Use |
|--------|---------|---------|-----|
| **Snowcone** | 8 TB HDD / 14 TB SSD | 2 vCPUs, 4 GB RAM | Small, portable, ruggedized; fits in a backpack |
| **Snowball Edge Storage Optimized** | 80 TB usable | 40 vCPUs, 80 GB RAM | Bulk data migration (primary use case) |
| **Snowball Edge Compute Optimized** | 28 TB usable | 52 vCPUs, 208 GB RAM + optional GPU | Edge ML, video analysis, local processing |
| **Snowmobile** | Up to 100 PB | — | Exabyte-scale migration (a truck) |

**Storage Optimized vs Compute Optimized:**
- **Storage Optimized** = maximize data you can transfer; less compute
- **Compute Optimized** = run EC2 AMIs / Lambda at the edge; less storage; GPU option for ML

**Pricing (Snowball Edge):**
- Service fee per job (includes 10 free on-device days)
- Extra daily charge after 10 days
- Data transfer INTO AWS = free; OUT = standard rates

**When to use Snow vs DataSync:**
- Snow = no reliable internet, huge dataset (TB–PB), one-time migration
- DataSync = online, recurring/scheduled sync, NFS/SMB/S3

Exam clue: "petabytes of data, limited bandwidth" → **Snowball Edge**
Exam clue: "100 PB+ migration" → **Snowmobile**
Exam clue: "run compute at remote/disconnected site" → **Snowball Edge Compute Optimized**
Exam clue: "transfer large data center to AWS, no internet" → **Snowball Edge** (if < 100 PB) or **Snowmobile** (if exabyte scale)

---

# Route 53

## Routing Policies

| Policy | Use | Health Check Compatible? |
|--------|-----|--------------------------|
| Simple | Single endpoint | No (single record) |
| Weighted | Traffic percentages (e.g., 80/20 canary) | Yes |
| Latency | Lowest latency to user | Yes |
| **Failover** | Active/passive DR | **Required** |
| Geolocation | Route by user country/continent | Yes |
| Geoproximity | Bias toward a region (Traffic Flow only) | Yes |
| Multi-value Answer | Up to 8 healthy records returned | Yes (returns only healthy) |

---

## Health Checks — Detail (commonly tested)

3 types of Route 53 health checks:

1. **Endpoint health check** — monitors HTTP/HTTPS/TCP endpoint (must be publicly reachable)
2. **Calculated health check** — combines status of multiple child health checks (AND/OR/NOT)
3. **CloudWatch alarm health check** — health derived from a CW alarm (useful for **private resources** since R53 health checkers live on the public internet)

Key points:
- Health checkers come from many AWS regions — **must allow their IP ranges** through firewalls
- For private resources behind a private ALB → use a **CloudWatch alarm health check**
- Default check: 30s interval, 3 consecutive failures = unhealthy (fast = 10s)
- Failover routing **requires** health checks on the primary

---

# CloudFront

Content Delivery Network.

Benefits:

- Global caching
- Reduced latency
- DDoS protection

Exam clue:

```text
Global users
Static content
```

Answer:

```text
CloudFront
```

---

# Security

## KMS

Encryption keys.

Key types:
- **AWS-owned keys** — free, AWS controls
- **AWS-managed keys** (`aws/service`) — free, auto-rotated yearly, per-service
- **Customer-managed keys (CMK)** — you control, can enable/disable, rotation configurable
- **Imported keys** — bring-your-own-key (BYOK)

Limits:
- KMS keys are **regional** (cannot cross regions; use multi-region keys for that)
- Symmetric (AES-256) for most uses; asymmetric for sign/verify or encrypt with public key
- Max data size per API call: **4 KB** (that's why envelope encryption exists)

### Envelope Encryption

Used because KMS can only directly encrypt up to **4 KB**.

```text
1. App asks KMS: GenerateDataKey
2. KMS returns:
   - Plaintext Data Key (DEK)
   - Encrypted Data Key (DEK encrypted with KMS CMK)
3. App encrypts large data (GB/TB) locally with plaintext DEK
4. App stores: ciphertext + encrypted DEK; discards plaintext DEK
5. To decrypt: send encrypted DEK to KMS → get plaintext DEK → decrypt data
```

Why it matters:
- Lets you encrypt large objects with a fast local cipher
- KMS never sees your bulk data
- Used by S3 SSE-KMS, EBS, RDS, Secrets Manager, etc.

Exam clue: "encrypt data > 4 KB with KMS" → **Envelope Encryption** (`GenerateDataKey` API)

---

## GuardDuty

Managed **threat detection** service — intelligent AWS security monitoring.

Detects:
- Suspicious behavior / unusual API calls
- Compromised credentials
- Malicious activity / crypto mining
- Reconnaissance attacks

Data sources analyzed:
- CloudTrail logs
- VPC Flow Logs
- DNS logs

**Critical exam distinction — GuardDuty DETECTS, it does NOT:**
- Block traffic
- Enforce firewall rules
- Manage IAM permissions

To act on GuardDuty findings → use **EventBridge** to trigger Lambda or SNS.

Exam clue: "detect threats / suspicious activity" → **GuardDuty**
Exam clue: "GuardDuty finding → automatically remediate" → **EventBridge + Lambda**

---

## Inspector

Vulnerability scanning for EC2, Lambda, and container images (CVEs, network exposure).

---

## Macie

Uses **ML to automatically discover, classify, and protect sensitive data in S3.**

- Detects: PII, financial data, credentials, health records
- Generates **findings** for sensitive data and public/shared buckets
- Integrates with Security Hub and EventBridge (automate response)
- Does NOT block access — it detects and alerts only

Exam clue: "discover sensitive/PII data in S3" → **Macie**
Exam clue: "automatically identify S3 buckets containing personal data" → **Macie**

---

## Security Hub

Central security dashboard.

---

## Security Service Quick-Pick (memorize all 4)

```text
GuardDuty  = threat detection (suspicious behavior, crypto mining, recon)
Inspector  = vulnerability scanning (CVEs in EC2/Lambda/containers)
Config     = compliance/configuration tracking (what changed)
CloudTrail = API audit logs (who did something)
```

These four distinctions show up constantly on SAA exams.

---

## CloudHSM

Dedicated **Hardware Security Module** appliance in AWS.

| | KMS | CloudHSM |
|-|-----|----------|
| Key storage | AWS-managed HSM (multi-tenant) | **Dedicated** single-tenant HSM |
| Key control | Shared with AWS | **You control the HSM** |
| FIPS 140-2 | Level 2 | **Level 3** |
| Use case | Standard encryption | Strict compliance / regulatory requirements |
| Integration | Native AWS service integration | Custom app integration (PKCS#11, JCE) |

Exam clue: "strict regulatory compliance / dedicated HSM / FIPS 140-2 Level 3" → **CloudHSM**
Exam clue: "customer controls the keys, not AWS" → **CloudHSM** (not KMS CMK)

---

## Encryption vs Hashing vs Signing

| Concept | Purpose | Think |
|---------|---------|-------|
| **Encryption** | Confidentiality — hide the contents | Plaintext → ciphertext |
| **Hashing** | Integrity — detect changes | File → SHA256 fingerprint |
| **Signing** | Authenticity + non-repudiation | Prove who created it and it wasn't modified |

**Hashing is one-way** — you do NOT decrypt a hash.

**Signing combines** hashing + asymmetric cryptography.

**Non-repudiation** (exam term) — sender cannot reasonably deny they signed it.

### Common exam traps

```text
WRONG: Hashing provides confidentiality   → No, hashes are not encryption
WRONG: Encryption guarantees integrity    → Not by itself
RIGHT: Hashing verifies integrity
RIGHT: Digital signatures provide authenticity and integrity
```

### AWS relevance

| AWS Service | Related Concept |
|-------------|----------------|
| KMS | Encryption + signing |
| ACM | TLS certificates + signing |
| TLS/HTTPS | Encryption + certificate trust |
| S3 checksums | Hashing / integrity |

---

## PKI Concepts (for ACM/TLS questions)

| PKI Concept | What to Know |
|-------------|-------------|
| Public Key | Shared publicly |
| Private Key | Secret key |
| Certificate | Binds identity to public key |
| Certificate Authority (CA) | Trusted certificate issuer |
| TLS/HTTPS | Uses certificates for secure communication |
| Digital Signature | Verifies authenticity/integrity |
| Trust Chain | Validation path to trusted CA |

Mental model: *Certificate says "this public key belongs to this server" — signed by a trusted CA.*

When you visit `https://aws.amazon.com`: browser checks AWS certificate → verifies trusted CA → establishes encrypted TLS session.

---

# Well-Architected Framework

## Pillars

| Pillar |
|----------|
| Operational Excellence |
| Security |
| Reliability |
| Performance Efficiency |
| Cost Optimization |
| Sustainability |

---

## Design Principles — Operational Excellence

```text
1. Perform operations as code
2. Make frequent, small, reversible changes
3. Refine operations procedures frequently
4. Anticipate failure
5. Learn from all operational failures
6. Use managed services
```

Best practice areas: Organization → Prepare → Operate → Evolve

---

## Design Principles — Security

```text
1. Implement a strong identity foundation
2. Maintain traceability
3. Apply security at all layers
4. Automate security best practices
5. Protect data in transit and at rest
6. Keep people away from data
7. Prepare for security events
```

Best practice areas: Security Foundations → IAM → Detection → Infrastructure Protection → Data Protection → Incident Response → Application Security

---

## Design Principles — Reliability

```text
1. Automatically recover from failure
2. Test recovery procedures
3. Scale horizontally to increase availability
4. Stop guessing capacity
5. Manage change through automation
```

Best practice areas: Foundations → Workload Architecture → Change Management → Failure Management

---

## Design Principles — Performance Efficiency

```text
1. Democratize advanced technologies
2. Go global in minutes
3. Use serverless architectures
4. Experiment more often
5. Consider mechanical sympathy
```

Best practice areas: Architecture Selection → Compute and Hardware → Data Management → Networking and Content Delivery → Process and Culture

---

## Design Principles — Cost Optimization

```text
1. Implement cloud financial management
2. Adopt a consumption model
3. Measure overall efficiency
4. Stop spending money on undifferentiated heavy lifting
5. Analyze and attribute expenditure
```

Best practice areas: Practice Cloud Financial Management → Expenditure and Usage Awareness → Cost-Effective Resources → Manage Demand and Supply Resources → Optimize Over Time

---

## Design Principles — Sustainability

```text
1. Understand your impact
2. Establish sustainability goals
3. Maximize utilization
4. Anticipate and adopt more efficient hardware/software
5. Use managed services
6. Reduce downstream impact of your cloud workloads
```

---

## Well-Architected Tool

- Conducts a **Well-Architected Review** (set of questions per pillar)
- Findings categorized as **High Risk Issues (HRIs)** or **Medium Risk Issues (MRIs)**
- HRI examples: no MFA on root, no encryption at rest, single point of failure, no backups
- Output: improvement plan per pillar
- Exam clue: "conduct a Well-Architected Review" → **Well-Architected Tool**

---

## Well-Architected Lenses

Extend the framework for specific domains:

```text
Serverless Lens
SaaS Lens
Machine Learning Lens
Data Analytics Lens
Financial Services Lens
IoT Lens
```

---

# S3 — Additional (High-Frequency)

## Encryption Options

| Type | Key Owner | Notes |
|------|-----------|-------|
| SSE-S3 | AWS manages key | Default |
| SSE-KMS | KMS manages key | Audit trail, customer control |
| SSE-C | Customer provides key | Customer manages key rotation |
| Client-side | Customer | Encrypted before upload |

Exam clue: "audit who used which key" → **SSE-KMS**

---

## Replication

| Type | Acronym | Use |
|------|---------|-----|
| Cross-Region Replication | CRR | DR, compliance, latency |
| Same-Region Replication | SRR | Log aggregation, dev/prod copies |

Rules:
- Versioning must be enabled on both buckets
- Does NOT replicate existing objects retroactively (use S3 Batch Operations)
- Does NOT replicate delete markers by default (configurable)

---

## Object Lock

WORM (Write Once Read Many).

Modes:

```text
Governance Mode — can override with special permissions
Compliance Mode — cannot be overridden, even by root
```

Exam clue: "regulatory / immutable data" → **Object Lock Compliance Mode**

---

## Versioning

- Keeps all versions of objects
- Enable before lifecycle policies that move to IA/Glacier
- MFA Delete requires MFA to delete versions

---

## S3 Transfer Acceleration

Uses CloudFront edge locations to speed up uploads.

Exam clue: "upload to S3 faster from globally distributed users"

---

## S3 Multipart Upload

Splits a large object into parts, uploads in parallel, then S3 reassembles.

Key facts:
- **Recommended** for objects > **100 MB**
- **Required** for objects > **5 GB** (single PUT limit is 5 GB)
- Max object size in S3: **5 TB**
- Each part (except the last) must be at least **5 MB**
- Parts can be uploaded in any order and in parallel
- Failed parts can be retried individually without re-uploading the whole object
- Use **S3 Lifecycle policy to abort incomplete multipart uploads** (prevent accumulating storage charges from orphaned parts)

Exam clue: "upload large files efficiently / reliably" → **Multipart Upload**
Exam clue: "S3 storage costs growing from failed uploads" → **Lifecycle rule to abort incomplete multipart uploads**

---

## S3 Access Points

Simplify access management for shared buckets.

Each access point has its own DNS name and policy.

---

## S3 Presigned URLs

Temporary access to private objects without changing bucket policy.

Exam clue: "share private object temporarily" → **Presigned URL**

---

## S3 Event Notifications

Trigger on:

```text
s3:ObjectCreated
s3:ObjectRemoved
```

Targets:
- SQS
- SNS
- Lambda
- EventBridge

---

## S3 Block Public Access

Account-level or bucket-level setting.

Overrides any bucket policy or ACL that grants public access.

Exam clue: "ensure S3 buckets are never public" → **Block Public Access at account level**

---

## S3 Object Lambda

Run **Lambda code on S3 GET requests** to transform data before it's returned to the caller — without storing a separate transformed copy.

How it works:
```text
Caller → S3 Object Lambda Access Point → Lambda function → transforms data → returns to caller
         (original object unchanged in S3)
```

Use cases:
- Convert CSV → JSON on the fly
- Redact PII before returning to certain callers
- Resize images on retrieval
- Watermark documents
- Filter rows from a dataset

Exam clue: "transform S3 data on retrieval without storing multiple copies" → **S3 Object Lambda**
Exam clue: "different users need different views of the same S3 object" → **S3 Object Lambda**

---

# S3 — Cheat Patterns

| Scenario | Answer |
|----------|--------|
| Regulatory immutable data | Object Lock Compliance Mode |
| Audit key usage | SSE-KMS |
| Share private object temporarily | Presigned URL |
| Faster uploads globally | Transfer Acceleration |
| Event-driven from S3 | S3 Event Notifications → Lambda/SQS/SNS |
| Cross-region backup | CRR |

---

# EBS Volume Types

| Type | Use |
|------|-----|
| gp3 | General purpose, baseline 3000 IOPS (preferred over gp2) |
| gp2 | General purpose, IOPS tied to size |
| io2 Block Express | High-performance, mission-critical IOPS (up to 256,000 IOPS) |
| io1 | High IOPS (up to 64,000 IOPS) |
| st1 | Throughput optimized HDD (big data, log processing — NOT random IOPS) |
| sc1 | Cold HDD, cheapest (infrequent access) |

Rules:
- Only **gp2/gp3, io1/io2** can be boot volumes
- st1 and sc1 cannot be boot volumes
- **io2** supports Multi-Attach (multiple EC2 instances)

---

## EC2 Instance Store

**Physically attached NVMe storage** — highest possible IOPS, but **ephemeral** (data lost on stop/terminate).

| Attribute | Value |
|-----------|-------|
| IOPS | Millions (far exceeds any EBS type) |
| Persistence | **Ephemeral** — survives reboot, lost on stop/terminate/failure |
| Use case | Temporary data: buffers, caches, scratch space, render jobs |
| Cost | Included in instance price (no extra charge) |

**Instance Store vs EBS:**
- Instance Store = fastest, cheapest, temporary
- EBS = persistent, flexible, survives instance stop

Exam clue: "highest IOPS + temporary / scratch data" → **Instance Store** (storage-optimized EC2)
Exam clue: "data must survive instance stop or failure" → **EBS** (not instance store)
Exam trap: "40,000 IOPS for temp rendering data" → **Instance Store** beats io1/io2 on cost AND performance for ephemeral workloads

---

# FSx

| Service | Backend | Use |
|---------|---------|-----|
| FSx for Windows File Server | Windows SMB / NTFS | Windows apps, Active Directory |
| FSx for Lustre | Lustre | HPC, ML, high-throughput |
| FSx for NetApp ONTAP | NetApp | Multiprotocol NFS/SMB |
| FSx for OpenZFS | ZFS | NFS workloads |

Exam clues:

```text
Windows + AD + SMB → FSx for Windows
HPC / ML / fast scratch → FSx for Lustre
Lustre + S3 integration → FSx for Lustre (natively backed by S3)
```

---

# EC2 Placement Groups

| Type | Behavior | Use |
|------|----------|-----|
| Cluster | All instances same rack, same AZ (can span peered VPCs in same Region) | Lowest latency, highest throughput HPC |
| Spread | Each instance on a **distinct rack** (own network + power source) | Max HA — small number of critical instances that must be isolated from each other |
| Partition | EC2 divides group into partitions; each partition is on separate racks | Large distributed/replicated workloads: HDFS, HBase, Cassandra, Kafka |

Exam clues:

```text
Lowest latency / HPC / majority of traffic is between instances → Cluster
Minimize correlated hardware failure / critical instances kept separate → Spread
Distributed big data (Hadoop/Kafka/Cassandra) across distinct racks → Partition
```

---

# EC2 Instance Metadata (IMDS)

Data about the running instance, accessible **from within the instance** — no console or CLI needed.

- **IPv4 endpoint:** `http://169.254.169.254/latest/meta-data/`
- **IPv6 endpoint:** `http://[fd00:ec2::254]/latest/meta-data/`
- Link-local address — only reachable from within the instance, not routable

**What you can retrieve:**
- Local IP address, public IP, instance ID, instance type, AZ
- IAM role credentials (temporary credentials for the attached role)
- User data (bootstrap scripts passed at launch)

**IMDSv2 (recommended):** Session-oriented — must first get a token, then use it in requests. Mitigates SSRF attacks.

Exam clue: "EC2 instance needs to know its own IP address at runtime" → **instance metadata endpoint**
Exam clue: "script running on EC2 needs temporary credentials without hardcoding keys" → **IAM role + instance metadata**

---

# Auto Scaling — Detail

## ASG Capacity Settings

Every Auto Scaling Group has three capacity values:

| Setting | Meaning |
|---------|---------|
| **Minimum** | Floor — ASG will never go below this count |
| **Desired** | Target — ASG tries to maintain this count at all times |
| **Maximum** | Ceiling — ASG will never exceed this count |

```text
Example: Min=2, Desired=4, Max=10
  → Always at least 2 instances running
  → Starts with 4 instances
  → Can scale out up to 10 under load
```

Scaling policies adjust **Desired** (within Min/Max bounds). You cannot scale below Min or above Max.

Exam clue: "ensure at least 2 instances are always running" → set **Minimum = 2**
Exam clue: "cap costs by limiting instance count" → set **Maximum**

---

## Scaling Policies

| Policy | How |
|--------|-----|
| Target Tracking | Maintain a metric (e.g., CPU at 50%) |
| Step Scaling | Scale by steps when alarm breaches thresholds |
| Simple Scaling | Single adjustment when alarm fires (cooldown period applies) |
| Scheduled | Time-based |
| Predictive | ML-based, pre-scales ahead of load |

Exam clue: "easiest to configure" → **Target Tracking**

---

## Lifecycle Hooks

Allow custom actions during:

```text
Launch → Pending:Wait
Terminate → Terminating:Wait
```

Use for: installing software, draining connections, sending notifications.

---

## Launch Template vs Launch Configuration

- Launch Template is newer and preferred
- Supports versioning and mixed instance types (Spot + On-Demand)

---

# VPC — Additional

## VPC Endpoints

Reach AWS services **without Internet**, NAT, or VPN.

| Type | Protocol | Use |
|------|----------|-----|
| Gateway Endpoint | S3, DynamoDB only | Route table entry |
| Interface Endpoint (PrivateLink) | All other services | ENI in subnet, DNS-based |

Exam clue: "EC2 in private subnet needs to access S3 without going to internet" → **Gateway Endpoint**

---

## PrivateLink

Expose your service to other VPCs privately (no VPC peering required).

Exam clue: "share a service across VPCs without peering" → **PrivateLink**

---

## VPN Options

| Option | Use |
|--------|-----|
| Site-to-Site VPN | On-premises network ↔ AWS VPC (over internet, encrypted) |
| Client VPN | Individual user ↔ AWS VPC |
| Direct Connect | Dedicated private circuit, no internet |

Direct Connect + VPN = encrypted dedicated connection.

---

## Egress-Only Internet Gateway

IPv6 equivalent of NAT Gateway.

Outbound IPv6 only. Stateful.

---

## VPC Flow Logs

Capture IP traffic metadata (not content) for VPC, subnet, or ENI.

Destinations: CloudWatch Logs, S3, Kinesis Data Firehose.

---

## Bastion Host

Jump box in public subnet → SSH/RDP to instances in private subnet.

Exam clue: "SSH into private subnet" → Bastion Host (or Systems Manager Session Manager for no bastion)

---

# Messaging / Integration

## SQS

Standard Queue:
- Unlimited throughput
- At-least-once delivery
- Best-effort ordering

FIFO Queue:
- Exactly-once processing
- Strict ordering
- 300 TPS (3000 with batching)

### Key Concepts

| Term | Meaning |
|------|---------|
| Visibility Timeout | Time message is hidden after consumer reads it |
| Dead Letter Queue (DLQ) | Holds messages that fail repeatedly |
| Long Polling | Wait up to 20s for messages (reduces empty responses) |
| Message Retention | 1 min to 14 days (default 4 days) |
| Max Message Size | 256 KB (use S3 + SQS Extended Client for larger) |

Exam clue: "decouple application components" → **SQS**

---

## SNS

Pub/Sub.

One message → many subscribers.

Subscribers:
- SQS
- Lambda
- HTTP/HTTPS
- Email
- SMS
- Kinesis Data Firehose

### Fan-Out Pattern

```text
Event → SNS Topic → [SQS Queue A, SQS Queue B, Lambda]
```

Exam clue: "same message to multiple consumers" → **SNS Fan-Out**

### Message Filtering

Each subscription can have a filter policy to receive only matching messages.

---

## EventBridge

Serverless event bus.

Sources:
- AWS services
- Custom applications
- SaaS partners (Zendesk, Datadog, etc.)

Key concepts:
- **Event Bus** — receives events
- **Rule** — matches events and routes to targets
- **Schedule** — cron or rate expression (replaces CloudWatch Events)

Exam clue: "react to AWS service events (e.g., EC2 state change)" → **EventBridge**
Exam clue: "scheduled task" → **EventBridge Scheduler**

---

## SQS vs SNS vs EventBridge

| Feature | SQS | SNS | EventBridge |
|---------|-----|-----|-------------|
| Pattern | Queue (pull) | Pub/Sub (push) | Event Bus |
| Ordering | Standard: no; FIFO: yes | Standard: no; FIFO: yes | No |
| Replay | No | No | Yes (archive & replay) |
| Schema Registry | No | No | Yes |
| SaaS sources | No | No | Yes |

---

## Queue / Streaming Limits That Drive Exam Answers

When a service hits a limit, AWS expects you to switch to a different one. Memorize these limits — they are often the *only* difference between two answer choices.

| Service | Critical Limit | Switch To When Exceeded |
|---------|---------------|-------------------------|
| SQS Standard | 256 KB message size | **SQS Extended Client + S3** (payload in S3, pointer in SQS) for up to 2 GB |
| SQS Standard | 14-day max retention | Stream to S3 / Kinesis Firehose for long-term |
| SQS Standard | At-least-once, no ordering | **SQS FIFO** if exactly-once + ordering needed |
| SQS FIFO | **300 TPS** (3000 with batching) | **SQS Standard** if throughput > 3000 TPS and ordering not needed |
| SQS FIFO | 256 KB message size | Same Extended Client + S3 pattern |
| SNS Standard | Best-effort ordering, at-least-once | **SNS FIFO** if exactly-once + ordering (subscribers must be SQS FIFO or Lambda) |
| SNS FIFO | 300 publishes/sec per topic | SNS Standard if higher throughput needed |
| SNS | 12.5M subscriptions per topic | Practical only — almost never the answer |
| Lambda | **15-minute timeout** | **Step Functions** for long workflows, **Fargate/ECS** for long-running compute |
| Lambda | 10 GB memory / 10 GB ephemeral `/tmp` | EFS mount or S3 if you need shared/larger storage |
| Lambda | 1000 concurrent executions per region (default soft) | Request increase, or use SQS as buffer + Reserved Concurrency |
| Kinesis Data Streams | 1 MB/sec **write** and 2 MB/sec **read** **per shard** | Add shards (resharding) or use **Enhanced Fan-Out** (2 MB/sec per consumer per shard) |
| Kinesis Data Streams | 1 record max 1 MB | Compress, or use Firehose for managed batching |
| Kinesis Firehose | Near real-time (60s+ buffer) | **Kinesis Data Streams** if true real-time / sub-second needed |
| API Gateway | 10,000 req/sec per region (default soft); 29-sec integration timeout | Switch to **ALB + Lambda** or **AppSync** for higher throughput / longer timeouts |
| DynamoDB | Item max 400 KB | Store large blob in S3, reference in DynamoDB |
| DynamoDB on-demand | Burst limits | Switch to provisioned with auto-scaling for predictable cost |

Exam patterns:
- "Message size > 256 KB" → SQS + S3 (Extended Client)
- "FIFO but need > 3000 TPS" → SQS Standard (give up strict ordering)
- "Workflow needs > 15 minutes" → Step Functions (not Lambda)
- "Need exactly-once + ordering" → FIFO (SQS or SNS)
- "Multiple independent consumers reading the same stream with replay" → Kinesis Data Streams (with Enhanced Fan-Out)
- "Just dump streaming data into S3 / Redshift / OpenSearch" → Kinesis Firehose

---

# Lambda

## Core Concepts

- Serverless compute
- Max execution: **15 minutes**
- Max memory: **10 GB**
- Deployment package: 50 MB zipped / 250 MB unzipped (use container images for larger)

## Triggers (Exam Favorites)

| Trigger | Notes |
|---------|-------|
| API Gateway | Synchronous |
| ALB | Synchronous |
| S3 Event | Asynchronous |
| SNS | Asynchronous |
| SQS | Polling (Lambda polls queue) |
| DynamoDB Streams | Polling |
| Kinesis | Polling |
| EventBridge | Asynchronous |

## Concurrency

- **Reserved Concurrency** — cap the function at N concurrent executions
- **Provisioned Concurrency** — pre-warm to eliminate cold starts

Exam clue: "eliminate cold starts" → **Provisioned Concurrency**
Exam clue: "limit function concurrency" → **Reserved Concurrency**

## Lambda@Edge / CloudFront Functions

Run code at CloudFront edge locations.

| Service | Use |
|---------|-----|
| CloudFront Functions | Lightweight JS, viewer request/response |
| Lambda@Edge | Full Lambda power, all 4 CloudFront events |

Exam clue: "modify headers/redirect at edge before reaching origin" → **CloudFront Functions** or **Lambda@Edge**

---

# Containers

## ECS vs EKS

| | ECS | EKS |
|-|-----|-----|
| Orchestrator | AWS-native | Kubernetes |
| Complexity | Simpler, less ops | More powerful, more ops |
| Best for | AWS-centric, smaller teams, simpler microservices | Kubernetes standardization, multi-cloud portability, advanced orchestration |
| Fargate support | Yes | Yes |

**Choose ECS when:** AWS-native, simplicity, minimal ops, Fargate, straightforward microservices, teams not already on Kubernetes

**Choose EKS when:** Kubernetes specifically required, existing Kubernetes tooling, multi-cloud portability, hybrid environments, large platform engineering teams

Exam clue: "already using Kubernetes" or "multi-cloud" → **EKS**; everything else → **ECS**

---

## Launch Types

| Type | Manages Servers? | Use |
|------|-----------------|-----|
| EC2 | You manage EC2 hosts | Control over instances |
| Fargate | AWS manages servers | Serverless containers |

Exam clue: "run containers without managing servers" → **Fargate**

---

## ECR

Elastic Container Registry = private Docker registry.

---

## App Runner

Fully managed container service. Source code or container image → auto scales.

Exam clue: "simplest way to run a containerized web app" → **App Runner**

---

## AWS Batch

Fully managed batch computing — runs batch jobs at any scale without managing infrastructure.

Key concepts:
- **Job** — unit of work (shell script, Docker container, executable)
- **Job Queue** — jobs wait here until scheduled
- **Job Definition** — template for job parameters (CPU, memory, container image)
- **Compute Environment** — managed or unmanaged EC2/Spot/Fargate capacity

Key facts:
- Uses **EC2 or Fargate** under the hood (not Lambda)
- Ideal for jobs that run to completion and can be queued
- Supports **Spot Instances** to minimize cost for fault-tolerant batch workloads
- No time limit (unlike Lambda's 15-min cap)
- Jobs can express **dependencies** (Job B starts after Job A completes)

### Lambda vs AWS Batch

| | Lambda | AWS Batch |
|-|--------|-----------|
| Time limit | **15 minutes max** | **No limit** |
| Runtime | Managed runtimes | Any Docker container |
| Infrastructure | Serverless | EC2 / Fargate (managed) |
| Use case | Event-driven, short tasks | Long-running batch/compute jobs |
| Cost model | Per invocation + duration | Per EC2/Fargate resource used |

### Batch vs ECS (key distinction)

| | ECS | AWS Batch |
|-|-----|-----------|
| Orientation | Service-oriented | Job-oriented |
| Workload | Long-running services, APIs, web apps | Finite batch jobs, processing workloads |
| Scheduling | You manage task execution | AWS manages queue and scheduling |
| Use case | Persistent containerized APIs | Run-to-completion compute jobs |

Exam clue: "batch processing job that runs longer than 15 minutes" → **AWS Batch** (not Lambda)
Exam clue: "run batch jobs on Spot to minimize cost" → **AWS Batch with Spot compute environment**
Exam clue: "job depends on completion of a previous job" → **AWS Batch job dependencies**
Exam clue: "arbitrary compute jobs (not data pipelines)" → **Batch**; "data engineering pipelines" → **Glue**

---

## Step Functions

Serverless **workflow orchestration** — coordinates multiple AWS services into stateful workflows using a state machine.

Key concepts:
- **State Machine** — defines workflow steps and transitions
- **States** — Task, Choice, Wait, Parallel, Map, Pass, Fail, Succeed
- **Task state** — calls a service (Lambda, ECS, Batch, DynamoDB, SNS, SQS, etc.)

### Standard vs Express Workflows

| | Standard | Express |
|-|----------|---------|
| Max duration | **1 year** | **5 minutes** |
| Execution model | Exactly-once | At-least-once |
| Execution history | Full audit in console | CloudWatch Logs only |
| Use case | Long, critical workflows | High-volume, short-duration |
| Price | Per state transition | Per execution duration + transitions |

### Step Functions vs Lambda

| | Lambda | Step Functions |
|-|--------|---------------|
| Purpose | Executes code | Orchestrates workflows |
| Duration | 15 min max | Up to 1 year (Standard) |
| State | Stateless | **Stateful** workflow |
| Tasks | One task | Many coordinated tasks |

Exam clue: "coordinate multiple Lambda functions in sequence with error handling" → **Step Functions**
Exam clue: "long-running multi-step workflow with retries and branching" → **Step Functions**
Exam clue: "human approval step in a workflow" → **Step Functions** (Wait for callback)

---

## Elastic Beanstalk

Fully managed **platform-as-a-service** — upload your code, Beanstalk handles deployment, capacity, load balancing, auto-scaling, and monitoring.

Key facts:
- Supports: Java, .NET, PHP, Node.js, Python, Ruby, Go, Docker
- You still have access to underlying EC2 instances
- No extra charge — pay only for EC2, RDS, etc. that are provisioned
- Handles: environment provisioning, health monitoring, rolling deployments

Exam clue: "deploy web app without managing infrastructure" → **Elastic Beanstalk**
Exam clue: "just run my web app" → **Elastic Beanstalk**

### Lightsail vs Beanstalk

| | Lightsail | Elastic Beanstalk |
|-|-----------|-------------------|
| Focus | Infrastructure (simple VPS) | Application platform |
| Control | More manual | More automated |
| Use case | Simple VPS, blogs, small sites | Managed app deployment with auto-scaling |
| Audience | Beginners / simple workloads | Developers who want PaaS |

Exam clue: "simplest VPS / fixed-price virtual server" → **Lightsail**
Exam clue: "managed app platform with auto-scaling" → **Beanstalk**

---

## Compute Mental Model (exam quick-pick)

| Service | Responsibility | Analogy |
|---------|---------------|---------|
| EC2 | You manage servers | Raw server |
| ECS / EKS | You manage containers | Container runtime |
| Fargate | AWS manages containers | Serverless containers |
| Lambda | AWS manages everything | Function call |
| Batch | AWS manages job scheduling | Managed job scheduler |
| Beanstalk | AWS manages platform | "Just run my app" |
| Step Functions | Orchestrates other services | Workflow engine |

### When to choose on the exam

**Choose Lambda when you see:** event-driven, intermittent workloads, API Gateway, serverless, short-lived execution, scaling to zero, asynchronous processing, lightweight functions

**Choose ECS/Fargate when you see:** containers, Docker images, microservices platform, long-running services, service mesh, sidecars, custom runtimes, networking control, persistent APIs

**Choose Batch when you see:** batch jobs, job queue, job dependencies, arbitrary compute, run-to-completion, Spot-optimized workloads, no 15-min limit needed

**Choose Step Functions when you see:** workflow orchestration, coordinate multiple services, stateful, retries/error handling, human approval, sequential steps

**Choose Beanstalk when you see:** "just run my app", PaaS, no infrastructure management, web app deployment

---

# AWS Transfer Family

Managed **SFTP/FTPS/FTP** service — legacy file transfer protocols on top of AWS storage.

Key facts:
- Backends: **S3 or EFS**
- No need to manage SFTP servers
- Authentication: IAM, Active Directory, custom identity providers
- Use case: partners/vendors/agencies that require SFTP/FTP for batch file integrations

**Exam trap — SFTP vs FTPS:**
```text
SFTP  = SSH (port 22)
FTPS  = FTP over TLS/SSL (port 990)
```

Most common exam scenario: "A company needs to allow partners to securely upload files into S3 using SFTP" → **AWS Transfer Family**

Exam clue: "legacy file transfer / SFTP / FTPS / FTP to S3 or EFS" → **AWS Transfer Family**

---

# AWS Control Tower

Automates setup of a **secure, multi-account AWS environment** (Landing Zone) following AWS best practices.

What Control Tower sets up:
- **AWS Organizations** structure
- Centralized logging (Log Archive account)
- Audit account
- **Guardrails** (governance rules)
- **IAM Identity Center** integration
- Account provisioning (Account Factory)

### Guardrails (very important exam term)

Guardrails are **governance rules/policies** applied across accounts. Examples:
- Disallow public S3 buckets
- Require CloudTrail enabled
- Restrict regions

Implemented via:
- **SCPs** (preventive guardrails)
- **Config rules** (detective guardrails)

### Organizations vs Control Tower

| | AWS Organizations | Control Tower |
|-|------------------|---------------|
| Purpose | Core multi-account management | Automated governance framework on top |
| Mental model | Basic engine | Opinionated enterprise governance automation |

Exam clue: "establish secure multi-account AWS environment following best practices" → **Control Tower**
Exam clue: "automated account governance / standardized account creation" → **Control Tower**
Exam clue: "centralized compliance baselines across accounts" → **Control Tower**

---

# CloudFormation

**Infrastructure as Code (IaC)** — define AWS infrastructure in templates, deploy automatically.

```text
CloudFormation = Infrastructure as Code (IaC)
```

## Core Concepts

| Concept | What to Know |
|---------|-------------|
| **Template** | JSON/YAML infrastructure definition (the blueprint) |
| **Stack** | Running deployment of a template (the deployed infrastructure) |
| **Change Set** | Preview infrastructure changes before applying |
| **Drift Detection** | Detect manual changes made outside the template |
| **Parameters** | User inputs to templates |
| **Outputs** | Export values from stacks (e.g., ALB DNS name) |
| **Intrinsic Functions** | Dynamic template logic (`Ref`, `Fn::GetAtt`, `Fn::Sub`) |
| **Nested Stacks** | Reusable modular stacks |

**Stack vs Template:**
- Template = blueprint
- Stack = deployed infrastructure

**Intrinsic Functions** — just need awareness:
- `Ref` — reference a resource or parameter
- `Fn::GetAtt` — get a resource attribute
- `Fn::Sub` — string substitution

No deep syntax memorization needed — exam is conceptual.

## Exam Clue Words → CloudFormation

If you see any of these:
```text
Infrastructure as Code
Declarative infrastructure
Repeatable deployments
Automated provisioning
Template-based AWS deployment
```
→ **CloudFormation**

Exam clue: "detect manual changes to infrastructure" → **CloudFormation Drift Detection**
Exam clue: "preview changes before deploying" → **CloudFormation Change Set**
Exam clue: "reusable infrastructure modules" → **Nested Stacks**

---

# Developer Tools (CI/CD)

Memorize these four — they appear as distractors and correct answers.

| Service | What It Does |
|---------|-------------|
| **CodeCommit** | Git repository (like GitHub, hosted in AWS) |
| **CodeBuild** | Builds and tests code (like Jenkins build step) |
| **CodeDeploy** | Deploys applications to EC2, Lambda, ECS, on-prem |
| **CodePipeline** | CI/CD orchestration — chains Commit → Build → Deploy |

**Most important distinction:**
- **CodeBuild** = runs builds
- **CodePipeline** = coordinates the workflow (people confuse these constantly)

Pipeline flow:
```text
CodeCommit (source)
  → CodeBuild (build/test)
  → CodeDeploy (deploy)
  all orchestrated by CodePipeline
```

Exam clue: "automate build and deployment pipeline" → **CodePipeline**
Exam clue: "compile and test code" → **CodeBuild**
Exam clue: "deploy to EC2 / Lambda with rollback" → **CodeDeploy**
Exam clue: "Git repo in AWS" → **CodeCommit**

---

# Monitoring

## CloudWatch

| Feature | Purpose |
|---------|---------|
| Metrics | Numeric time-series data |
| Logs | Log ingestion and query (Logs Insights) |
| Alarms | Trigger on metric threshold |
| Dashboards | Visualization |
| Events (now EventBridge) | React to events |

### Key Exam Points

- EC2 default metrics: CPU, network, disk I/O — **NOT memory or disk space** (need CloudWatch Agent)
- CloudWatch Agent → push memory, disk, custom metrics
- Unified CloudWatch Agent also collects logs

### CloudWatch Alarm States (exam question)

```text
OK                — metric is within threshold
ALARM             — metric has breached threshold
INSUFFICIENT_DATA — not enough data to evaluate (e.g., metric just created)
```

Exam trap: the third state is **INSUFFICIENT_DATA**, not `NOT_AVAILABLE` or `ALERT`.

Alarm actions:
- Send SNS notification
- Trigger Auto Scaling policy
- EC2 action (stop, terminate, reboot, recover)

---

## CloudTrail

Records **API calls** made to AWS.

```text
Who, What, When, Where
```

- Enabled by default, 90-day event history in console
- Create a Trail to store longer in S3
- CloudTrail Insights → detect unusual API activity

Exam clue: "audit API calls / who deleted S3 bucket" → **CloudTrail**

---

## AWS Config

AWS's **resource configuration tracking and compliance service** — records *what changed*.

```text
CloudTrail = who did something
AWS Config  = what changed
```

This distinction is VERY important for the exam.

Capabilities:
- **Configuration history** — tracks resource changes over time
- **Compliance rules** — evaluates resources against policies
- **Resource inventory** — shows current AWS resource configs
- **Drift detection** — detects changes from desired state
- **Remediation** — auto-fix non-compliant resources via SSM Automation

Exam clue: "S3 bucket became public / Security Group opened port 22 / CloudTrail got disabled" → **AWS Config** detects and records that
Exam clue: "detect when a Security Group was changed" → **AWS Config**
Exam clue: "compliance reporting / audit configuration history" → **AWS Config**

---

## X-Ray

Distributed tracing for applications.

Exam clue: "trace requests across microservices / find bottleneck" → **X-Ray**

---

## CloudWatch vs CloudTrail vs Config

| Service | Tracks |
|---------|-------|
| CloudWatch | Performance metrics and logs |
| CloudTrail | API call history (who did what) |
| Config | Resource configuration state over time |

---

# Billing & Cost Management

You mostly need to know which tool does what and high-level cost optimization concepts.

| Service / Concept | What to Know |
|------------------|--------------|
| **AWS Cost Explorer** | Visualize/analyze AWS spending trends; forecast future costs |
| **AWS Budgets** | Alerts when costs or usage exceed thresholds |
| **AWS Cost and Usage Report (CUR)** | Most detailed billing data export (to S3) |
| **AWS Organizations** | Consolidated billing across all accounts |
| **AWS Trusted Advisor** | Cost, security, performance, and fault tolerance recommendations |
| **Savings Plans** | Flexible long-term compute discounts (commitment to $/hr spend) |
| **Reserved Instances (RI)** | Discounted pricing for 1 or 3 year commitment to specific instance |
| **Spot Instances** | Cheapest EC2 option; interruptible (2-min warning) |
| **On-Demand** | Pay-as-you-go, no commitment |
| **Compute Optimizer** | Recommends right-sized EC2, Lambda, EBS based on usage |

### Key distinctions

**Cost Explorer vs Budgets:**
- Cost Explorer = look backward at what you spent
- Budgets = alert me when I'm about to overspend

**Savings Plans vs Reserved Instances:**
- Savings Plans = flexible (any instance family/region), commit to $/hr
- Reserved Instances = specific instance type/region, larger discount

**Trusted Advisor vs Compute Optimizer:**
- Trusted Advisor = broad recommendations (cost + security + performance + limits)
- Compute Optimizer = deep right-sizing recommendations for compute specifically

Exam clue: "reduce cost for predictable workloads" → **Reserved Instances or Savings Plans**
Exam clue: "cheapest option, fault tolerant workload" → **Spot Instances**
Exam clue: "alert when billing exceeds $X" → **AWS Budgets**
Exam clue: "analyze past spending / visualize trends" → **Cost Explorer**
Exam clue: "right-size EC2 instances" → **Compute Optimizer**

---

# Disaster Recovery

## RTO vs RPO

```text
RPO — Recovery Point Objective
      How much data loss is acceptable?
      (How old can the backup be?)

RTO — Recovery Time Objective
      How long can the system be down?
      (How fast must it recover?)
```

Lower RPO/RTO = more expensive.

---

## DR Strategies (cheapest → fastest)

| Strategy | RTO/RPO | Cost | Description |
|----------|---------|------|-------------|
| Backup & Restore | Hours | $ | Backups in S3, restore when needed |
| Pilot Light | Minutes–1h | $$ | Core services (DB) running, rest off |
| Warm Standby | Minutes | $$$ | Scaled-down version always running |
| Multi-Site Active/Active | Seconds | $$$$ | Full capacity in both regions |

Exam clue: "lowest cost DR" → **Backup & Restore**
Exam clue: "fastest recovery" → **Multi-Site Active/Active**
Exam clue: "only database is running in DR region" → **Pilot Light**

---

# Security — Additional

## WAF (Web Application Firewall)

Protects against:
- SQL injection
- XSS
- IP blocking
- Rate limiting

Attach to:
- CloudFront
- ALB
- API Gateway
- AppSync

---

## Shield

| Tier | Protects Against |
|------|----------------|
| Shield Standard | DDoS — automatically for all AWS customers |
| Shield Advanced | Sophisticated DDoS, 24/7 DRT support, cost protection |

Exam clue: "protect against DDoS" → **Shield** (Advanced if cost protection or DRT mentioned)

---

## Secrets Manager

Stores and **auto-rotates** secrets (DB passwords, API keys).

Exam clue: "automatically rotate database credentials" → **Secrets Manager**

---

## Systems Manager Parameter Store

Stores configuration values and secrets.

- Free tier available (standard parameters)
- No automatic rotation (unlike Secrets Manager)

Exam clue: "store config values cheaply" → **Parameter Store**
Exam clue: "auto rotate secrets" → **Secrets Manager**

---

## Cognito

| Service | Purpose |
|---------|---------|
| User Pools | Authentication (sign up/sign in) — returns JWT |
| Identity Pools (Federated Identities) | Authorization — exchange token for temporary AWS credentials |

Exam clue: "mobile app users need to access AWS services directly" → **Identity Pool**
Exam clue: "web app user sign-in" → **User Pool**

---

## ACM (Certificate Manager)

Free SSL/TLS certificates for:
- CloudFront
- ALB
- API Gateway

Cannot be used with EC2 directly (no private key export).

Exam clue: "free SSL/TLS certificate for ALB/CloudFront" → **ACM**
Exam clue: "manage and auto-renew TLS certificates" → **ACM**

---

## Systems Manager Session Manager

SSH/RDP to EC2 without bastion host, open ports, or SSH keys.

Exam clue: "SSH to private EC2 without bastion host or opening port 22" → **Session Manager**

---

## AWS Organizations + SCPs

SCP = maximum permissions guardrail, applies to all accounts in OU.

SCP does NOT affect:
- Root account of the management account
- Service-linked roles

---

## IAM — Additional

### Permission Boundaries

Set **maximum permissions** for an IAM entity (user or role).

Effective permission = intersection of identity policy AND permission boundary.

Exam clue: "delegate admin to dev team but prevent privilege escalation" → **Permission Boundary**

### IAM Access Analyzer

Identifies resources shared with external entities (outside the account/org) — S3 buckets, IAM roles, KMS keys, Lambda functions, SQS queues.

**Access Analyzer for S3** — S3-specific view within the console. Shows which buckets have public access or are shared cross-account. Distinct from general IAM Access Analyzer but powered by the same engine.

Exam clue: "identify which S3 buckets are publicly accessible or shared outside the account" → **Access Analyzer for S3**
Exam clue: "which IAM roles can be assumed from outside the account" → **IAM Access Analyzer**

### Federation / SAML

Corporate identity provider → SAML assertion → AssumeRoleWithSAML → AWS credentials.

```text
Azure AD / Okta / corporate IdP
  ↓
Federates into AWS
  ↓
Users assume IAM Roles (no separate IAM users needed)
```

Key principle: **AWS prefers federation over IAM users.** AWS likes centralized identity, SSO, and temporary credentials — NOT 1000 individual IAM users.

Exam clue: "employees use corporate SSO to access AWS" → **SAML Federation**
Exam clue: "avoid managing IAM users" → **federation + IAM roles**
Exam clue: "users already authenticate with Azure AD" → **federate Azure AD into AWS**

---

### IAM Identity Center (formerly AWS SSO)

The **modern, recommended** way to do workforce SSO across multiple AWS accounts and applications.

- Previously called **AWS SSO** — exam may still use either name
- Centralized login for all AWS accounts in an Organization
- Supports external IdPs (Azure AD / Entra ID, Okta) via SAML or SCIM
- Built-in identity store if you don't have an external IdP
- Provides: **workforce login, AWS account access, federated SSO**

Exam clue: "centralized employee login across multiple AWS accounts" → **IAM Identity Center**
Exam clue: "company wants SSO for AWS Organization" → **IAM Identity Center**

---

### AWS Directory Service — Managed Microsoft AD

AWS-hosted, fully managed Active Directory.

Use when:
- Windows workloads requiring **domain join**
- **Group Policy**
- **Kerberos** authentication
- Enterprise AD integration with on-prem AD (trust relationship)

Exam clue: "Windows workloads need Active Directory" → **AWS Managed Microsoft AD**
Exam clue: "domain join EC2 instances" → **Managed Microsoft AD** (or AD Connector to proxy to on-prem AD)

---

### IAM vs Identity Center vs Cognito (very important distinction)

| Service | Purpose |
|---------|--------|
| **IAM** | AWS resource permissions (who can do what in AWS) |
| **IAM Identity Center** | Workforce SSO (employees logging into AWS accounts/apps) |
| **Cognito** | Customer/app user authentication (end-users of your application) |

Exam trap: "users of your mobile app need to log in" → **Cognito** (not IAM, not Identity Center)
Exam trap: "employees need SSO across AWS accounts" → **IAM Identity Center** (not Cognito)

---

# Networking — Additional

## Global Accelerator

Routes traffic through AWS global network to nearest edge location.

- Uses static Anycast IP addresses (2)
- Improves performance for **non-HTTP** workloads and TCP/UDP
- Good for gaming, IoT, VoIP

### CloudFront vs Global Accelerator

| | CloudFront | Global Accelerator |
|-|-----------|-------------------|
| Protocol | HTTP/HTTPS | HTTP + TCP/UDP |
| Caches content | Yes | No |
| Static IPs | No | Yes (2 Anycast IPs) |
| Use case | Content delivery | Performance, failover |

Exam clue: "improve performance + need static IP" → **Global Accelerator**
Exam clue: "cache static content globally" → **CloudFront**

---

## CloudFront — Additional

### Origin Access Control (OAC)

Restrict an S3 bucket (or other origin) so it can ONLY be accessed through CloudFront.

How it works:
1. Create OAC on the CloudFront distribution
2. Make S3 bucket private (Block Public Access ON)
3. Add bucket policy granting `s3:GetObject` ONLY to the CloudFront distribution principal (`cloudfront.amazonaws.com`) with `aws:SourceArn` condition matching the distribution
4. Users → CloudFront → S3 (signed with SigV4); direct S3 URLs return 403

OAC vs OAI:
- **OAC** is the modern, recommended solution (released 2022)
- Supports **SSE-KMS** encrypted buckets (OAI does not)
- Supports **all AWS regions** including opt-in regions (OAI does not)
- Supports **dynamic requests** (PUT, DELETE) via signed requests
- OAI still works for legacy but AWS recommends migrating

Exam clue: "users should only access S3 through CloudFront, not directly" → **OAC**
Exam clue: "S3 bucket uses SSE-KMS and is behind CloudFront" → **OAC** (not OAI)

### Signed URLs vs Signed Cookies

| | Signed URL | Signed Cookie |
|-|-----------|--------------|
| Scope | Single file | Multiple files |
| Use | One file download | Premium content access |

---

## API Gateway

Fully managed API hosting.

- REST API, HTTP API, WebSocket API
- Integrates with Lambda, HTTP backends, AWS services
- Supports throttling, caching, authorization (Cognito, IAM, Lambda authorizer)

Exam clue: "serverless API" → **API Gateway + Lambda**

---

# Route 53 — Additional

## Alias vs CNAME

| | Alias | CNAME |
|-|-------|-------|
| Can point to AWS resource | Yes | No |
| Works at zone apex (example.com) | Yes | No |
| Cost | Free | Standard query charge |

Always prefer **Alias** for AWS resources.

---

## Health Checks

Route 53 can check endpoint health and route away from unhealthy targets.

Required for **Failover** routing policy.

---

## Private Hosted Zone

DNS within VPCs only. Must associate VPC with zone.

---

# ELB — Additional

## Key Exam Points

| Feature | Notes |
|---------|-------|
| Cross-zone load balancing | ALB: always on; NLB/GWLB: off by default |
| Connection Draining / Deregistration Delay | Allows in-flight requests to complete before deregistering |
| Sticky Sessions | Route user to same target (ALB uses cookies) |
| SSL Termination | ALB decrypts HTTPS, forwards HTTP to targets (or HTTPS) |
| SNI | ALB/NLB serve multiple TLS certs on same listener (Server Name Indication) |

---

## ALB Routing Rules

- Path-based: `/api/*` → target group A
- Host-based: `api.example.com` → target group B
- Header / query string routing

---

# Kinesis Detail

| Service | Use |
|---------|-----|
| Kinesis Data Streams | Real-time streaming, custom consumers, replay |
| Kinesis Data Firehose | Fully managed delivery to S3/Redshift/OpenSearch |
| Kinesis Data Analytics | SQL on streams |
| Kinesis Video Streams | Video streaming |

Exam clue: "real-time stream with replay capability" → **Kinesis Data Streams**
Exam clue: "stream to S3 without managing consumers" → **Kinesis Data Firehose**

---

# RDS / Aurora — Additional

## Automated Backups vs Snapshots

| Feature | Automated Backup | Manual Snapshot |
|---------|-----------------|----------------|
| Retention | 1–35 days | Indefinite |
| Restore | Point-in-time | Snapshot point only |
| Auto-deleted | Yes (when instance deleted) | No |

---

## RDS Proxy

Connection pooler between app and RDS/Aurora.

Benefits:
- Reduce connection overhead for Lambda (many short-lived connections)
- Automatic failover

Exam clue: "Lambda connects to RDS and hits connection limit" → **RDS Proxy**

---

## Aurora Serverless

Auto-scales compute capacity based on demand.

Exam clue: "unpredictable or intermittent database workload" → **Aurora Serverless**

---

## Aurora Global Database

Primary region + up to 5 secondary read regions.

- Replication < 1 second
- Use for: global read scaling, DR

---

## ElastiCache

Fully managed, in-memory caching service. Two engines:

| Feature | Memcached | Redis |
|---------|-----------|-------|
| Sub-millisecond latency | ✓ | ✓ |
| Data partitioning | ✓ | ✓ |
| Advanced data structures | ✗ | ✓ (sorted sets, hashes, lists) |
| Multi-threaded architecture | ✓ | ✗ |
| Snapshots (persistence) | ✗ | ✓ |
| Replication | ✗ | ✓ |
| Transactions | ✗ | ✓ |
| Pub/Sub | ✗ | ✓ |

**Memcached** = distributed cache designed for simplicity; good as a plain cache or session store. Scale out horizontally.

**Redis** = in-memory data structure store; useful as cache, database, message broker, and queue.

Exam clue: "session store + persistence" → **Redis**
Exam clue: "leaderboard / sorted sets" → **Redis**
Exam clue: "pub/sub messaging" → **Redis**
Exam clue: "simple shared cache, scale out horizontally" → **Memcached**
Exam trap: "multi-threaded cache" → **Memcached** (Redis is single-threaded)

---

# AI / ML

## Bedrock

```text
Use Foundation Models
```

Claude, Llama, Nova.

---

## SageMaker

```text
Train Models
Deploy Models
```

---

## Textract

OCR.

---

## Rekognition

Image analysis.

---

## Comprehend

NLP.

---

## Polly

Text → Speech.

---

## Transcribe

Speech → Text.

---

# Last-Minute Memorization

```text
--- Storage ---
Athena = SQL on S3 (serverless)
Redshift = Data Warehouse
Spectrum = Redshift queries S3
DAX = DynamoDB Cache (microseconds)
EBS = Block, single AZ
EFS = NFS, multi-AZ
FSx for Windows = SMB + Active Directory
FSx for Lustre = HPC / ML + S3 integration
gp3 = preferred general-purpose EBS
st1/sc1 = HDD, cannot boot
Glacier Instant = ms retrieval
Glacier Flexible = Expedited 1-5 min, Standard 3-5 hr, Bulk 5-12 hr
Glacier Deep Archive = 12 hr standard, 48 hr bulk (cheapest)
Object Lock Compliance = immutable, nobody can override
SSE-KMS = encrypt + audit key usage
Presigned URL = temporary private object access
CRR = cross-region S3 replication
Transfer Acceleration = fast S3 uploads globally
DataSync = bulk migration / scheduled sync (on-prem ↔ AWS storage)
Storage Gateway = ongoing hybrid storage (NFS/SMB/iSCSI keeps working on-prem)
Tape Gateway = replace physical tape backups

--- Database ---
RDS engines = MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, Aurora, Db2
RDS Multi-AZ = HA (standby, no reads)
RDS Read Replica = Read Scaling, up to 5 per source (not HA)
Aurora = 6 copies across 3 AZs (storage self-healing)
Aurora = up to 15 read replicas per region
Aurora Serverless = variable/intermittent workload
Aurora Global = 1 primary + 5 secondary regions, < 1s replication, RTO < 1 min
RDS Proxy = Lambda + RDS connection pooling
DocumentDB = MongoDB
Keyspaces = Cassandra
Neptune = Graph
Timestream = Time-Series
QLDB = Ledger (immutable audit log)
ElastiCache Redis = persistence, sessions, pub/sub
ElastiCache Memcached = simple cache, multi-threaded

--- Compute ---
Spot = cheapest (interruptible)
Reserved = cheapest for predictable long-running
Savings Plans = flexible discounts
Dedicated Hosts = licensing / compliance
Cluster Placement Group = low latency / HPC
Spread Placement Group = max HA
Partition Placement Group = Hadoop, Kafka, Cassandra
Lambda max timeout = 15 minutes
Provisioned Concurrency = no cold starts
Reserved Concurrency = cap Lambda concurrency
Fargate = serverless containers
App Runner = simplest containerized web app

--- Networking ---
IGW = public internet
NAT Gateway = private subnet outbound internet
Egress-Only IGW = IPv6 outbound only
Gateway Endpoint = S3 + DynamoDB, no internet, free
Interface Endpoint = all other services via PrivateLink
PrivateLink = share service across VPCs without peering
Transit Gateway = hub for many VPCs (transitive)
VPC Peering = two VPCs only (not transitive)
Direct Connect = dedicated private circuit
Site-to-Site VPN = IPSec over internet
Session Manager = SSH without bastion or port 22
Bastion Host = jump box to private subnet (if no SSM)
CloudFront OAC = S3 accessible only via CloudFront
CloudFront = cache static content globally (HTTP)
Global Accelerator = static IPs + TCP/UDP performance
ALB = HTTP/HTTPS, path/host routing
NLB = TCP/UDP, extreme performance, static IP
GWLB = 3rd-party firewalls/appliances
Route 53 Alias = free, points to AWS resources, apex domain
Route 53 Failover = REQUIRES health checks
Route 53 health check for private resource = CloudWatch alarm health check
CloudFront OAC = S3 accessible only via CloudFront (works with SSE-KMS; OAI does not)

--- Messaging ---
SQS = decouple, queue (pull)
SQS message max = 256 KB (use Extended Client + S3 for larger, up to 2 GB)
SQS FIFO = exactly-once, ordered, 300 TPS (3000 with batching)
SQS DLQ = failed messages
SQS Visibility Timeout = hide message while processing
SNS = pub/sub (push)
SNS Fan-Out = SNS → multiple SQS queues
SNS FIFO = exactly-once delivery (subscribers must be SQS FIFO or Lambda)
EventBridge = event bus, SaaS sources, schedule, archive+replay
Kinesis Data Streams = real-time + replay; 1MB/s in, 2MB/s out per shard
Kinesis Firehose = managed delivery to S3/Redshift/OpenSearch (~60s buffer, NOT real-time)
Lambda 15-min limit → use Step Functions for longer workflows
API Gateway + Lambda = serverless API (29s integration timeout)
ALB = Layer 7
NLB = Layer 4
GWLB = Layer 3 (GENEVE port 6081)

--- Security ---
Explicit Deny Wins
IAM Role = temporary credentials (not access keys)
AssumeRole = cross-account access
SCP = max permissions guardrail in AWS Organizations
Permission Boundary = max permissions for IAM entity
SAML Federation = corporate SSO → AWS
Cognito User Pool = app sign-in (JWT)
Cognito Identity Pool = app users → AWS credentials
Secrets Manager = auto-rotate secrets
Parameter Store = config values, no auto-rotation
KMS = regional, max 4 KB per API call
Envelope Encryption = GenerateDataKey → encrypt large data with DEK locally
WAF = SQL injection, XSS, IP blocking
Shield Standard = free, all customers
Shield Advanced = DDoS + DRT support + cost protection
GuardDuty = threat detection (CloudTrail + Flow Logs + DNS)
Macie = sensitive data in S3
Inspector = vulnerability scanning
Security Hub = central security dashboard
ACM = free SSL/TLS certs (ALB, CloudFront, API GW — not EC2)

--- Monitoring ---
CloudWatch = metrics, logs, alarms
CloudWatch Agent = memory + disk metrics (not in default EC2)
CloudTrail = API call audit (who did what)
AWS Config = resource config history + compliance
X-Ray = distributed tracing

--- DR ---
RPO = data loss tolerance (backup frequency)
RTO = downtime tolerance (recovery speed)
Backup & Restore = cheapest, hours
Pilot Light = DB only running in DR, minutes-1h
Warm Standby = scaled-down always running, minutes
Multi-Site Active/Active = fastest, most expensive

--- Well-Architected ---
6 Pillars: OpEx, Security, Reliability, PerfEff, Cost, Sustainability
WAF Tool → Well-Architected Review → HRIs + MRIs
HRI = High Risk Issue (e.g., no MFA on root, no encryption at rest)
Lenses: Serverless, SaaS, ML, Data Analytics, IoT, Financial Services
OpEx: perform ops as code, small reversible changes, anticipate failure
Security: strong identity, traceability, security at all layers, keep people away from data
Reliability: auto-recover, test recovery, scale horizontally, stop guessing capacity
PerfEff: go global in minutes, serverless, mechanical sympathy
Cost: consumption model, analyze and attribute expenditure
Sustainability: maximize utilization, managed services, reduce downstream impact
```

---

# Practice Questions

> **How to read these:** Apply the "Last Sentence First" rule. The last sentence usually contains the qualifier (MOST cost-effective, LEAST overhead, HIGHEST availability, MOST secure). That qualifier eliminates 2 of 4 options before you even read the scenario.

---

## Q1 — Decoupling (SQS pattern)

A company runs a web app on EC2 that processes user-uploaded images. Traffic is spiky — sometimes 10 uploads/minute, sometimes 10,000. The processing tier sometimes crashes when overwhelmed, losing user uploads. Which solution provides the MOST reliable architecture with the LEAST operational overhead?

A. Scale the EC2 processing tier vertically to a larger instance type
B. Put an Application Load Balancer in front of the processing tier
C. Put uploads in an SQS queue; have an Auto Scaling group of EC2 workers poll the queue
D. Write uploads to an RDS database and have workers query for new rows

**Answer: C**

**Why:** SQS decouples producers from consumers. The queue absorbs spikes (buffer), workers scale based on queue depth (CloudWatch metric `ApproximateNumberOfMessagesVisible`), and no messages are lost if a worker crashes (visibility timeout returns them). A is vertical scaling — doesn't help spikes. B/D don't decouple.

**Trigger words to memorize:** "spiky traffic" + "lost requests when overwhelmed" → **SQS**

---

## Q2 — Cross-Region DR (cost-sensitive)

A company needs a DR plan for a 10 TB on-prem database. RTO is 24 hours, RPO is 24 hours. What is the MOST cost-effective solution?

A. Multi-site active/active across two regions
B. Warm standby with Aurora Global Database
C. Back up nightly to S3 using AWS Backup; restore on demand
D. Pilot light with EC2 instances stopped in DR region

**Answer: C**

**Why:** 24h RTO/RPO is very relaxed → cheapest option wins. Backup & Restore matches. A/B/D all keep infrastructure warm = unnecessary spend.

**Pattern:** RTO/RPO measured in **hours** → Backup & Restore. **Minutes** → Pilot Light or Warm Standby. **Seconds** → Multi-site Active/Active.

---

## Q3 — Private subnet → S3

EC2 instances in a private subnet need to read objects from S3. Security team requires that traffic NEVER traverse the public internet. Which is MOST cost-effective?

A. NAT Gateway in a public subnet, route 0.0.0.0/0 through it
B. VPC Gateway Endpoint for S3
C. VPC Interface Endpoint (PrivateLink) for S3
D. Site-to-Site VPN to AWS

**Answer: B**

**Why:** Gateway Endpoints for S3 and DynamoDB are **free**, use route table entries, and keep traffic on the AWS network. A uses internet via NAT (also costs $/hr + $/GB). C works but Interface Endpoints cost per hour + per GB — not the cheapest. D is unrelated.

**Memorize:** S3 + DynamoDB = **Gateway Endpoint (free)**. Everything else = Interface Endpoint.

---

## Q4 — Lambda + RDS connection storm

A Lambda function connects to an RDS MySQL database. As Lambda scales out, the database hits `max_connections` and starts rejecting connections. What is the BEST solution?

A. Increase the RDS instance size
B. Switch the database to DynamoDB
C. Add RDS Proxy between Lambda and RDS
D. Use Lambda Provisioned Concurrency

**Answer: C**

**Why:** RDS Proxy pools and reuses connections — purpose-built for serverless connecting to RDS. A treats symptom, not cause. B is an architecture change, not asked. D doesn't reduce connection count.

**Memorize:** "Lambda + RDS + connection limit" → **RDS Proxy** (always).

---

## Q5 — Object immutability (compliance)

A financial services company must store trade records for 7 years. Records MUST NOT be deletable or modifiable by anyone, including root account holders, during the retention period. Which solution?

A. S3 Versioning with MFA Delete
B. S3 Object Lock in Governance mode
C. S3 Object Lock in **Compliance** mode with a 7-year retention period
D. S3 Glacier Deep Archive with vault lock

**Answer: C**

**Why:** Governance allows override with special permission. Compliance cannot be overridden — even by root. D is a distractor (S3 Glacier vaults use Vault Lock — works, but Object Lock Compliance is the modern S3 answer; on the exam, choose Object Lock Compliance when scenario says "S3").

**Memorize:** "Cannot be deleted by ANYONE including root" → **Object Lock Compliance Mode**.

---

## Q6 — CloudFront + S3 (lock down origin)

A static website is hosted in S3 and distributed via CloudFront. The security team requires that users cannot bypass CloudFront and access S3 directly. Which is the AWS-recommended solution?

A. Make the S3 bucket private and use a signed URL
B. Use S3 Block Public Access only
C. Use CloudFront Origin Access Control (OAC) and a bucket policy granting access only to the distribution
D. Move the website to EC2 behind an ALB

**Answer: C**

**Why:** OAC (newer, recommended over OAI) lets only CloudFront read the bucket. Bucket stays private; users get content only through CloudFront. A is for time-limited single-file access. B alone doesn't grant CloudFront access.

---

## Q7 — Routing global users to lowest-latency region

An app is deployed in `us-east-1`, `eu-west-1`, and `ap-southeast-1`. Users worldwide should be routed to the region with the lowest latency. Which Route 53 routing policy?

A. Geolocation
B. Geoproximity
C. Latency-based
D. Weighted

**Answer: C**

**Trap:** Geolocation routes by *user location* (e.g., all of Germany → eu-west-1) — not necessarily the lowest latency. Latency-based routes by **measured latency** between user and AWS region.

**Memorize:**
- Lowest **latency** → Latency policy
- User **location** (compliance, language) → Geolocation
- Shift load between regions by ratio → Weighted
- Shift based on region resource location → Geoproximity (requires Route 53 Traffic Flow)

---

## Q8 — Static IP + multi-region failover for a TCP game server

A multiplayer game backend uses UDP. The company wants players routed to the nearest healthy region and needs static IP addresses for firewall whitelisting. Which service?

A. Route 53 with latency-based routing
B. CloudFront
C. AWS Global Accelerator
D. Network Load Balancer per region with Route 53 failover

**Answer: C**

**Why:** Global Accelerator gives **2 static Anycast IPs**, supports **UDP**, and routes to the nearest healthy endpoint with sub-second failover. CloudFront is HTTP-only and doesn't expose static IPs.

**Memorize triggers:** UDP/TCP non-HTTP + static IPs + global users → **Global Accelerator**.

---

## Q9 — Choosing storage for shared Windows file access

A team of Windows users on EC2 needs a shared file system that supports SMB, NTFS permissions, and Active Directory integration. Which service?

A. EFS
B. FSx for Lustre
C. FSx for Windows File Server
D. S3 mounted as a file system

**Answer: C**

**Memorize:**
- **EFS** → Linux/NFS only
- **FSx for Windows** → SMB + AD + NTFS
- **FSx for Lustre** → HPC/ML, POSIX, integrates with S3
- **FSx for NetApp ONTAP** → multi-protocol (NFS + SMB), advanced enterprise features

---

## Q10 — Auditing "who deleted that S3 bucket?"

A bucket was deleted yesterday. The security team needs to know which IAM user did it. Which service?

A. CloudWatch Logs
B. CloudTrail
C. AWS Config
D. VPC Flow Logs

**Answer: B**

**Memorize the trio:**
- **CloudTrail** → *Who* made an API call (audit log of actions)
- **AWS Config** → *What* the resource looked like over time (configuration state)
- **CloudWatch** → *How* the resource is performing (metrics, logs)

---

## Q11 — DDoS protection with cost guarantees

A public-facing app on ALB suffered a DDoS attack last month, resulting in a large data transfer bill. Leadership wants protection AND reimbursement for DDoS-related scaling costs. Which is the MOST appropriate?

A. AWS Shield Standard
B. AWS Shield Advanced
C. AWS WAF only
D. CloudFront

**Answer: B**

**Why:** Shield Standard is free and automatic (L3/L4). **Shield Advanced** adds: sophisticated attack protection, 24/7 access to AWS DDoS Response Team (DRT), and **cost protection** (refunds Auto Scaling charges from attack). The keyword is "cost protection" or "DRT".

---

## Q12 — Centralized config for many microservices

A team has 50 Lambda functions and 30 ECS tasks that all need access to the same database password, which must rotate every 30 days. Which service?

A. Store the password in environment variables
B. Store it in Systems Manager Parameter Store (standard tier)
C. Store it in AWS Secrets Manager
D. Store it in a private S3 bucket

**Answer: C**

**Why:** Secrets Manager provides **automatic rotation** out of the box (Lambda-based rotation for RDS, Redshift, DocumentDB, etc.). Parameter Store **does not auto-rotate**.

**Decision rule:**
- Auto rotation needed → **Secrets Manager**
- Just store config or shared values → **Parameter Store** (cheaper)

---

## Q13 — Well-Architected vocabulary (recognition)

Which of the following are design principles of the **Reliability** pillar? (Choose TWO)

A. Make frequent, small, reversible changes
B. Test recovery procedures
C. Scale horizontally to increase aggregate workload availability
D. Implement a strong identity foundation
E. Adopt a consumption model

**Answer: B and C**

**Why:**
- A → Operational Excellence
- D → Security
- E → Cost Optimization

**Study tip:** Memorize the *first 2 words* of each design principle per pillar. The exam tests pattern-matching, not deep understanding.

---

## Q14 — High Risk Issue identification

A Well-Architected Review identifies that the production VPC has a single NAT Gateway in one AZ, and the RDS database is in single-AZ deployment. The reviewer flags this as a High Risk Issue (HRI). Which pillar do these findings belong to?

A. Operational Excellence
B. Security
C. **Reliability**
D. Cost Optimization

**Answer: C**

**Why:** Single AZ = single point of failure. Reliability HRIs focus on "single point of failure," "no backups," "no auto-recovery," "untested DR."

**Common HRI examples (memorize):**
- No MFA on root → Security
- Encryption disabled → Security
- Single-AZ critical resources → Reliability
- No backups / untested restores → Reliability
- No runbooks / no monitoring → Operational Excellence
- Idle / over-provisioned resources → Cost Optimization

---

## Q15 — Decision between SNS and EventBridge

A company wants to react to "EC2 instance entered stopped state" by triggering a Lambda function and a Step Functions workflow. Which is MOST appropriate?

A. SNS topic with two subscriptions
B. SQS queue with two consumers
C. EventBridge rule on the EC2 state-change event with two targets
D. CloudWatch alarm

**Answer: C**

**Why:** "React to AWS service events" is the **EventBridge** trigger phrase. EC2 emits state-change events to the default event bus automatically. SNS would require something to publish the event first.

**Memorize:**
- React to AWS service events → **EventBridge**
- Fan out a custom message to many consumers → **SNS**
- Decouple producer/consumer with retry/buffer → **SQS**

---

## Q16 — Placement Group selection

A high-performance computing (HPC) workload needs the LOWEST possible network latency between nodes. Which placement group?

A. Cluster
B. Spread
C. Partition
D. None

**Answer: A**

**Memorize:**
- **Cluster** = same rack, same AZ — lowest latency, highest risk if rack fails
- **Spread** = different hardware racks — max HA, max 7 instances per AZ
- **Partition** = grouped racks, used for distributed big-data (Hadoop, Kafka, Cassandra)

---

## Q17 — Cognito User vs Identity Pool

A mobile photo-sharing app authenticates users via Google sign-in, then needs each user's device to upload directly to a user-specific S3 prefix. Which Cognito feature provides AWS credentials to the device?

A. Cognito User Pool
B. Cognito Identity Pool
C. IAM Users with access keys
D. STS GetSessionToken

**Answer: B**

**Memorize:**
- **User Pool** = sign-in directory (issues JWT)
- **Identity Pool** = trades a token (Google, Apple, User Pool, SAML) for **temporary AWS credentials**

Typical pattern: User Pool **+** Identity Pool together.

---

## Q18 — Cost optimization for unpredictable database

A SaaS app has a database that is heavily used during business hours and nearly idle on nights/weekends. Which is MOST cost-effective?

A. RDS MySQL Multi-AZ on an r6g.xlarge
B. Aurora Serverless v2
C. DynamoDB On-Demand
D. RDS with read replicas

**Answer: B**

**Why:** Aurora Serverless auto-scales compute up and down (even to near-zero) based on actual load. Perfect for predictably bursty/idle workloads.

---

## Q19 — Migration: schema conversion

A company is moving from on-prem Oracle to Aurora PostgreSQL. The data must be migrated with minimal downtime. Which combination?

A. DMS only
B. SCT only
C. SCT to convert schema + DMS with CDC for continuous data replication
D. Snowball Edge to physically ship the database

**Answer: C**

**Memorize:**
- Same engine (MySQL → MySQL) → **DMS only**
- Different engine (Oracle → PostgreSQL) → **SCT + DMS**
- DMS CDC = Change Data Capture → keeps source/target in sync for minimal downtime cutover

---

## Q20 — Multi-account permission guardrails

A company uses AWS Organizations with 200 accounts. Security wants to PREVENT anyone in any member account from disabling CloudTrail or using regions outside `us-east-1` and `us-west-2`. Which is MOST appropriate?

A. IAM policies attached to every user in every account
B. Service Control Policies (SCPs) at the OU level
C. Permission boundaries on every IAM role
D. AWS Config rules

**Answer: B**

**Why:** SCPs apply org-wide guardrails to entire accounts/OUs — even root in the member account cannot bypass them. A doesn't scale. C is per-entity. D detects but doesn't prevent.

**Memorize:**
- **SCP** = max permissions for an **account** (Organizations)
- **Permission Boundary** = max permissions for an **IAM entity** (user/role)
- **IAM policy** = what the entity actually gets

---

## Q21 — High IOPS temporary storage

A media company is designing a solution for graphic rendering. The application requires up to 400 GB of storage for temporary data that is discarded after rendering. The application requires approximately 40,000 random IOPS.

What is the MOST cost-effective storage option?

A. A storage-optimized EC2 instance with instance store storage
B. A Provisioned IOPS SSD (io1 or io2) EBS volume
C. A burstable EC2 instance with a Throughput Optimized HDD (st1) EBS volume
D. A burstable EC2 instance with Amazon S3 over a VPC endpoint

**Answer: A**

**Why:** The data is **temporary** (discarded after use) and requires **high random IOPS**. Instance store is physically attached NVMe — delivers the highest IOPS at no additional cost (included in the instance price). io1/io2 EBS can hit high IOPS but costs extra per GB + IOPS and persists unnecessarily. st1 is throughput-optimized HDD — low IOPS, wrong type entirely. S3 is object storage, not suitable for 40,000 random IOPS.

**Memorize:** "high IOPS + temporary/scratch data + cost-effective" → **Instance Store**

---

# Question-Reading Tactics

## Step-by-step approach (use during the exam)

1. **Jump to last sentence first.** Find the qualifier: MOST cost-effective, LEAST overhead, MOST secure, HIGHEST availability, SIMPLEST.
2. **Scan answer choices.** Eliminate any that obviously violate the qualifier (e.g., "manage your own X" when the qualifier is LEAST overhead).
3. **Now read the scenario** with the qualifier in mind.
4. **Map keywords to services** using your cheatsheet patterns.
5. **Pick the AWS-preferred answer** (managed service, serverless, multi-AZ, auto scaling).

---

## Common Distractor Patterns

| Distractor | Why It's Wrong |
|-----------|----------------|
| "Install agent on EC2 and write custom script" | Almost never the answer — operational overhead |
| "Store credentials in environment variables" | Never the answer — use Secrets Manager or IAM Role |
| "Use access keys for cross-account" | Never the answer — use AssumeRole |
| "Place EC2 in public subnet with public IP" | Rarely correct unless the question says "internet-facing" |
| "Use Elastic IP for HA" | EIP doesn't provide HA — use ALB + multi-AZ |
| "Use CloudFront for non-HTTP" | CloudFront is HTTP/HTTPS only — use Global Accelerator |
| "Use Multi-AZ for read scaling" | Multi-AZ = HA only; read replicas = read scaling |
| "Use Read Replica for HA" | Read replicas don't auto-failover (except Aurora) |
| "Increase instance size" | Vertical scaling is rarely the AWS answer; prefer Auto Scaling |

---

## Trigger-Phrase → Service Quick Reference

| Trigger Phrase | Answer |
|----------------|--------|
| "decouple" | SQS |
| "fan out" / "multiple subscribers" | SNS |
| "react to AWS service event" | EventBridge |
| "real-time stream" + "replay" | Kinesis Data Streams |
| "deliver stream to S3 without managing consumers" | Kinesis Data Firehose |
| "serverless SQL on S3" | Athena |
| "data warehouse" / "BI / analytics" | Redshift |
| "query S3 from Redshift without loading" | Redshift Spectrum |
| "MongoDB-compatible" | DocumentDB |
| "Cassandra-compatible" | Keyspaces |
| "graph database" | Neptune |
| "time-series" | Timestream |
| "immutable ledger" | QLDB |
| "microsecond latency for DynamoDB" | DAX |
| "global users, low-latency reads" (DynamoDB) | Global Tables |
| "global low-latency reads" (relational) | Aurora Global Database |
| "Lambda hits RDS connection limit" | RDS Proxy |
| "intermittent / unpredictable DB workload" | Aurora Serverless |
| "free SSL certificate" | ACM |
| "auto-rotate database password" | Secrets Manager |
| "store config values cheaply" | Parameter Store |
| "private connection to S3 from VPC" | Gateway Endpoint |
| "private connection to other AWS services from VPC" | Interface Endpoint / PrivateLink |
| "connect many VPCs" | Transit Gateway |
| "static IP + global performance" | Global Accelerator |
| "cache static content globally" | CloudFront |
| "restrict S3 access to CloudFront only" | Origin Access Control (OAC) |
| "share private S3 object temporarily" | Presigned URL |
| "WORM / immutable storage" | S3 Object Lock Compliance Mode |
| "cross-region backup" | S3 CRR |
| "transfer large data center to AWS quickly" | Snowball Edge (or DataSync if online) |
| "hybrid file storage cached in AWS" | Storage Gateway (File Gateway) |
| "SSH to private EC2 without bastion" | Systems Manager Session Manager |
| "audit who called an API" | CloudTrail |
| "track resource configuration changes" | AWS Config |
| "memory/disk metrics for EC2" | CloudWatch Agent |
| "trace requests across microservices" | X-Ray |
| "DDoS protection with cost guarantee" | Shield Advanced |
| "SQL injection / XSS protection" | WAF |
| "sensitive data discovery in S3" | Macie |
| "threat detection from CloudTrail + DNS + Flow Logs" | GuardDuty |
| "central security findings dashboard" | Security Hub |
| "vulnerability scanning EC2/ECR/Lambda" | Inspector |

---

# Study Plan (Final ~10 days)

Given June 4 and June 11 classes (2h each) plus your 3–4h/day:

**Days 1–3 (before June 4 class)**
- Read this cheatsheet end-to-end twice
- Take **one full-length practice test** (Tutorials Dojo or Whizlabs) under timed conditions
- Review every wrong answer; write a one-line note in the margin of this doc

**Days 4–5 (after June 4 class)**
- Drill: SQS vs SNS vs EventBridge scenarios
- Drill: All Well-Architected pillar design principles (flashcards)
- Drill: VPC endpoints, NAT vs IGW vs Egress-Only
- One **topic-focused** practice quiz on weakest area

**Days 6–8**
- Two more full-length practice tests
- Goal: ≥80% on practice tests means you're ready

**Day 9 (after June 11 class)**
- Light review only — re-read the Last-Minute Memorization section
- Practice question-reading tactic (last sentence first)
- Sleep well

**Day 10 (exam day)**
- Scan only: Last-Minute Memorization + Trigger-Phrase Reference
- Don't cram new material

---

# Recommended Practice Test Sources

```text
Tutorials Dojo (Jon Bonso) — closest in difficulty to real exam
AWS Skill Builder — official sample questions and exam prep
Whizlabs — good question volume
AWS Official Practice Exam (free with AWS Skill Builder subscription)
```

Target: consistently **80%+** on Tutorials Dojo timed mode = high confidence on real exam.

---

# Final Reminders

- The exam is 65 questions, 130 minutes, scaled scoring (720/1000 to pass)
- Multiple-choice (1 answer) and multiple-response (2 or 3 answers — question tells you)
- Mark and skip questions you're unsure of; come back to them
- Trust your gut on the first read — AWS doesn't usually use trick wording
- If two answers seem correct, pick the one with **less operational overhead** or **more managed services**