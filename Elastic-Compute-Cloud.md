## EC2 Basics

- Mainly consists in the capability of:
  - Renting virtual machines (EC2)
  - Storing data on virtual drivers (EBS)
  - Distributing load across machines (ELB)
  - Scaling the service using auto scaling groups (ASG)

## EC2 config options

- OS
  - linux
  - windows
  - mac

- CPU
- RAM
- Storage space
  - Network-attached (EBS & EFS)
  - Hardware (EC2 Instance Store)
- Network card
  - speed of the card, public IP address
- Firewall rules
  - security groups
- Bootstrap script
  - configured at first launch (EC2 user data)

## EC2 User Data
- Bootstrap using EC2 user data script
- Bootstrap - launching commands when a machine starts
- The script is only ran once at the instants first start
- Automate boot tasks such as
  - installing updates
  - Installing software
  - Downloading common files from the internet 
- EC2 user data scripts runs with the root user

## EC2 On Demand
- Pay for what you use
  - Linux or windows - billing per second, after the first minute
  - All others OS - billing per hour
- Highest cost no up front payment
- No long-term commitment
- Recommended for short-term. un-interrupted

## EC2 Reserved Instances
- You reserve a specific instance attribute
  - Instant type
  - Region
  - Tenancy
  - OS
-Reservation Period
  - 1 year (+ discount)
  - 3 Years (+++ discount)
- Payment options
  - No upfront (+)
  - Partial upfront (++)
  - All upfront (+++)
- Reserved Instance's scope - Regional or Zonal (reserved capacity in an AZ)
- Recommended for steady-state usage application (db)
- can buy & sell in the reserved instance marketplace
- convertible reserved instances
  - can change EC2 instant type, instance family, OS, scope and tenancy
  - less discount than reserved

## EC2 Service Plan
- Discount based on long-term usage (upto same as RI)
- Commit to a certain type of usage ($10/hour for 1 or 3 years)
- Usage beyond EC2 savings plan is billed at the on demand price
- Locked to a specific instance family & AWS region e.g. M5 in us-east-1
- Flexible across
  - Instance size (e.g. m5.xlarge, m5.2xlarge)
  - OS (e.g. Linux, Windows)
  - Tenacy (Host, Dedicated, Default)

## EC2 Spot Instances
- can get discount of up to 90% compared to on demand
- Instant that you can lose at any point of the time if your max price is less than the current spot price.
- The most cost-efficient instances in AWS
- For workloads that are resilient to failure
  - Batch jobs
  - Data analysis
  - Image processing
  - Any distributed workloads
  - workload with a flexible start and end time
- Not suitable for critical jobs or database

## EC2 Dedicated hosts
- A physical server with EC2 instance capacity fully dedicated to your use
- Allows you to address compliance requirements and use your existing server-bound software licences (per-socket, per-core, per-vm software licence)
- Purchasing options
  - on-demand - pay for second
  - reserved - 1 or 3 years
- The most expensive option
- For software that have complicated licensing model (BYOL -bring your own license)
- Or for companies that have strong regulatory or compliance needs

## EC2 Dedicated Instances
- Instances run on hardware that's dedicated to you
- May share hardware with other instances in same account
- No control over instance placement

## EC2 Capacity Reservations
- Reserve on-demand instances capacity in a specific AZ for any duration
- Always have access to EC2 capacity when needed
- No time commitments, no billing discounts
- Combine with regional reserved instances and saving plans to benefit from billing discounts 
- You're charged on demand rates whether you run instances or not 
- Suitable for short-term uninterrupted workloads that need to be in specific AZ

## Shared Responsibility Models for EC2
**AWS**
- Infrastructure
- Isolation on physical hosts
- Replacing faulty hardware
- Compliance Violations

**User**
- security group rules
- OS patches and updates
- Software and utilities installed on the EC2 Instance
- IAM rules assigned to EC2 & IAM user access management
- Data security on your instance

## EC2 Section-summary
- EC2 Instance- AMI (OS) + Instance Size (CPU + RAM) + Storage + Security Group + EC2 User Data
- Security Groups - Firewall attached to the EC2 instance
- EC2 User Data  - Script launched at the first start of an instance
- SSH - start a terminal into our EC2 instance (port 22)
- EC2 instance role - link to IAM roles
- Purchasing options - On-demand, spot, reserved (standard, convertible, scheduled), dedicated host, dedicated instances

## Security groups and classic ports
- Control traffic in/out of EC2 instances
- Security group only contain allow rules
- Security group rules can be reference by IP or by security group
- Security group acts as firewall on EC2 instances
- They regulate
  - Access to ports
  - Authorised IP ranges - IPv4 and IPv6
  - Inbound network
  - Outbound network
- Can be attached to multiple instances
- Locked down to a region/VPC combination
- Good to maintain one separate security group for SSH access
- If application is not accessible (time out) then its security group issue
- All inbound traffic is blocked by default
- All outbound traffic is authorized by default

## Classic Ports
- 22 = SSH (secure Shell) - log into a linux instance
- 21 = FTP (file transfer protocol) - upload files into a file share
- 22 = SFTP (secure file transfer protocol) - upload file using SSH
- 80 = HTTP
- 443 = HTTPS
- 3389 = RDP (Remote Desktop Protocol)

## SSH Summary Table
|           | SSH | PuTTY | EC2 Instance Connect |
|-----------|-----|-------|-----------------------|
| Mac       | ✔️  |       |           ✔️           |
| Linux     | ✔️  |       |           ✔️           |
| Windows <10 |    | ✔️  |         ✔️               |
| Windows >=10 | ✔️ | ✔️ |           ✔️             |

## EC2 Instances Purchasing Options
- On Demand Instances - short workload, predictable pricing, pay by second
- Reserved (1 & 3 Years)
  - long workloads
  - Convertible Reserved Instances - long workloads with flexible instances
- Sharing plan (1 & 3 Years) - committed to and amount of usage, long workloads
- Spot instances - short workloads, cheap, can lose instances (less reliable)
- Dedicated Hosts - book an entire server, control instance placement
- Dedicated Instances - no other customer will share your hardware
- Capacity Reservations - reserve capacity in a specific AZ for any duration 