# Project 1: AWS Cloud Security Monitoring Environment

<badge>IN PROGRESS</badge>


## Project Overview

**Purpose:** Develop a hands-on AWS cloud security monitoring environment to strengthen practical cloud security skills and prepare for the AWS Certified Security – Specialty certification.

**Environment:** AWS Management Console, AWS CLI, and PowerShell  
**AWS Region:** `us-east-2`

### Project Objectives

- Centralize AWS management-event logging using AWS CloudTrail.
- Securely store audit logs in Amazon S3.
- Implement centralized encryption and key management using AWS Key Management Service (KMS).
- Enforce least-privilege access through resource-specific policies.
- Protect audit logs against accidental or unauthorized deletion using S3 Versioning and Object Lock.
- Validate encryption, access controls, and log-retention configurations through AWS CLI testing.

### Architecture

![AWS Cloud Security Monitoring Architecture](https://github.com/user-attachments/assets/84908f0d-1105-4d14-b5e9-006020cd77f5)

### Core AWS Services

| Service | Purpose |
|---|---|
| AWS CloudTrail | Records AWS account activity and management events. |
| Amazon S3 | Provides centralized storage for CloudTrail audit logs. |
| AWS KMS | Manages customer-controlled encryption keys for log protection. |

---

## Phase 1: CloudTrail Configuration

### 1.1 Create the S3 Logging Bucket

Created an Amazon S3 bucket to serve as the centralized storage destination for CloudTrail log files.

```powershell
aws s3api create-bucket `
    --bucket aws-secmon-logs `
    --region us-east-2 `
    --create-bucket-configuration LocationConstraint=us-east-2
```

**S3 security configurations:**

- Enabled S3 Block Public Access to prevent public exposure of audit logs.
- Enabled bucket versioning to preserve object versions.
- Configured temporary SSE-S3 encryption before integrating the customer-managed KMS key.

![S3 Bucket Configuration](https://github.com/user-attachments/assets/333ed7e2-db13-4881-a964-ffa6ad7a5ffc)

### 1.2 Create the CloudTrail Trail

Created a CloudTrail trail named `aws-secmon-trail`.

```powershell
aws cloudtrail create-trail `
    --name aws-secmon-trail `
    --s3-bucket-name aws-secmon-logs `
    --is-multi-region-trail `
    --enable-log-file-validation `
    --region us-east-2
```

**Security configurations:**

- **Multi-region trail:** Captures supported management events across AWS Regions rather than limiting visibility to a single Region.
- **Log file validation:** Enables integrity validation of delivered CloudTrail log files.
- **S3 integration:** Configured the destination bucket policy to allow CloudTrail to deliver log files.

### 1.3 Configure Management Event Logging

Configured CloudTrail to capture both read and write management events.

```powershell
aws cloudtrail put-event-selectors `
    --trail-name aws-secmon-trail `
    --event-selectors '[{"ReadWriteType":"All","IncludeManagementEvents":true}]' `
    --region us-east-2
```

This configuration provides visibility into management-plane activity, including actions that modify AWS resources and actions that inspect account configurations.

---

## Phase 2: AWS KMS and S3 Data Protection

### 2.1 Configure Environment Variables

Defined reusable PowerShell variables to simplify subsequent AWS CLI operations.

```powershell
$Region = "us-east-2"

$AccountID = aws sts get-caller-identity `
    --query Account `
    --output text

$TrailName = "aws-secmon-trail"

$BucketName = "aws-secmon-logs-$AccountID-us-east-2"

$KmsAlias = "alias/aws-secmon-key"

$AccountID
$BucketName
$TrailName
```

### 2.2 Create a Customer-Managed KMS Key

Created a customer-managed KMS key to provide centralized control over encryption and decryption operations for CloudTrail log storage.

```powershell
aws kms create-key `
    --description "Encryption key for AWS Security Monitoring CloudTrail logs" `
    --key-usage ENCRYPT_DECRYPT `
    --origin AWS_KMS `
    --region $Region
```

Retrieved the key metadata:

```powershell
$KmsKeyId = aws kms describe-key `
    --key-id <KEY_ID> `
    --region $Region `
    --query 'KeyMetadata.KeyId' `
    --output text
```

Created the key alias through the AWS Management Console:

```text
alias/aws-secmon-key
```

### 2.3 Enable Automatic Key Rotation

Enabled automatic annual rotation of the customer-managed KMS key.

```powershell
aws kms enable-key-rotation `
    --key-id $KmsKeyId `
    --region $Region
```

Automatic key rotation helps reduce the risks associated with long-term use of the same cryptographic key material.

![KMS Automatic Key Rotation](https://github.com/user-attachments/assets/40fffe38-37e7-494b-bbb0-d35acebb1765)

### 2.4 Configure the KMS Key Policy for CloudTrail

Updated the KMS key policy to authorize CloudTrail to use the customer-managed key when encrypting delivered log files.

**CloudTrail permissions:**

| KMS permission | Purpose |
|---|---|
| `kms:GenerateDataKey*` | Allows CloudTrail to generate data keys for log encryption. |
| `kms:DescribeKey` | Allows CloudTrail to retrieve key metadata. |
| `kms:Decrypt` | Supports authorized decryption operations. |
| `kms:ReEncryptFrom` | Supports the specified re-encryption operation. |

**Least-privilege considerations:**

The key policy uses conditions to restrict CloudTrail's access:

1. `aws:SourceArn` — Restricts the service request to the designated CloudTrail trail.
2. `kms:EncryptionContext:aws:cloudtrail:arn` — Restricts the encryption context to the intended CloudTrail trail ARN.

#### KMS Key Policy

The following is the implemented policy structure. Replace the account and key-related placeholders with the appropriate values.

```json
{
  "Version": "2012-10-17",
  "Id": "key-default-1",
  "Statement": [
    {
      "Sid": "Enable IAM User Permissions",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::<ACCOUNT_ID>:root"
      },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "AllowCloudTrailEncryptLogs",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudtrail.amazonaws.com"
      },
      "Action": "kms:GenerateDataKey*",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:SourceArn": "arn:aws:cloudtrail:us-east-2:<ACCOUNT_ID>:trail/aws-secmon-trail"
        },
        "StringLike": {
          "kms:EncryptionContext:aws:cloudtrail:arn": "arn:aws:cloudtrail:*:<ACCOUNT_ID>:trail/*"
        }
      }
    },
    {
      "Sid": "AllowCloudTrailDescribeKey",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudtrail.amazonaws.com"
      },
      "Action": "kms:DescribeKey",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:SourceArn": "arn:aws:cloudtrail:us-east-2:<ACCOUNT_ID>:trail/aws-secmon-trail"
        }
      }
    },
    {
      "Sid": "AllowAccountDecryptCloudTrailLogs",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::<ACCOUNT_ID>:root"
      },
      "Action": [
        "kms:Decrypt",
        "kms:ReEncryptFrom"
      ],
      "Resource": "*",
      "Condition": {
        "Null": {
          "kms:EncryptionContext:aws:cloudtrail:arn": "false"
        }
      }
    }
  ]
}
```

### 2.5 Integrate KMS with CloudTrail

Updated the CloudTrail trail to use the customer-managed KMS key.

```powershell
$KmsKeyArn = aws kms describe-key `
    --key-id $KmsKeyId `
    --region $Region `
    --query 'KeyMetadata.Arn' `
    --output text

aws cloudtrail update-trail `
    --name $TrailName `
    --kms-key-id $KmsKeyArn `
    --region $Region
```

Verified the trail configuration:

```powershell
aws cloudtrail describe-trails `
    --trail-name-list $TrailName `
    --region $Region
```

This integrates customer-managed encryption into the CloudTrail logging pipeline.

---

## Phase 3: S3 Data Protection and Retention

### 3.1 Configure SSE-KMS Bucket Encryption

Configured the S3 logging bucket to use server-side encryption with AWS KMS (SSE-KMS), replacing the temporary SSE-S3 configuration.

Used the customer-managed key ARN:

```text
arn:aws:kms:us-east-2:<ACCOUNT_ID>:key/<KEY_ID>
```

The encryption configuration was applied through the AWS Management Console.

Verified the bucket's default encryption configuration:

```powershell
aws s3api get-bucket-encryption `
    --bucket $BucketName `
    --region $Region
```

### 3.2 Review S3 Bucket Policy Restrictions

Reviewed the S3 bucket policy to ensure that CloudTrail had the required permissions to deliver log files while enforcing encryption requirements.

The policy was designed around the following security controls:

- Preserve the permissions required for CloudTrail log delivery.
- Deny uploads that do not use the required encryption configuration.
- Restrict encryption to the designated customer-managed KMS key.
- Prevent unauthorized access to stored audit logs.

**Security objective:** Ensure that CloudTrail log objects are stored using the intended encryption configuration rather than relying solely on the bucket's default encryption behavior.

### 3.3 Verify S3 Versioning

Verified that versioning was enabled on the logging bucket.

```powershell
aws s3api get-bucket-versioning `
    --bucket $BucketName `
    --region $Region
```

Versioning preserves previous object versions, providing an additional layer of protection against accidental deletion or overwriting.

### 3.4 Enable S3 Object Lock

Configured S3 Object Lock with a default 30-day Governance-mode retention period.

```powershell
aws s3api put-object-lock-configuration `
    --bucket $BucketName `
    --object-lock-configuration 'ObjectLockEnabled=Enabled,Rule={DefaultRetention={Mode=GOVERNANCE,Days=30}}' `
    --region $Region
```

**Retention configuration:**

| Setting | Configuration |
|---|---|
| Object Lock | Enabled |
| Retention mode | Governance |
| Default retention | 30 days |

Governance mode prevents ordinary deletion or modification of protected object versions during the retention period. Authorized principals with the appropriate bypass permissions can override Governance retention.

Verified the Object Lock configuration:

```powershell
aws s3api get-object-lock-configuration `
    --bucket $BucketName `
    --region $Region
```

### 3.5 Validate Object Lock Retention

Created a test file to validate that newly uploaded objects inherited the default retention configuration.

```powershell
"Testing S3 Object Lock Governance Retention" |
    Set-Content .\object-lock-test.txt
```

Uploaded the test object:

```powershell
aws s3api put-object `
    --bucket $BucketName `
    --key validation/object-lock-test.txt `
    --body .\object-lock-test.txt `
    --region $Region
```

Retrieved the object's version ID:

```powershell
$TestVersionId = aws s3api head-object `
    --bucket $BucketName `
    --key validation/object-lock-test.txt `
    --region $Region `
    --query VersionId `
    --output text

Write-Host "Test Version ID: $TestVersionId"
```

Inspected the object's retention metadata:

```powershell
aws s3api get-object-retention `
    --bucket $BucketName `
    --key validation/object-lock-test.txt `
    --version-id $TestVersionId `
    --region $Region
```

**Expected result:**

- Retention mode: `GOVERNANCE`
- Retain-until date: Approximately 30 days after the object was uploaded.

![Object Lock Retention Metadata](https://github.com/user-attachments/assets/6c682480-dedf-4f4d-b974-5f5b6ee240c9)

### 3.6 Test Governance Retention Enforcement

Attempted to delete the specific object version while its Governance retention period was active.

```powershell
aws s3api delete-object `
    --bucket $BucketName `
    --key validation/object-lock-test.txt `
    --version-id $TestVersionId `
    --region $Region
```

**Expected result:** The deletion request is denied because the object version is protected by Governance-mode retention and the request does not include the required bypass authorization.

![Object Lock Deletion Denied](https://github.com/user-attachments/assets/c5e1642c-021a-4c77-9a83-a881cf606362)

### 3.7 Remove the Test Object

After validating retention enforcement, removed the test object using the Governance retention bypass option.

```powershell
aws s3api delete-object `
    --bucket $BucketName `
    --key validation/object-lock-test.txt `
    --version-id $TestVersionId `
    --bypass-governance-retention `
    --region $Region
```

This operation requires the appropriate S3 permissions, including `s3:BypassGovernanceRetention`.


### 3.8 Strengthen S3 audit-log access controls

We will create a policy for our S3 Bucket that will prevent an administrator from changing the bucket policy or bucket settings. 

The following APIs will need to be restricted:
| API Action | Security Objective |
|---|---|
| s3:DeleteObject | Restrict Deletion Markers |
| s3:DeleteObjectVersion | Restrict permenanent Deletion version |
| s3:PutBucketPolicy | Prevent unauthorized bucket policy changes |
| s3:PutBucketObjectLockConfiguration | Prevent changes to object lock configuration |
| s3:PutObjectRetention | Restrict changes to object retention |
| s3:ByPassGovernanceRetention | Restrict Retention Bypass |

My policy should restrict all principals but mine that I used for projects from performing the actions listed above.




