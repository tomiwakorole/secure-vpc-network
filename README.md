# secure-vpc-network
 AWS Secure VPC Network 
 Region: eu-north-1(Stockholm)

# Overview
This repository documents the secure VPC network architecture
designed and deployed on AWS in the eu-north-1 (Stockholm) region.
It covers the current state, target architecture, security design,
and step-by-step runbooks.

Components
  Component                       Details                           

| Internet Gateway    | Attached to VPC to aid public access|
| NAT Gateway         | 1 per AZ (private subnet outbound)  |
| Public Subnets      | 2 (Load Balancer, NAT Gateway)      |
| Private Subnets     | 2 (App servers, databases)          |
| Route Tables        | Separate for public and private     |
| S3 Gateway Endpoint | Enabled (free, private S3 access)   |
| VPC Flow Logs       | Enabled → CloudWatch Logs           |


## Security Design

### Security Groups (3-Tier)
| Tier          | SG Name      | Inbound                     | Outbound |
|---------------|--------------|-----------------------------|----------|
| Load Balancer | sg-public-lb | 443 from 0.0.0.0/0          | All      |
| Application   | sg-app       | 8080 from sg-public-lb only | All      |
| Database      | sg-db        | 5432 from sg-app only       | None     |

#Security Layers
1. Security Groups — stateful firewall per resource tier
2. Network ACLs — stateless firewall at subnet boundary
3. VPC Flow Logs — full traffic visibility and forensics
4. VPC Endpoints— private access to S3 and AWS services







