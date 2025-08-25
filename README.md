# oddball-code-challenge-repo-1756160694694-bergman-devsecops-engineer

# Coding Challenge

## Problem Description
Hi Josh! As a potential DevOps Engineer at Oddball, you will be tasked with creating and maintaining CI/CD pipelines and infrastructure as code. This challenge is designed to test your skills in automating deployments, managing cloud environments, and handling containerized applications. You will be provided with starter code files that are intended to simulate a simple application deployment process using GitHub Actions, Docker, and Terraform.

Your goal is to identify and fix issues within the provided code files, implement a CI/CD pipeline using GitHub Actions, and deploy a containerized application to an AWS ECS environment.

## Requirements
1. Review and fix the provided starter code files, which include:
   - A Dockerfile for a simple application.
   - A Terraform configuration file for AWS ECS.
   - A GitHub Actions workflow YAML file for CI/CD.
2. Ensure that the application can be built, tested, and deployed successfully using the CI/CD pipeline.
3. Document the steps you took to resolve the issues and your approach to setting up the CI/CD pipeline.

## Technical Specifications
- Use GitHub Actions to create a CI/CD pipeline that:
  - Builds the Docker image from the provided Dockerfile.
  - Pushes the Docker image to an AWS ECR repository.
  - Deploys the application to AWS ECS.
- Ensure that the Terraform configuration correctly provisions the necessary AWS resources (ECS, IAM roles, etc.).
- The application should run successfully in the container and be accessible after deployment.
  
### Starter Code Files

**1. Dockerfile**
```dockerfile
# Use the official Node.js image as a base
FROM node:14

# Set the working directory
WORKDIR /usr/src/app

# Copy package.json and package-lock.json
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy the application source code
COPY . .

# Expose the application port
EXPOSE 3000

# Start the application
CMD ["node", "app.js"]
```

**2. main.tf (Terraform Configuration)**
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_ecs_cluster" "example" {
  name = "example-cluster"
}

resource "aws_ecs_task_definition" "example" {
  family                   = "example-task"
  requires_compatibilities = ["FARGATE"]
  network_mode            = "awsvpc"
  execution_role_arn      = aws_iam_role.ecs_task_execution_role.arn
  container_definitions    = jsonencode([{
    name      = "example-container"
    image     = "your_docker_image_url" # Replace with your ECR image URL
    cpu       = 256
    memory    = 512
    essential = true
    portMappings = [{
      containerPort = 3000
      hostPort      = 3000
    }]
  }])
}

resource "aws_iam_role" "ecs_task_execution_role" {
  name = "ecsTaskExecutionRole"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Principal = {
        Service = "ecs-tasks.amazonaws.com"
      }
      Effect = "Allow"
      Sid = ""
    }]
  })
}
```

**3. .github/workflows/ci-cd.yml (GitHub Actions Workflow)**
```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Build Docker image
        run: |
          docker build -t your_docker_image_name .

      - name: Push Docker image to ECR
        run: |
          $(aws ecr get-login --no-include-email --region us-east-1)
          docker tag your_docker_image_name:latest your_ecr_repository_url:latest
          docker push your_ecr_repository_url:latest

      - name: Deploy to ECS
        run: |
          # Add your deployment script here
          echo "Deploying to ECS..."
```

## Evaluation Criteria
- **Code Quality:** Cleanliness and organization of code, adherence to best practices.
- **Functionality:** Successful execution of the CI/CD pipeline and deployment of the application.
- **Documentation:** Clarity and comprehensiveness of the documentation outlining your approach and any challenges faced.
- **Problem Solving:** Ability to identify and fix bugs in the starter code files.

## Submission Instructions
1. Clone the provided repository (or create a new one) and implement the changes as needed.
2. Create a README file to document your approach and any changes made.
3. Push your code to the repository and share the link with us for review.
4. Ensure your CI/CD pipeline is functional and accessible for testing.

Good luck, Josh! We look forward to seeing your solution!