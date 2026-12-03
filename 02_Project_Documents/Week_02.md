
# Week 2 — Connectivity and Hybrid Networking

![Week 2 Architecture](../03_Evidence/Week_02/S1/Week2-Architecture.png)

## Overview

Building on the core infrastructure established in Week 1, this phase focuses on private connectivity, network segmentation, hybrid networking, and network traffic analysis.

The architecture illustrates implemented components, proposed connectivity solutions, account restrictions, and infrastructure preparation for Week 3.

## VPC Peering

A peering connection was established between the Hub VPC (`10.0.0.0/16`) and the Spoke VPC (`10.1.0.0/16`) to enable private communication between the two networks.

![VPC Peering](../03_Evidence/Week_02/S1/vpc-peering.png)

![Active Peering Connection](../03_Evidence/Week_02/S1/vpc-peering2.png)

Route-table entries were added in both VPCs to enable bidirectional communication.

| Route Table | Destination | Target |
|---|---|---|
| Hub Private App | 10.1.0.0/16 | VPC Peering |
| Spoke Private | 10.0.0.0/16 | VPC Peering |

![Hub Route Table](../03_Evidence/Week_02/S1/hub-rt.png)

![Spoke Route Table](../03_Evidence/Week_02/S1/spoke-rt.png)

Security Group rules were updated to permit ICMP traffic between the two networks. Following troubleshooting of the initial connectivity issue, bidirectional communication was successfully verified using the private IP addresses of the EC2 instances.

[View VPC Peering Evidence](../03_Evidence/Week_02/S1)

## VPC Endpoints

VPC Endpoints were configured to provide private access to AWS services without relying on the public internet.

The implementation included:

- An S3 Gateway Endpoint associated with the Hub private application route table.
- Interface Endpoints for Systems Manager (SSM), SSM Messages, and EC2 Messages.
- Private DNS enabled for the interface endpoints.
- An endpoint Security Group allowing HTTPS traffic on TCP port 443 from the Hub VPC CIDR.

Systems Manager connectivity was successfully verified through Session Manager.

![SSM Connectivity Test](../03_Evidence/Week_02/S2/SSMConnectivityTest.png)

## AWS PrivateLink

AWS PrivateLink was explored as a service-level connectivity solution that allows consumers to access specific services without establishing full network connectivity between VPCs.

The proposed architecture included an internal Network Load Balancer in the Hub VPC, an endpoint service, and a consumer interface endpoint in the Spoke VPC.

However, Network Load Balancer creation was blocked by an AWS account restriction. Consequently, the endpoint service and consumer endpoint could not be deployed.

![Load Balancer Restriction](../03_Evidence/Week_02/S2/loadbalancer.png)

## Route 53 and S3 Preparation

A Route 53 Private Hosted Zone (`proj2.internal`) was created and associated with the Hub VPC to support private DNS resolution.

![Route 53 Private Hosted Zone](../03_Evidence/Week_02/S2/Route%2053%20hosted%20zone.png)

An S3 bucket was prepared for static content with public access blocked and server-side encryption enabled.

This preparation supports the CloudFront Origin Access Control (OAC) integration planned for Week 3.

![S3 Bucket Preparation](../03_Evidence/Week_02/S2/OAC-ready%20policy-bucket.png)

## Client VPN

AWS Client VPN was explored to provide secure remote access to private AWS resources.

Certificates were generated using Easy-RSA and imported into AWS Certificate Manager (ACM) as preparation for certificate-based authentication.

![Certificate Preparation](../03_Evidence/Week_02/S3/certificates.png)

![Certificate Import](../03_Evidence/Week_02/S3/importCertificate.png)

Client VPN endpoint creation was blocked by an explicit Service Control Policy (SCP) restriction. Therefore, a VPN tunnel could not be established or tested.

![Client VPN Attempt](../03_Evidence/Week_02/S3/vpn.png)

## Network Segmentation

Network segmentation was implemented using routing and Security Group rules to control communication between the Hub and Spoke VPCs.

ICMP traffic was permitted for connectivity testing, while direct HTTP access to the Hub application instance remained restricted. HTTP access to the application was limited to traffic originating from the Application Load Balancer Security Group.

| Connectivity Test | Result |
|---|---|
| Spoke-to-Hub ICMP | Successful |
| Spoke-to-Hub HTTP (TCP 80) | Blocked |

![Allowed ICMP Traffic](../03_Evidence/Week_02/S3/Segmentation%20Testing%20allowed.png)

![Restricted HTTP Traffic](../03_Evidence/Week_02/S3/segmentation%20testing.png)

The results demonstrate that private network connectivity does not automatically grant unrestricted application access.

## Transit Gateway

AWS Transit Gateway was explored as a centralized connectivity solution for scalable hub-and-spoke architectures.

The proposed design included Hub and Spoke VPC attachments, centralized routing, and route-table segmentation.

Transit Gateway creation was attempted but blocked by an explicit SCP restriction. Therefore, the gateway, attachments, and associated route tables could not be deployed.

![Transit Gateway Restriction](../03_Evidence/Week_02/S4/TGW.png)

## Site-to-Site VPN

AWS Site-to-Site VPN was explored to extend the AWS network architecture to a simulated on-premises environment through encrypted connectivity.

Following the Transit Gateway restriction, a Virtual Private Gateway was considered as an alternative VPN architecture.

Virtual Private Gateway creation was also blocked by an explicit SCP restriction. No VPN connection or operational tunnel was established.

![Virtual Private Gateway Restriction](../03_Evidence/Week_02/S4/S4-VGW-SCP-Denied.png)

## AWS Direct Connect

Direct Connect was covered as a conceptual hybrid connectivity solution.

Unlike Site-to-Site VPN, which uses encrypted tunnels over the internet, Direct Connect provides dedicated network connectivity between an external environment and AWS.

Direct Connect was not deployed as part of the lab implementation.

## Connectivity Services Comparison

| Feature | VPC Peering | Transit Gateway | PrivateLink |
|---|---|---|---|
| Connectivity | VPC-to-VPC | Centralized network connectivity | Service-level access |
| Routing | Direct | Centralized | Endpoint-based |
| Transitive Routing | Not supported | Supported | Not applicable |
| Best Use Case | Small network architectures | Multiple VPCs and hybrid networks | Private service exposure |
| Implementation Status | Verified | Restricted | Restricted |

## VPC Flow Logs and Amazon Athena

VPC Flow Logs were used to capture network traffic metadata and deliver the records to Amazon S3 for analysis.

![VPC Flow Logs](../03_Evidence/Week_02/S5/flowlogs1.png)

![Flow Logs in S3](../03_Evidence/Week_02/S5/AwsLogsBucketObjects.png)

An external table was created in Amazon Athena to query the stored flow logs using SQL.

![Athena External Table](../03_Evidence/Week_02/S5/AthenaQueryTable.png)

## Traffic Analysis

The analysis focused on accepted and rejected traffic, communication between the Hub and Spoke instances, and verification of network segmentation.

### Accepted and Rejected Traffic

The analyzed dataset contained:

| Action | Flow Log Records |
|---|---:|
| ACCEPT | 17,791 |
| REJECT | 19,711 |
| Total | 37,502 |

These results represent the analyzed flow log records for November 21, 2026, rather than the entire project duration.

![Accepted and Rejected Traffic](../03_Evidence/Week_02/S5/S5-Athena-Accept-Reject.png)

### Routing and Segmentation Validation

Athena queries confirmed accepted ICMP traffic between the Hub and Spoke instances and rejected TCP traffic from the Spoke instance to the Hub.

![Routing and Segmentation Evidence](../03_Evidence/Week_02/S5/S5-Routing-Segmentation-Evidence.png)

### HTTP Traffic Rejection

Additional analysis confirmed that TCP traffic originating from the Spoke instance (`10.1.1.232`) and targeting the Hub application instance (`10.0.11.228`) on port 80 was rejected.

![HTTP Port 80 Rejected](../03_Evidence/Week_02/S5/S5-HTTP-Port80-Rejected.png)

These findings support the connectivity and network segmentation test results.

## Implementation Summary

| Component | Status |
|---|---|
| VPC Peering | Implemented and verified |
| S3 Gateway Endpoint | Implemented |
| SSM Interface Endpoints | Implemented |
| AWS PrivateLink | Blocked by account restriction |
| Route 53 Private Hosted Zone | Implemented |
| S3 Preparation | Completed |
| Client VPN | Blocked by SCP |
| Network Segmentation | Implemented and verified |
| Transit Gateway | Blocked by SCP |
| Site-to-Site VPN | Not deployed due to gateway restrictions |
| Direct Connect | Conceptual |
| VPC Flow Logs | Implemented |
| Amazon Athena | Implemented and verified |

## Conclusion

Week 2 successfully established private connectivity between the Hub and Spoke VPCs, enabled private access to AWS services, and validated network segmentation through connectivity tests and traffic analysis.

Advanced connectivity services were explored and documented, with deployment limitations identified where AWS account restrictions prevented implementation.

The resulting infrastructure provides a foundation for the edge networking and security configurations planned for Week 3.

## Evidence

[View All Week 2 Implementation Evidence](../03_Evidence/Week_02)


