## Users & Groups
* global service
* root account created by default, shouldn't be used or shared
* users can be grouped 
* group cant contain other groups

## IAM Permissions
* users/groups can be assigned policies
* policies define the permissions
* least privilege principle

## IAM Policies Inheritance 
* inline - only attached to one user

## IAM Policies Structure
- consists of:
  - version, policy language version. (required)
  - id
  - statements

- statements consists of:
  - sId
  - effect (allow/deny)  (required)
  - principal - account/user/role to which this policy applies to  (required)
  - actions - list of actions required
  - resource - list of resources to which the action applies to  (required)
  - condition - conditions for when the policy is in effect

## IAM MFA
**Password Policy** 
- Policies:
  - minimum length
  - specific character types
  - password expiration
  - prevent password reuse

## Multi Factor Authentication
- protect root users and IAM users

**MFA devices options in AWS**
- virtual MFA device - support for multiple tokens on a single device
- universal 2nd factor (u2f) security key
- hardware key Fob MFA device
- hardware key fob MFA device for AWS GovCloud (us)

## AWS Access Keys, CLI and SDK
**Access**
- AWS management console
- AWS command line interface
- AWS software development kit

**AWS CLI**
- interact with AWS using command shell
- direct access to public API of AWS services

**AWS SDK**
- language specific APIs (se of libraries)
- Access AWS services programmatically

## IAM Roles for AWS Services
- assign permissions to AWS services with IAM roles
- common roles:
  - EC2 Instance roles
  - lambda function roles
  -  Roles for cloud formation

## IAM Security Tools
**IAM credentials report (account - travel)**
  - lists all users and the status of their credentials

**IAM Access Advisor (user - level)**
- shows service permissions and when the service were last accessed

## IAM Guidelines & Best Practices
- Root account for AWS account setup
- one user = one AWS user
- assign user to groups and assign permission to groups
- strong password policy
- multi factor authentication
- use roles for giving permissions to aws services
- access keys for cli/sdk
- audit permissions - IAM credentials report & IAM access advisor

## Shared Responsibility Model for IAM
**AWS**
- infrastructure (global network security)
- configuration and vulnerability analysis
- compliance validation

**Users**  
- users, groups, roles, policies management and monitoring
- key rotations
- analyse access patterns and review permissions

## IAM Summary
- users - mapped to a physical user, has a password for AWS console
- groups - contains users only
- policies - JSON document that outlines permissions for user or groups
- roles - for EC2 instances or AWS services
- security - MFA + password policy
- AWS CLI - manage AWS services using the command-line
- AWS SDK - manage your AWS services using a programming language
- Access keys - access AWS using the CLI or SDK
- Audit - IAM credentials report & IAM access advisor