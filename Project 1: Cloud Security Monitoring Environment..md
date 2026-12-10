
# Project 1: Cloud Security Monitoring 

* Tasks completed through both the AWS CLI and Management console.
* **Environment**: PowerShell.


## Architecture Diagram 
<img width="771" height="421" alt="image" src="https://github.com/user-attachments/assets/84908f0d-1105-4d14-b5e9-006020cd77f5" />


***Components and Services Included***
- CloudTrail
- S3






## Phase 1

- Create S3 Bucket for CloudTrail logs to be stored
  ```ps1
   aws s3api create-bucket `
     --bucket aws-secmon-logs `
     --region us-east-2
     --create-bucket-configuration LocationConstraint=us-east-2
  ```
  - ***IMPORTANT***: Set `Block public access` to true, Enable Versioning, Enable S3-SSE for temporary encryption
<img width="498" height="63" alt="image" src="https://github.com/user-attachments/assets/333ed7e2-db13-4881-a964-ffa6ad7a5ffc" />


- Create the CloudTrail trail (enabled multi-region trail and log-file validation for cross region coverage and integrity validation of log files)
  ```ps1
  aws cloudtrail create-trail `
      --name aws-secmon-trail `
      --is-multi-region-trail `
      --enable-log-file-validation `
      --region us-east-2
  ```
  - Set the created bucket 'aws-secmon-logs' as the destination bucket while including the permissions needed for Cloudtrail to put objects in the bucket by using a `bucket policy`.

