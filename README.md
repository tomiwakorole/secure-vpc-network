# Designing and Implementing a Secure AWS VPC Network Architecture

## Project Overview

This project involved designing and implementing a secure network infrastructure using Amazon Virtual Private Cloud (VPC).

The objective was to understand how AWS networking components work together to provide controlled connectivity, subnet isolation and secure communication between cloud resources.

I created a custom VPC containing two public subnets and two private subnets distributed across two Availability Zones. I also configured Internet Gateway, NAT Gateway, route tables, Security Groups and Network Access Control Lists (NACLs).

## Project Objectives

- Understand how Amazon VPC provides isolated cloud networking.
- Design a network with public and private subnets.
- Understand subnet distribution across Availability Zones.
- Configure internet connectivity using an Internet Gateway.
- Enable outbound internet access for private subnets using a NAT Gateway.
- Configure route tables to control network traffic.
- Apply network security using Security Groups and NACLs.

## AWS Services and Technologies Used

| AWS Component | Purpose |
|---|---|
| Amazon VPC | Created an isolated virtual network |
| Public Subnets | Provided a network segment for internet-facing resources |
| Private Subnets | Isolated resources from direct internet access |
| Internet Gateway | Enabled internet connectivity for public resources |
| NAT Gateway | Enabled outbound internet access for private resources |
| Route Tables | Controlled traffic routing |
| Security Groups | Provided instance-level traffic filtering |
| Network ACLs | Provided subnet-level traffic filtering |

## Network Architecture

The VPC was designed with four subnets distributed across two Availability Zones.

**Network structure:**

- 1 VPC
- 2 Public Subnets
- 2 Private Subnets
- 1 Internet Gateway
- 1 NAT Gateway
- Public Route Table
- Private Route Tables
- Security Groups
- Network ACLs

### Architecture Flow

**Public Subnets:**

Internet → Internet Gateway → Public Route Table → Public Subnets

**Private Subnets:**

Private Resources → Private Route Table → NAT Gateway → Internet Gateway → Internet

The NAT Gateway provides outbound internet connectivity without allowing unsolicited internet connections directly into private resources.

## Implementation Steps

### 1. Creating the VPC
- Created a custom Amazon VPC.
- Configured the network address range (CIDR block).
- Prepared the network environment for subnet segmentation.

### 2. Creating Public and Private Subnets
- Created two public subnets.
- Created two private subnets.
- Distributed the subnets across two Availability Zones.
- Established logical separation between public-facing and private resources.

### 3. Configuring the Internet Gateway
- Created an Internet Gateway.
- Attached it to the VPC.
- Prepared the gateway to provide internet connectivity to resources in the public subnets.

### 4. Configuring the NAT Gateway
- Created a NAT Gateway in a public subnet.
- Associated an Elastic IP address with the NAT Gateway.
- Configured private network routing to use the NAT Gateway for outbound internet connectivity.

### 5. Configuring Route Tables
- Created and configured public and private route tables.
- Associated the public route table with the public subnets.
- Configured the public route to direct internet-bound traffic through the Internet Gateway.
- Configured private subnet routing to direct outbound internet traffic through the NAT Gateway.

### 6. Configuring Network Security
**Security Groups**
- Configured inbound and outbound traffic rules.
- Controlled traffic at the resource or network interface level.

**Network Access Control Lists (NACLs)**
- Configured subnet-level traffic filtering.
- Used network access rules to control permitted inbound and outbound traffic.

## Key Networking Concepts Learned

### Public vs Private Subnets
Understanding the difference between resources that require direct internet connectivity and resources that should remain isolated from direct public access.

### Internet Gateway
Learned how an Internet Gateway enables communication between a VPC and the internet.

### NAT Gateway
Understood how private resources can initiate outbound internet connections without being directly accessible from the internet.

### Route Tables
Learned how routing rules determine the destination of network traffic within a VPC.

### Security Groups vs NACLs
Understood the difference between stateful Security Groups and stateless Network ACLs, and how both contribute to network security.

## Challenges and Lessons Learned

- **Network segmentation:** Understanding how to divide a VPC into public and private network segments.
- **Routing configuration:** Learning how route tables determine the movement of network traffic.
- **Internet connectivity:** Understanding the different roles of Internet Gateways and NAT Gateways.
- **Network security:** Learning how Security Groups and NACLs work together to control traffic.
- **Availability Zones:** Understanding how distributing subnets across Availability Zones supports resilient network architecture.

## Skills Demonstrated

- Amazon VPC configuration
- AWS networking
- Subnet design and segmentation
- Internet Gateway configuration
- NAT Gateway configuration
- Route table management
- Security Groups
- Network ACLs
- Cloud network architecture

## Key Takeaway

This project strengthened my understanding of AWS networking and how secure cloud network environments are designed.

It provided hands-on experience with network segmentation, routing, internet connectivity and security controls, which are fundamental concepts in Cloud Engineering and DevOps.

---

**Project Category:** AWS Networking / Cloud Infrastructure  
**AWS Region:** Europe (Stockholm) – `eu-north-1`
