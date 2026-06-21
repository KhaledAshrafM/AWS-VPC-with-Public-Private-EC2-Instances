# AWS VPC with Public & Private EC2 Instances

## 📖 Overview

This project focused on building a complete AWS networking environment using Amazon VPC and deploying EC2 instances in both public and private subnets.

The goal was to understand how networking, routing, security groups, and EC2 instances work together in a real-world cloud architecture. The project also explored AWS's VPC creation wizard and Resource Map, which can automatically build an entire network architecture following AWS best practices.

For branding purposes, all resources were named using the **Orange** naming convention.

---

## 🏗️ Architecture

```text
                               Internet
                                   │
                                   ▼
                         Orange Internet Gateway
                                   │
                                   ▼
                        Orange Public Route Table
                                   │
                                   ▼
                    Orange Public Subnet (10.0.0.0/24)
                                   │
                                   ▼
                     Orange Public EC2 Instance
                     (Orange Public Server)

----------------------------------------------------------------

                           Orange VPC
                          (10.0.0.0/16)

----------------------------------------------------------------

                    Orange Private Route Table
                           (Local Route)
                                   │
                                   ▼
                   Orange Private Subnet (10.0.1.0/24)
                                   │
                                   ▼
                    Orange Private EC2 Instance
                    (Orange Private Server)

                                   ▲
                                   │
                        SSH Access Allowed Only
                        From Public Security Group
```

---

## 🎯 Project Objectives

- Create a custom Amazon VPC.
- Configure public and private subnets.
- Deploy EC2 instances in different network zones.
- Configure Internet Gateway connectivity.
- Configure Route Tables.
- Create and manage Security Groups.
- Understand SSH access control.
- Explore AWS VPC Resource Maps.
- Learn AWS networking best practices.

---

## 🛠️ Resources Created

| Resource | Name |
|-----------|--------|
| VPC | Orange VPC |
| Public Subnet | Orange Public Subnet |
| Private Subnet | Orange Private Subnet |
| Internet Gateway | Orange IG |
| Public Route Table | Orange Public Route Table |
| Private Route Table | Orange Private Route Table |
| Public Security Group | Orange Public Security Group |
| Private Security Group | Orange Private Security Group |
| Public EC2 Instance | Orange Public Server |
| Private EC2 Instance | Orange Private Server |
| Key Pair | Orange Key Pair |

---

## 💻 Public EC2 Instance

### Configuration

| Setting | Value |
|----------|--------|
| Name | Orange Public Server |
| AMI | Amazon Linux 2023 |
| Instance Type | t2.micro |
| Subnet | Orange Public Subnet |
| Security Group | Orange Public Security Group |
| Public IP | Enabled |

### Purpose

The public EC2 instance was deployed in the public subnet to demonstrate internet-accessible resources.

Because the subnet has a route to the Internet Gateway, AWS automatically assigned a public IPv4 address, allowing external connectivity.

---

## 🤐 Private EC2 Instance

### Configuration

| Setting | Value |
|----------|--------|
| Name | Orange Private Server |
| AMI | Amazon Linux 2023 |
| Instance Type | t2.micro |
| Subnet | Orange Private Subnet |
| Security Group | Orange Private Security Group |
| Public IP | Disabled |

### Purpose

The private EC2 instance was deployed inside a private subnet with no direct internet access.

This setup mirrors production environments where databases and backend services remain isolated from public networks.

---

## 🔑 Key Pair Configuration

A key pair was created to securely access EC2 instances.

### Key Pair Settings

| Setting | Value |
|----------|--------|
| Name | Orange Key Pair |
| Type | RSA |
| Format | .pem |

### Why Key Pairs?

AWS uses public-key cryptography to authenticate users connecting to EC2 instances.

The public key is stored on the server, while the private key remains with the administrator.

---

## 🌐 Public Route Table

### Routes

| Destination | Target |
|------------|---------|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | Orange IG |

### Purpose

The route:

```text
0.0.0.0/0 → Orange IG
```

allows all internet-bound traffic to pass through the Internet Gateway, making the subnet public.

---

## 🚷 Private Route Table

### Routes

| Destination | Target |
|------------|---------|
| 10.0.0.0/16 | local |

### Purpose

No route exists to the Internet Gateway.

```text
0.0.0.0/0 → Internet Gateway ❌
```

This prevents private resources from communicating directly with the internet.

---

## 🔒 Security Groups

### Public Security Group

#### Inbound Rules

| Type | Protocol | Port | Source |
|--------|----------|------|--------|
| HTTP | TCP | 80 | 0.0.0.0/0 |

Allows public web traffic from anywhere on the internet.

---

### Private Security Group

#### Inbound Rules

| Type | Protocol | Port | Source |
|--------|----------|------|--------|
| SSH | TCP | 22 | Orange Public Security Group |

### Why This Matters

Instead of allowing SSH from anywhere (`0.0.0.0/0`), access is restricted to resources that belong to the Public Security Group.

This significantly improves security by limiting access to trusted resources only.

---

## 🔄 Traffic Flow

### Public EC2 Instance

```text
Internet
    ↓
Internet Gateway
    ↓
Public Route Table
    ↓
Public Subnet
    ↓
Orange Public Server
```

### Private EC2 Instance

```text
Orange Public Server
         ↓
     SSH Access
         ↓
Orange Private Server
```

The private server is protected from direct internet exposure.

---

## ⚡ VPC Wizard & Resource Map

One of the most interesting parts of this project was exploring AWS's modern VPC creation wizard.

### Features Explored

- VPC and More option
- Automatic subnet creation
- Automatic route table creation
- Automatic Internet Gateway creation
- Resource map visualization
- Multi-AZ architecture design

### Resource Map Benefits

The Resource Map provides a visual representation of:

- VPCs
- Subnets
- Route Tables
- Internet Gateways
- Network ACLs

This makes network architecture easier to understand and troubleshoot.

---

## 📚 Key Concepts Learned

### Amazon VPC

A logically isolated virtual network within AWS.

### EC2

A virtual server running inside AWS.

### Public Subnet

A subnet that has a route to an Internet Gateway.

### Private Subnet

A subnet without internet access.

### Security Groups

Stateful firewalls attached directly to resources.

### SSH

A secure protocol used to access remote servers.

### Internet Gateway

Provides internet connectivity for public resources.

### Resource Maps

Visual diagrams that display relationships between VPC resources.

---

## 🎓 Lessons Learned

- Public EC2 instances require a public subnet and Internet Gateway access.
- Private EC2 instances should not be directly accessible from the internet.
- Security Groups can reference other Security Groups instead of IP addresses.
- Key pairs provide secure authentication for EC2 access.
- AWS Resource Maps make network visualization much easier.
- The VPC wizard can automatically create production-style network architectures.

---

## 🚀 Skills Demonstrated

- Amazon VPC Configuration
- EC2 Deployment
- AWS Networking
- Security Group Management
- SSH Access Configuration
- Route Table Configuration
- Public & Private Subnet Design
- Cloud Security Fundamentals
- AWS Resource Map Analysis

---

## 🧹 Cleanup

After completing the project, all resources were terminated and deleted to avoid AWS charges:

- EC2 Instances
- VPC
- Subnets
- Route Tables
- Internet Gateway
- Security Groups
- Network ACLs
- Key Pair

---

## 📌 Technologies Used

- Amazon Web Services (AWS)
- Amazon VPC
- Amazon EC2
- Internet Gateway
- Route Tables
- Security Groups
- Network ACLs
- SSH

---

## 🌟 Real-World Use Case

This architecture reflects a common enterprise deployment model:

- Public-facing web servers run in public subnets.
- Backend services and databases run in private subnets.
- Security Groups restrict communication between tiers.
- Internet access is tightly controlled.

This layered design improves both security and scalability.

---

### Author

**Khaled Ashraf**

Technical Support Engineer | AWS Learner | Cloud & DevOps Enthusiast
