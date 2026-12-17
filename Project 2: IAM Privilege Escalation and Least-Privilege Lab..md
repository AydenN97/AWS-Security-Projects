**IN PROGRESS**

# Objective:
Understand how AWS permissions work, how excessive privileges create security risks, and how to implement least privilege.

<img width="587" height="587" alt="image" src="https://github.com/user-attachments/assets/5b02063d-db0e-4738-b91c-b916ece9bc53" />


## Services and Tools:
- AWS IAM
- AWS STS
- IAM Access Analyzer
- IAM Policy Simulator
- AWS CloudTrail 



### Task 1: Creating three different identities with different roles and permissions

Sources: [https://radify.io/blog/rise-of-the-machine-users/]

***Identity 1: A Machine User***

Purpose:
 - Gain experience in creating a custom policy and attaching to a role.
 
Details
 - The Machine User has no access to the AWS console and should not a login password
 - The Machine User will function as an account used to perform automation tasks
 - Will not have administrative privileges
 - In our case, our machine user will be responsible provisioning EC2 Nodes and will run on a local machine and will be assumed by a trusted identity

Creating the Custom Policy
- Name: *EC2ProvisionerCustomPolicy*
- No Access to AWS Management Console
- Attach the necessary permissions needed for the machine user to provision EC2 machines (NO AmazonEC2FullAccess, PowerUserAccess, AdministratorAccess: Does not follow the least priviledge principle)
- Permissions need to allow the machine user to launch EC2 Instances, inspect, start and stop them, terminate. Will use existing networking resources (VPCs, Subnets, SG, NACls)

Permissions Attached:
| Permissions | Purpose |
| --- | --- |
| `ec2:RunInstances` | Launch EC2 instances |
| `ec2:DescribeInstances` | Inspect existing EC2 instances |
| `ec2:DescribeImages` | Identify available and approved AMIs |
| `ec2:DescribeInstanceTypes` | Inspect available instance types |
| `ec2:DescribeSubnets` | Identify available subnets |
| `ec2:DescribeSecurityGroups` | Inspect security group configurations |
| `ec2:DescribeVpcs` | Inspect VPC configurations |
| `ec2:DescribeVolumes` | Inspect EBS volumes |
| `ec2:CreateTags` | Apply tags to instances and associated resources |
| `ec2:StartInstances` | Start stopped EC2 instances |
| `ec2:StopInstances` | Stop running EC2 instances |
| `ec2:TerminateInstances` | Terminate EC2 instances, if required |
| `iam:PassRole` | Assign an approved IAM instance role to an EC2 instance |
| `ec2:CreateKeyPair` | Create EC2 key pairs, if required |

Conditional Permissions possible needed
- iam:PassRole
- ec2:CreateKeyPair

Full Policy In JSON:
```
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
        "arn:aws:ec2:us-east-2:ACCOUNT_ID:key-pair/KEY_PAIR_NAME"
      ]
    },
    {
      "Sid": "RequireProvisioningTagsAtLaunch",
      "Effect": "Allow",
      "Action": "ec2:CreateTags",
      "Resource": [
        "arn:aws:ec2:us-east-2:ACCOUNT_ID:instance/*",
        "arn:aws:ec2:us-east-2:ACCOUNT_ID:volume/*"
      ],
      "Condition": {
        "StringEquals": {
          "ec2:CreateAction": "RunInstances",
          "aws:RequestTag/ManagedBy": "EC2Provisioner"
        }
      }
    },
    {
      "Sid": "StartStopManagedInstances",
      "Effect": "Allow",
      "Action": [
        "ec2:StartInstances",
        "ec2:StopInstances"
      ],
      "Resource": "arn:aws:ec2:us-east-2:ACCOUNT_ID:instance/*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/ManagedBy": "EC2Provisioner"
        }
      }
    }
  ]
}
```
Create a role:
- Name: *EC2ProvsionerRole*
- Attach the custom policy: *EC2ProvisionerCustomPolicy*

Trusted identities will now assume this role and be granted temp credentials (out of scope)




