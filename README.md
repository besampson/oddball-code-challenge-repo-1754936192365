# oddball-code-challenge-repo-1754936192365

# Coding Challenge

## Problem Description
You are tasked with creating a simple CI/CD pipeline for a web application that will be deployed to an AWS ECS environment. Your goal is to automate the deployment process using GitHub Actions and Terraform, while also ensuring that the application is containerized using Docker. The application will be a simple Node.js web server that serves a "Hello, World!" message.

## Requirements
1. **GitHub Actions**: Set up a CI/CD pipeline using GitHub Actions that:
   - Builds the Docker image.
   - Pushes the image to Amazon ECR (Elastic Container Registry).
   - Deploys the image to an ECS service.

2. **Terraform**: Create a Terraform configuration that:
   - Sets up the necessary AWS infrastructure including:
     - An ECS Cluster.
     - An ECR Repository.
     - An ECS Task Definition.
     - An ECS Service.
     - Any necessary IAM roles and policies.

3. **Docker**: Containerize the application using Docker. Ensure that your Dockerfile is correctly configured to build the Node.js application.

4. **Ansible**: Write an Ansible playbook that installs the necessary dependencies for the application and sets up the environment.

## Technical Specifications
- **Programming Language**: JavaScript (Node.js)
- **Containerization**: Docker
- **Infrastructure as Code**: Terraform
- **Configuration Management**: Ansible
- **Version Control**: GitHub

## Evaluation Criteria
- **Functionality**: Does the CI/CD pipeline successfully build and deploy the application?
- **Code Quality**: Is the code well-structured and easy to understand? Are best practices followed?
- **Documentation**: Are the instructions clear and comprehensive?
- **Error Handling**: Is the system robust against failures?
- **Security**: Are best practices observed regarding security in AWS?

## Submission Instructions
1. Fork the provided repository.
2. Complete the coding challenge by implementing the CI/CD pipeline, Docker containerization, and Terraform infrastructure setup.
3. Push your code to your forked repository.
4. Create a pull request against the main repository with a clear description of your implementation.
5. Ensure all necessary files (Dockerfile, Terraform configurations, Ansible playbooks, and GitHub Actions workflows) are included in your submission.

## Starter Code Files

### 1. Dockerfile
```dockerfile
# Use the official Node.js image
FROM node:14

# Set the working directory
WORKDIR /usr/src/app

# Copy package.json and install dependencies
COPY package*.json ./
RUN npm install

# Copy the rest of the application code
COPY . .

# Expose the application port
EXPOSE 8080

# Start the application
CMD ["node", "server.js"]
```

### 2. server.js
```javascript
const http = require('http');

const hostname = '0.0.0.0';
const port = 8080;

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
  res.end('Hello, World!\n');
});

server.listen(port, hostname, () => {
  console.log(`Server running at http://${hostname}:${port}/`);
});
```

### 3. terraform/main.tf
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_ecr_repository" "app" {
  name = "my-app"
}

resource "aws_ecs_cluster" "app_cluster" {
  name = "my-app-cluster"
}

resource "aws_ecs_task_definition" "app_task" {
  family                   = "my-app-task"
  network_mode             = "bridge"
  requires_compatibilities = ["EC2"]
  container_definitions    = jsonencode([{
    name      = "my-app"
    image     = "<ECR_IMAGE_URI>"
    memory    = 512
    cpu       = 256
    portMappings = [{
      containerPort = 8080
      hostPort      = 8080
      protocol      = "tcp"
    }]
  }])
}

resource "aws_ecs_service" "app_service" {
  name            = "my-app-service"
  cluster         = aws_ecs_cluster.app_cluster.id
  task_definition = aws_ecs_task_definition.app_task.arn
  desired_count   = 1
}
```

### 4. .github/workflows/ci.yml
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
          docker build -t my-app .

      - name: Login to ECR
        run: |
          aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <YOUR_AWS_ECR_URI>
      
      - name: Push Docker image
        run: |
          docker tag my-app:latest <YOUR_AWS_ECR_URI>/my-app:latest
          docker push <YOUR_AWS_ECR_URI>/my-app:latest
      
      - name: Deploy to ECS
        run: |
          # Add your ECS deployment commands here
```

### 5. ansible/playbook.yml
```yaml
---
- name: Install dependencies
  hosts: localhost
  tasks:
    - name: Install Node.js
      apt:
        name: nodejs
        state: present

    - name: Install npm
      apt:
        name: npm
        state: present
```

### Note
Make sure to review and test each component carefully. Good luck!