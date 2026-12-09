Brain-Tasks-App – AWS DevOps CI/CD Project

1. Project Overview

Brain-Tasks-App is a web application deployed on AWS using Docker, Kubernetes (Amazon EKS), AWS CodeBuild, and AWS CodePipeline.

The project demonstrates containerization, automated image building, deployment to Kubernetes, and CI/CD pipeline integration.

2. Technologies Used

- AWS EC2
- Amazon EKS
- Docker
- Docker Hub
- Kubernetes
- AWS CodeBuild
- AWS CodePipeline
- AWS CloudWatch
- Git and GitHub

3. Docker Configuration

The application is packaged using Docker and served through NGINX.

Docker image:

`arunar86/brain-tasks-app:1.0`

Build the image:

```bash
docker build -t brain-tasks-app:1.0 .
```

Run locally:

```bash
docker run -d --name brain-tasks-container -p 3000:80 brain-tasks-app:1.0
```

Access:

`http://localhost:3000`

4. Kubernetes Deployment

The application is deployed to Amazon EKS using Kubernetes manifests.

Deployment configuration:
- Deployment: brain-tasks-deployment
- Replicas: 2
- Container Port: 80
- Namespace: default

Service configuration:
- Service: brain-tasks-service
- Type: LoadBalancer
- Service Port: 3000
- Target Port: 80

Apply Kubernetes manifests:

```bash
kubectl apply -f kubernetes/deployment.yaml
kubectl apply -f kubernetes/service.yaml
```

Verify deployment:

```bash
kubectl get pods -n default
kubectl get services -n default
```

5. AWS CodeBuild

AWS CodeBuild project:

`brain-tasks-build`

The build process:
1. Retrieves the source code from GitHub.
2. Authenticates with Docker Hub using stored credentials.
3. Builds the Docker image.
4. Pushes the image to Docker Hub.

Build configuration is maintained in `buildspec.yml`.

6. AWS CodePipeline

Pipeline name:

`brain-tasks-pipeline`

Pipeline stages:

1. **Source:** Retrieves application source code from GitHub.
2. **Build:** Uses AWS CodeBuild to build and push the Docker image.
3. **Deploy:** Deploys the Kubernetes manifests to Amazon EKS.

The pipeline automates the application build and deployment workflow.

7. CloudWatch Monitoring

AWS CloudWatch is used to monitor CodeBuild execution logs.

Build logs can be reviewed through the CloudWatch Logs console to troubleshoot build activities and errors.

8. Application Access

Deployment platform: Amazon EKS

Region: eu-north-1

Service type: Classic Load Balancer

Application URL:

http://a857525a0c82f48e483869deed4a0fb3-129782521.eu-north-1.elb.amazonaws.com:3000

Application status: Successfully deployed and accessible.

9. Project Repository

GitHub:

https://github.com/arun-ar18/Brain-Tasks-App

Docker Hub:

https://hub.docker.com/r/arunar86/brain-tasks-app

10. Project Outcome

Successfully containerized and deployed Brain-Tasks-App on Amazon EKS.

Implemented an automated CI/CD workflow using GitHub, AWS CodeBuild, and AWS CodePipeline, with Docker Hub as the container image repository.

CloudWatch Monitoring

Amazon CloudWatch is integrated with the Amazon EKS cluster to monitor application and infrastructure logs.

Implementation:
- Installed the Amazon CloudWatch Observability EKS add-on.
- Configured IAM OIDC provider and IAM service account.
- Deployed CloudWatch Agent and Fluent Bit.
- Enabled Kubernetes application log collection.
- Verified Brain-Tasks-App container logs in CloudWatch Logs.

CloudWatch Log Groups:
- `/aws/containerinsights/trend-eks-cluster/application`
- `/aws/containerinsights/trend-eks-cluster/host`
- `/aws/containerinsights/trend-eks-cluster/dataplane`
- `/aws/containerinsights/trend-eks-cluster/performance`

Verification:

Successfully retrieved Brain-Tasks-App container logs from CloudWatch, including Kubernetes health-check requests returning HTTP 200.

CloudWatch provides centralized visibility into application logs and EKS cluster activity.