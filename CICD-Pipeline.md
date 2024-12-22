# Pipeline Diagram

![x](https://github.com/user-attachments/assets/5e0238ec-9f14-43e7-983f-d1b7a7b309d6)

## CI/CD Workflow: Deploying a Dockerized AWS Lambda Function
### Overview
This workflow automates the deployment of a Dockerized AWS Lambda function, triggered on pushes to the prod branch. It utilizes GitHub Actions, AWS services, and Docker to ensure a streamlined, secure, and reliable deployment process.

### Key Features
* GitHub Actions: Automates the CI/CD pipeline with a structured sequence triggered on prod branch updates.
* Secure Credential Management: Leverages GitHub Secrets to securely store AWS credentials.
* AWS Elastic Container Registry (ECR): Stores and manages Docker images for the Lambda function.
* Docker Integration: Builds, tags, and pushes Docker images, ensuring consistent runtime environments.
* AWS CLI: Authenticates and interacts with AWS services, such as logging in to ECR.
* Region-Specific Deployment: Operates in the AWS us-east-1 region to ensure environment alignment.

### Benefits
* Automation: Reduces manual intervention by automating key stages like building and deploying Docker images.
* Security: Protects sensitive credentials using GitHub Secrets and applies AWS best practices.
* Consistency: Docker ensures predictable application behavior across environments.
* Scalability: Supports easy scaling and adaptation to different environments or regions.
