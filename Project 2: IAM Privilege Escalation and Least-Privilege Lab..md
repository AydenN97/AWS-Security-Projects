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
- Name: 
