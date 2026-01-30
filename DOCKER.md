# Docker Instructions for ParisWS Application

## Overview
This document provides instructions for building and running the ParisWS Node.js application in a Docker container.

## Application Details
- **Language**: Node.js 18
- **Port**: 3000
- **Entry Point**: index.js
- **Base Image**: Amazon Linux 2023

## Prerequisites
- Docker installed on your system
- Docker daemon running

## Building the Docker Image

To build the Docker image, run the following command from the repository root:

```bash
docker build -t pariws-app:latest .
```

## Running the Container

### Basic Run Command
To start the container and expose port 3000:

```bash
docker run -d -p 3000:3000 --name pariws-container pariws-app:latest
```

### Run with Logs
To run the container and view logs in real-time:

```bash
docker run -p 3000:3000 --name pariws-container pariws-app:latest
```

## Testing the Application

Once the container is running, you can test the application:

### Using curl
```bash
curl http://localhost:3000
```

Expected response:
```
Hello World!
```

### Using a Web Browser
Open your browser and navigate to:
```
http://localhost:3000
```

## Container Management

### View Running Containers
```bash
docker ps
```

### View Container Logs
```bash
docker logs pariws-container
```

### Stop the Container
```bash
docker stop pariws-container
```

### Remove the Container
```bash
docker rm pariws-container
```

### Remove the Image
```bash
docker rmi pariws-app:latest
```

## Security Features
- Application runs as non-root user (`appuser`)
- Minimal base image (Amazon Linux 2023)
- Only necessary dependencies installed
- Application listens on all network interfaces (0.0.0.0) for container accessibility

## Troubleshooting

### Port Already in Use
If you see an error about port 3000 being in use:
```bash
# Find and stop the process using port 3000
lsof -ti:3000 | xargs kill -9

# Or use a different host port
docker run -d -p 8080:3000 --name pariws-container pariws-app:latest
```

### Container Won't Start
Check the container logs:
```bash
docker logs pariws-container
```

### Build Fails
Ensure you have internet connectivity for downloading dependencies during the build process.

## File Structure
```
.
├── Dockerfile          # Container definition
├── .dockerignore       # Files to exclude from build context
├── index.js            # Application entry point
├── readme.md           # Application documentation
└── DOCKER.md           # This file
```

## Deploying to AWS ECS

### CloudFormation Deployment

CloudFormation templates have been generated in the `cloudformation-templates/` directory. To deploy using AWS CLI:

```bash
# Deploy the infrastructure stack
aws cloudformation deploy \
  --template-file cloudformation-templates/pariws-ecs-infrastructure.json \
  --stack-name pariws-ecs \
  --capabilities CAPABILITY_IAM \
  --parameter-overrides \
    ImageUri=<YOUR_ECR_REPOSITORY_URI> \
    ImageTag=aws_transform_e537e \
    VpcId=<YOUR_VPC_ID> \
    SubnetIds=<SUBNET_ID_1>,<SUBNET_ID_2> \
    TaskCpu=256 \
    TaskMemory=512
```

#### Parameter Selection Guide:

- **ImageUri**: Your ECR repository URI (e.g., `123456789012.dkr.ecr.us-east-1.amazonaws.com/pariws`)
  - Find this in AWS Console: ECR > Repositories > Select your repository > Copy URI
- **ImageTag**: Use `aws_transform_e537e` or your custom tag
- **VpcId**: Your VPC ID where the ECS service will run
  - Find this in AWS Console: VPC > Your VPCs
- **SubnetIds**: Comma-separated list of subnet IDs (minimum 2 for high availability)
  - Find this in AWS Console: VPC > Subnets
  - Recommended: Use private subnets with NAT gateway for security
- **TaskCpu**: CPU units for the task (256 = 0.25 vCPU)
  - Recommended: 256 for this lightweight application
- **TaskMemory**: Memory in MB (512 MB recommended)
  - Recommended: 512 MB for this application

### Terraform Deployment

Terraform configuration files have been generated in the `terraform/` directory. To deploy:

```bash
# Initialize Terraform
cd terraform
terraform init

# Review the deployment plan
terraform plan \
  -var="image_uri=<YOUR_ECR_REPOSITORY_URI>" \
  -var="image_tag=aws_transform_e537e" \
  -var="vpc_id=<YOUR_VPC_ID>" \
  -var="subnet_ids=<SUBNET_ID_1>,<SUBNET_ID_2>"

# Apply the configuration
terraform apply \
  -var="image_uri=<YOUR_ECR_REPOSITORY_URI>" \
  -var="image_tag=aws_transform_e537e" \
  -var="vpc_id=<YOUR_VPC_ID>" \
  -var="subnet_ids=<SUBNET_ID_1>,<SUBNET_ID_2>"
```

### Optimal Resource Configuration

For this Node.js "Hello World" application:
- **TaskCpu**: 256 (0.25 vCPU) - Sufficient for lightweight HTTP server
- **TaskMemory**: 512 MB - Adequate for Node.js runtime and application

You can adjust these values based on your load testing and monitoring results.

## Notes
- The application has been modified to listen on `0.0.0.0` instead of `127.0.0.1` to allow external access to the container
- No external dependencies are required - the application uses only Node.js built-in modules
- The container exposes port 3000 by default
- CloudFormation and Terraform templates are provided for AWS ECS deployment
