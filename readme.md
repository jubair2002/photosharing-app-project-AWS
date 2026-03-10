# PhotoShare App (AWS)

PhotoShare is a simple web application where users can upload photos and browse their own uploads. The app is deployed on AWS using a resilient architecture: an ALB routes traffic to EC2 web servers in public subnets; application data is stored in RDS in private subnets across two AZs; uploaded images are stored in S3; and a Lambda function is triggered by S3 uploads for post‑processing.

## Key Features
- User photo upload and browse experience via a web UI served from EC2
- Images stored in S3 with event‑driven processing by Lambda
- Relational data stored in RDS across two AZs for high availability
- VPC design with public/private subnets and restricted security groups
- Observability via CloudWatch dashboards and alarms

## Architecture Overview
High‑level flow:
1. User hits the Application Load Balancer (ALB).
2. ALB routes requests to EC2 web servers in public subnets.
3. Web app uploads images to S3.
4. S3 triggers a Lambda function to process the uploaded image.
5. Lambda extracts S3 object metadata and calls the app webhook on the ALB.
6. App metadata is stored in RDS (private subnets, multi‑AZ).

### Architecture Diagram
End‑to‑end flow across ALB, EC2, S3, Lambda, and RDS.
![Project Architecture](pictures/project-architecture.png)

## AWS Components
- **VPC**: 4 subnets total (2 public, 2 private) across 2 AZs.
- **ALB**: Public entry point for HTTP/HTTPS traffic.
- **EC2**: Web servers hosting the application UI/API (via Docker Compose).
- **S3**: Stores user‑uploaded images.
- **Lambda**: Processes images on S3 upload events and posts metadata to the app webhook.
- **RDS**: Relational database (multi‑AZ) in private subnets.
- **Security Groups**: Separate SGs for ALB, EC2, and RDS with least‑privilege rules.
- **KMS**: Used for encryption where applicable.
- **CloudWatch**: Dashboards and alarms for monitoring.
- **Secrets Manager**: Stores sensitive configuration values.

## Security Posture
- RDS is in private subnets and not publicly accessible.
- EC2 instances accept traffic only from the ALB security group.
- ALB exposes only required ports to the internet.
- S3 buckets are private; access is via IAM roles.
- IAM roles are attached to EC2 and Lambda with least‑privilege policies.
- Secrets are stored in Secrets Manager and not hardcoded in EC2.

## Resilience and AWS Best Practices
This project follows these AWS best‑practice patterns for reliability and security:
- Multi‑AZ RDS deployment for database high availability.
- Public/private subnet separation with controlled routing.
- ALB as a single public entry point with health checks for EC2 targets.
- Least‑privilege IAM roles for EC2 and Lambda.
- Segmented security groups per tier (ALB, EC2, RDS).
- Encryption using KMS where applicable.
- Secrets stored in Secrets Manager instead of in code or AMIs.
- S3 event‑driven processing using Lambda for decoupled workflows.
- CloudWatch dashboards and alarms for observability.

## Network Layout
- **Public subnets**: ALB and EC2 web servers.
- **Private subnets**: RDS (multi‑AZ).
- Routing restricts direct public access to private resources.

### VPC and Subnets
VPC with 2 public and 2 private subnets across 2 AZs.
![VPC](pictures/vpc.png)
RDS DB subnet group spans two AZs for high availability.
![DB Subnets in 2 AZs](pictures/dbsubnet2AZ.png)

## Screenshots and Service Proofs
App UI served through ALB to EC2.
![App UI](pictures/applicationinterface.png)

S3 bucket showing uploaded user objects separated by user folders.
![User Data in S3](pictures/userdatainS3.png)

Uploaded image stored in S3 under user folder.
![User Data in S3 - Image](pictures/userDatainS3Pic.png)

S3 event trigger configured for the Lambda function.
![Lambda with S3 Trigger](pictures/lambdafuctionwithS3trigger.png)

EC2 instance role attached for least‑privilege access.
![EC2 IAM Role](pictures/ec2iamrole.png)

Lambda execution role attached for event processing.
![Lambda IAM Role](pictures/lambdaiamrole.png)

RDS instance in private subnets (multi‑AZ).
![RDS DB](pictures/rdsDB.png)

KMS key used for encryption where applicable.
![KMS](pictures/kms.png)

Secrets stored in AWS Secrets Manager.
![Secrets Manager](pictures/secretmanagerKeyValues.png)

CloudWatch dashboard for application metrics.
![CloudWatch Dashboard](pictures/cloudwatchDashboard.png)

CloudWatch alarm for monitoring thresholds.
![CloudWatch Alarm](pictures/cloudwatchAlarm.png)

## Docker Compose (EC2)
The application runs as a Docker container on EC2 using `docker-compose.yml`.

Service details:
- Image: `kodekloud/photosharing-app`
- Container: `photosharing-app`
- Port mapping: `80:8000`
- Environment: loaded from `.env` (values sourced from AWS Secrets Manager)
- Healthcheck: `GET http://localhost:8000/health`
- Restart policy: `always`

## Lambda Function (S3 Trigger)
The Lambda function is triggered by S3 `ObjectCreated` events and posts object metadata to the app.

Environment variables:
- `S3_BUCKET`: Name of the S3 bucket that triggers the function.
- `ALB_DNS`: ALB DNS name used to call the webhook.

Webhook behavior:
- Endpoint: `POST http://<alb-dns>/api/webhook`
- Payload fields: `objectKey`, `fileSize`, `mediaType`

## Notes
- The web application is hosted on EC2 and runs via Docker Compose, reachable through the ALB.
- The upload path is: Browser → ALB → EC2 → S3 → Lambda → ALB `/api/webhook`.
- RDS is deployed in two AZs for high availability.
