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
 
Details
 - The Machine User has no access to the AWS console and should not a login password
 - The Machine User will function as an account used to perform automation tasks
 - Will not have administrative privileges
 - In our case, our machine user will be responsible provisioning EC2 Nodes

Creating the Identity
- Name: *MachineUserEc2Node*
- No Access to AWS Management Console
- Attach the necessary permissions needed for the machine user to provision EC2 machines (NO AmazonEC2FullAccess, PowerUserAccess, AdministratorAccess: Does not follow the least priviledge principle)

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
