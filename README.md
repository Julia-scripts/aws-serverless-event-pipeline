![CloudWatch Logs](./logs.png)
# Serverless S3-to-Lambda Event Pipeline
## Overview
This project implements a fully automated, event-driven architecture on AWS. Using Infrastructure as Code (IaC) via CloudFormation, I deployed a system where file uploads to an Amazon S3 bucket instantly trigger an AWS Lambda function for real-time processing.

## Architecture
The system follows a decoupled, serverless pattern:

Storage: Amazon S3 acts as the entry point for raw data.

Compute: AWS Lambda (Node.js) executes logic only when triggered.

Logging: Amazon CloudWatch captures execution details and success messages.

Security: IAM Roles and Policies follow the principle of least privilege.

## The Problem & Solution
The Problem: Traditional servers often sit idle waiting for files, wasting money, or they struggle to scale when thousands of files arrive at once.
The Solution: This serverless approach ensures zero cost when idle and near-instant scaling to handle spikes in traffic without manual intervention.

## Key Technical Challenges & Solutions
During development, I navigated several  obstacles:

The "Permission Handshake": I initially encountered a common issue where S3 lacked permission to invoke the Lambda. I resolved this by explicitly defining an AWS::Lambda::Permission resource in the CloudFormation template.

CLI Parsing & Debugging: Faced JSON parsing errors while configuring bucket notifications via the terminal. I pivoted to a hybrid approach, using the AWS Console to verify the logic before refining the YAML blueprint for final deployment.

Runtime Compatibility: Managed Node.js versioning within the Lambda environment to ensure stability and modern syntax support.

## Results
The final deployment was verified through manual testing:

Automated Triggers: Uploading a file via the CLI successfully invoked the function.

Verified Logs: CloudWatch logs confirmed: File detected and processed!.

Clean Deployment: The entire stack is managed via processor.yaml, allowing for one-command teardowns and deployments.

### Project Files
processor.yaml: The CloudFormation template for the entire AWS stack.
.gitignore: Prevents sensitive AWS credentials from being leaked to public repositories.
.README.md: Project documentation and architecture overview.

.gitignore: Prevents sensitive AWS credentials from being leaked to public repositories.

README.md: Project documentation and architecture overview.
