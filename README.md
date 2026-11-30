# Secure AWS Network Architecture & Hybrid Connectivity

## Project Overview

This project focuses on designing and implementing a secure, scalable, and highly available network architecture on Amazon Web Services (AWS).

The architecture combines private networking, hybrid connectivity, network security, content delivery, monitoring, and incident response. It follows a layered security approach to protect cloud resources, control network traffic, and provide secure access to applications and services.

## Project Objectives

- Design a secure and scalable AWS network architecture.
- Isolate application and database resources using public and private subnets.
- Establish private communication between different VPCs.
- Design hybrid connectivity between AWS and on-premises networks.
- Implement network segmentation and access control.
- Protect applications against common web threats and DDoS attacks.
- Improve application performance and content delivery.
- Monitor network traffic and detect suspicious activities.
- Develop an incident response and recovery strategy.

## Architecture Diagram

![AWS Network Architecture](01_Project_Diagram/AWS-Architecture.png)

The target architecture follows a Hub-and-Spoke model with multiple Availability Zones, private application and database subnets, centralized connectivity, layered security, and network monitoring.

## Project Roadmap

The project is divided into four main phases.

### Week 1 — VPC Core Architecture

Establishing the core AWS infrastructure and network security foundation.

- VPC and CIDR planning.
- Public and private subnets across two Availability Zones.
- Internet Gateway, NAT Gateway, and Route Tables.
- EC2, Application Load Balancer, and Amazon RDS.
- Security Groups, Network ACLs, and IAM roles.
- AWS Systems Manager Session Manager.
- VPC Flow Logs and CloudTrail logging baseline.

### Week 2 — Advanced Connectivity & Hybrid Networking

Establishing secure private connectivity and designing hybrid network solutions.

- VPC Peering and bidirectional routing.
- S3 Gateway and SSM Interface Endpoints.
- AWS PrivateLink.
- Route 53 Private Hosted Zone.
- Client VPN and network segmentation.
- AWS Transit Gateway.
- Site-to-Site VPN and Direct Connect concepts.
- Network traffic analysis using Amazon Athena.

### Week 3 — Edge Security, WAF, DDoS & Content Delivery

Improving application security, availability, and content delivery.

- Amazon CloudFront and S3 Origin Access Control (OAC).
- Route 53 DNS, health checks, and failover.
- AWS WAF and managed security rules.
- AWS Global Accelerator.
- AWS Firewall Manager.
- AWS Shield and DDoS mitigation planning.
- Edge security testing and WAF log analysis.

### Week 4 — Monitoring, Detection & Incident Response

Monitoring network activity, detecting security incidents, and developing response and recovery procedures.

- VPC Traffic Mirroring.
- Amazon CloudWatch alarms.
- Athena security detection queries.
- Incident response simulation.
- Resource isolation and quarantine.
- EBS and RDS snapshots for evidence preservation.
- Incident response and recovery runbook.
- Final connectivity testing and architecture validation.

## AWS Services

| Category | AWS Services |
|---|---|
| Networking | Amazon VPC, Route Tables, Internet Gateway, NAT Gateway, VPC Peering, Transit Gateway |
| Private & Hybrid Connectivity | VPC Endpoints, AWS PrivateLink, Client VPN, Site-to-Site VPN, Direct Connect |
| Compute & Database | Amazon EC2, Application Load Balancer, Amazon RDS |
| Security | Security Groups, Network ACLs, IAM, AWS Certificate Manager, AWS WAF, AWS Shield, Firewall Manager |
| DNS & Content Delivery | Amazon Route 53, Amazon CloudFront, AWS Global Accelerator |
| Storage | Amazon S3, Amazon EBS |
| Monitoring & Analytics | VPC Flow Logs, AWS CloudTrail, Amazon CloudWatch, Amazon Athena, VPC Traffic Mirroring |
| Resource Management | AWS Systems Manager |

## Network Design

**AWS Region:** eu-north-1 (Stockholm)

| Network | CIDR Block |
|---|---|
| Hub VPC | 10.0.0.0/16 |
| Spoke VPC | 10.1.0.0/16 |
| Public Subnet — AZ-a | 10.0.1.0/24 |
| Public Subnet — AZ-b | 10.0.2.0/24 |
| Private App Subnet — AZ-a | 10.0.11.0/24 |
| Private App Subnet — AZ-b | 10.0.12.0/24 |
| Private DB Subnet — AZ-a | 10.0.21.0/24 |
| Private DB Subnet — AZ-b | 10.0.22.0/24 |
| Proposed On-Premises Network | 192.168.0.0/16 |
| Proposed Client VPN Pool | 10.100.0.0/22 |

## Security Design Principles

- Network isolation and segmentation.
- Defense in depth.
- Least privilege access.
- Private connectivity wherever possible.
- Controlled application and database access.
- Encryption and secure communication.
- Continuous monitoring and logging.
- Incident detection, containment, and recovery.

## Repository Structure

```
Secure-AWS-Network-Architecture/
│
├── README.md
│
├── 01_Project_Diagram/
│   └── AWS-Architecture.png
│
├── 02_Project_Documents/
│   ├── Week_01.md
│   ├── Week_02.md
│   ├── Week_03.md
│   └── Week_04.md
│
└── 03_Evidence/
    ├── Week_01/
    ├── Week_02/
    ├── Week_03/
    └── Week_04/
```

## Project Documentation

| Phase | Documentation |
|---|---|
| Week 1 | [VPC Core Architecture](02_Project_Documents/Week_01.md) |
| Week 2 | [Advanced Connectivity & Hybrid Networking](02_Project_Documents/Week_02.md) |
| Week 3 | [Edge Security & Content Delivery](02_Project_Documents/Week_03.md) |
| Week 4 | [Monitoring, Detection & Incident Response](02_Project_Documents/Week_04.md) |

Each phase includes implementation details, resource configurations, architecture decisions, testing results, screenshots, and encountered limitations.

## Implementation Notes

This repository presents the overall target architecture and project roadmap. Actual implementation results, account restrictions, and conceptual designs are documented separately within each project phase.

## Conclusion

This project demonstrates a comprehensive approach to AWS network architecture by combining secure infrastructure, private and hybrid connectivity, edge protection, network monitoring, and incident response within a unified cloud architecture.
