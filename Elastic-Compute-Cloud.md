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

