
# Project 1: Cloud Security Monitoring 

***Purpose***: Hands-on project to prepare for AWS Security Specialty Certification. 


* Tasks completed through both the AWS CLI and Management console.
* **Environment**: PowerShell.

*Notes:*
- **Set up aws cli auto prompt:** $Env:AWS_CLI_AUTO_PROMPT="on-partial"


## Architecture Diagram 
<img width="771" height="421" alt="image" src="https://github.com/user-attachments/assets/84908f0d-1105-4d14-b5e9-006020cd77f5" />


***Components and Services Included***
- CloudTrail
- S3
- AWS KMS





## Phase 1: CloudTrail Configuration 

- Created S3 Bucket for CloudTrail logs to be stored:
  ```ps1
   aws s3api create-bucket `
     --bucket aws-secmon-logs `
     --region us-east-2
     --create-bucket-configuration LocationConstraint=us-east-2
  ```
  - ***IMPORTANT***: Set `Block public access` to true, Enable Versioning, Enable S3-SSE for temporary encryption
<img width="498" height="63" alt="image" src="https://github.com/user-attachments/assets/333ed7e2-db13-4881-a964-ffa6ad7a5ffc" />


- Created the CloudTrail trail: (enabled multi-region trail and log-file validation for cross region coverage and integrity validation of log files)
  ```ps1
  aws cloudtrail create-trail `
      --name aws-secmon-trail `
      --is-multi-region-trail `
      --enable-log-file-validation `
      --region us-east-2
  ```
  - Set the created bucket 'aws-secmon-logs' as the destination bucket while including the permissions needed for Cloudtrail to put objects in the bucket by using a `bucket policy`.

- Configuring CloudTrail Trail to capture both read and write management events:
  ```ps1
  aws cloudtrail put-event-selectors `
      --trail-name aws-secmon-trail `
      --event-selectors '[{"ReadWriteType":"All","IncludeManagementEvents":true}]' `
      --region us-east-2
  ```

## Phase 2: AWS KMS and S3 Data Protection

**Description**: We want to secure our bucket using centralized key management with AMS, specifically a customer managed key. We will be able to encrypt the CloudTrail log storage. Our encryption key will be managed by us rather than AWS as is the case if we use SS3-S3 (default) encryption. Only users who have the adequate KMS permissions will be able to decrypt and read any objects in our S3 Bucket which contains our Cloudtrail logs. 

- Set up environment variables:
  ```ps1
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
- Create a customer-managed KMS key:
  ```ps1
  aws kms create-key `
    --description "Encryption key for AWS Security Monitoring CloudTrail logs" `
    --key-usage ENCRYPT_DECRYPT `
    --origin AWS_KMS `
    --region us-east-2
  ```
  - Save key ID to environment variable:
  ```ps1
  aws kms describe-key `
      --describe-key
      --key-id <keyID>
      --query KeyMetdata.KeyId
      --output text
  ```
   - Created a key alias for our customer-managed KMS key:
   ```
   I did this through the management console.
   ```
   - Enabling automatic key rotation 
   ```ps1
   aws kms enable-key-rotation `
    --key-id $KmsKeyId `
    --region us-east-2
   ```
   <img width="227" height="27" alt="image" src="https://github.com/user-attachments/assets/40fffe38-37e7-494b-bbb0-d35acebb1765" />

- KMS Key Policies and Integrating CloudTrail:
  ```
  Purpose: Allow CloudTrail to encrypt the cloudtrail files it delivers to our s3 bucket. Will need to specify in the KMS key    policy.
  ```
  We generate the right permissions within the policy by specifying CloudTrail as a service principal and grant the neccessary permissions
  ```
  kms:GenerateDataKey*
  kms:DescribeKey
  kms:Decrypt
  kms:ReEncryptFrom
  ```
  POLP: Principal of Least Privileges Implementation  
  ```
  Restrict CloudTrail Encryption Permission
  1. aws:SourceArn: identifies only our ARN of our trail.
  2. kms:EncryptContext:aws:cloudtrail:arn  restrict to trails only in our account.
  ```

  Completed Policy:
  ```
  {
  "Version": "2012-10-17",
  "Id": "key-default-1",
  "Statement": [
    {
      "Sid": "Enable IAM User Permissions",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::<AccountARN>:root"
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
          "aws:SourceArn": "arn:aws:cloudtrail:us-east-2:<AccountARN>:trail/aws-secmon-trail"
        },
        "StringLike": {
          "kms:EncryptionContext:aws:cloudtrail:arn": "arn:aws:cloudtrail:*:<AccountARN>:trail/*"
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
          "aws:SourceArn": "arn:aws:cloudtrail:us-east-2:<AccountARN>:trail/aws-secmon-trail"
        }
      }
    },
    {
      "Sid": "AllowAccountDecryptCloudTrailLogs",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::<AccountARN>:root"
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
- Integrate KMS with CloudTrail and Verify:
  ```ps1
  # update cloudtrail to use our customer managed key instead of SSE-S3.
  aws cloudtrail update-trail `
      --name $Trailname `
      --kms-key-id $KmsKeyArn `
      --region $Region

  # Verify
  aws cloudtrail describe-trails `
      --trail-name-list $TrailName `
      --region $Region
  ```

  ## Phase 3: S3 Data Protection
  
  - Checking current configurations for our S3 Bucket and the CloudTrail trail.

  - Apply SSE-KMS Encryption using our customer-managed key
  ```
   I performed this through the management console by getting the key's ARN: arn:aws:kms:us-east-2:<ACCOUNT_ID>:key/<KEY_ID>
  ```
  - Verifying the configuration
  ```ps1
  aws s3api get-bucket-encryption `
    --bucket $BucketName `
    --region $Region
  ```
  - Ensure our bucket-policy has the right permissions allowed and denied
    <img width="650" height="96" alt="image" src="https://github.com/user-attachments/assets/f42de92c-3fa0-4219-b28d-eefc5cf74164" />
   
    

