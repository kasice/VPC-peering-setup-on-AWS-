# VPC-peering-setup-on-AWS-
Just finished building out a VPC peering setup on AWS and  wanted to share what I learned
# AWS VPC Peering — Dev/Prod Network Isolation Demo

## Overview
Two isolated VPCs connected via VPC peering, simulating a 
dev-to-prod network architecture on AWS.

## Architecture
![diagram](architecture/vpc-peering-diagram.png)

| | Dev-VPC | Prod-VPC |
|---|---|---|
| CIDR | 10.10.0.0/16 | 10.20.0.0/16 |
| Subnet | 10.10.1.0/24 | 10.20.1.0/24 |
| Public IP | Yes | No |
| Internet Gateway | Yes | No |

## What This Demonstrates
- VPC peering between two isolated networks
- Subnet-level public/private separation
- Least-privilege security groups
- Route table configuration for peering traffic

## Steps to Replicate
1. Create Prod-VPC and Dev-VPC with above CIDRs
2. Create one subnet in each
3. Enable auto-assign public IPv4 on Dev subnet only
4. Create and attach IGW to Dev-VPC only
5. Initiate peering request from Dev-VPC, accept on Prod-VPC
6. Update BOTH route tables with peering routes
7. Configure security groups (see screenshots)
8. Launch one EC2 in each VPC
9. SSH to Dev, ping Prod private IP to verify

## ⚠️ Note
This is a demo/learning environment. For production workloads,
replace direct SSH with AWS Systems Manager Session Manager 
and restrict security group sources to specific CIDRs.

## Author
Cedric Kamgang  | www.linkedin.com/in/kamgang-simeu-672002381
