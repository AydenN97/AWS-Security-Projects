# Project 2: AWS IAM Identity and Least-Privilege Access Management

<badge>IN PROGRESS</badge>

## Project Objective

Develop a practical understanding of how AWS identity and access management works, how excessive permissions introduce security risks, and how to implement the Principle of Least Privilege (PoLP).

The project focuses on creating and managing distinct AWS identities, assigning permissions based on operational requirements, and validating access through AWS security tools.

### Services and Tools

| Service / Tool | Purpose |
|---|---|
| AWS IAM | Create identities, roles, and custom permission policies. |
| AWS STS | Issue temporary security credentials when identities assume roles. |
| IAM Access Analyzer | Identify unintended access and review policy security. |
| IAM Policy Simulator | Evaluate whether identities have permission to perform specific AWS actions. |
| AWS CloudTrail | Audit identity activity and API requests. |

### Reference

[The Rise of the Machine Users – Radify](https://radify.io/blog/rise-of-the-machine-users/)

---

## Task 1: Create Two AWS Identities with Different Roles and Permissions

**Objective:** Demonstrate how different AWS identities can be assigned distinct permissions according to their responsibilities.

The first identity will represent a machine user responsible for automated EC2 provisioning. Its permissions will be restricted to the EC2 operations required by the provisioning workflow.

### Identity 1: Machine User – EC2 Provisioning

**Purpose:** Create a dedicated identity for automated EC2 provisioning while avoiding unnecessary administrative privileges.

#### Identity Requirements

- No AWS Management Console access or login password.
- Used exclusively for automated provisioning tasks.
- No administrative privileges.
- Restricted to approved EC2 provisioning and management operations.
- Uses existing networking infrastructure, including VPCs, subnets, security groups, and network ACLs.
- Runs from an external local machine and obtains access through a trusted identity assuming an IAM role.

**Security approach:** Rather than granting broad AWS permissions, the provisioning identity will receive a custom IAM policy containing only the permissions required for its operational responsibilities.

### 1.1 Create a Custom IAM Policy

**Policy name:** `EC2ProvisionerCustomPolicy`

The policy is designed to authorize the machine identity to:

- Launch EC2 instances.
- Inspect EC2 resources and existing infrastructure.
- Start and stop managed EC2 instances.
- Terminate EC2 instances when required.
- Assign an approved IAM instance role when necessary.
- Create EC2 key pairs if required by the provisioning workflow.

The following broad AWS-managed policies will not be used:

- `AmazonEC2FullAccess`
- `PowerUserAccess`
- `AdministratorAccess`

These policies provide broader permissions than the provisioning workflow requires and would violate the project's least-privilege objective.

### 1.2 Required EC2 Permissions

| IAM Permission | Purpose |
|---|---|
| `ec2:RunInstances` | Launch EC2 instances. |
| `ec2:DescribeInstances` | Inspect existing EC2 instances. |
| `ec2:DescribeImages` | Identify available and approved AMIs. |
| `ec2:DescribeInstanceTypes` | Inspect available EC2 instance types. |
| `ec2:DescribeSubnets` | Identify available subnets. |
| `ec2:DescribeSecurityGroups` | Inspect security group configurations. |
| `ec2:DescribeVpcs` | Inspect VPC configurations. |
| `ec2:DescribeVolumes` | Inspect EBS volumes. |
| `ec2:DescribeKeyPairs` | Inspect available EC2 key pairs. |
| `ec2:CreateTags` | Apply required tags to provisioned resources. |
| `ec2:StartInstances` | Start stopped EC2 instances. |
| `ec2:StopInstances` | Stop running EC2 instances. |
| `ec2:TerminateInstances` | Terminate EC2 instances when authorized. |

### 1.3 Conditional Permissions

The following permissions are optional and should only be included when the provisioning workflow requires them.

| IAM Permission | Purpose | Security Consideration |
|---|---|---|
| `iam:PassRole` | Assign an approved IAM instance role to an EC2 instance. | Restrict to specific role ARNs and EC2 as the receiving service. |
| `ec2:CreateKeyPair` | Create EC2 key pairs when required. | Restrict unnecessary key creation and protect private key material. |

**Important:** `iam:PassRole` is particularly sensitive. An overly permissive configuration could allow the provisioning identity to assign a more privileged IAM role to an EC2 instance, potentially enabling privilege escalation.

### 1.4 Custom IAM Policy – JSON

The following is the initial policy implementation for the EC2 provisioning identity.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DescribeEC2Resources",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeImages",
        "ec2:DescribeInstanceTypes",
        "ec2:DescribeSubnets",
        "ec2:DescribeSecurityGroups",
        "ec2:DescribeVpcs",
        "ec2:DescribeVolumes",
        "ec2:DescribeKeyPairs"
      ],
      "Resource": "*"
    },
    {
      "Sid": "LaunchApprovedEC2Instances",
      "Effect": "Allow",
      "Action": "ec2:RunInstances",
      "Resource": [
        "arn:aws:ec2:us-east-2:ACCOUNT_ID:instance/*",
        "arn:aws:ec2:us-east-2:ACCOUNT_ID:volume/*",
        "arn:aws:ec2:us-east-2:ACCOUNT_ID:network-interface/*",
        "arn:aws:ec2:us-east-2:ACCOUNT_ID:subnet/SUBNET_ID",
        "arn:aws:ec2:us-east-2:ACCOUNT_ID:security-group/SECURITY_GROUP_ID",
        "arn:aws:ec2:us-east-2::image/AMI_ID",
        "arn:
```

### Identity 2: Regular IAM User - over permissive privileges 

**Purpose:** Create an IAM User with excessive permissions that can be used to test and practice in Access Analyzer and also creating custom policies.
