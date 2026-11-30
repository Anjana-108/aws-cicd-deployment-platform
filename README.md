# AWS CI/CD Deployment Platform

A containerized Flask application deployed on AWS using Docker, Terraform, GitHub Actions, Amazon ECR, Amazon EC2 and AWS Systems Manager (SSM). The project demonstrates CI validation, manually triggered deployment, infrastructure as code, and short-lived GitHub-to-AWS authentication through OIDC.

## Architecture

```mermaid
flowchart LR
    A[Git push or pull request] --> B[GitHub Actions CI]
    B --> C[Build Docker image]
    C --> D[Run container and test /health]
    E[Manual workflow_dispatch] --> F[GitHub OIDC]
    F --> G[AWS IAM role]
    G --> H[Build ARM64 image with QEMU and Buildx]
    H --> I[Amazon ECR]
    I --> J[Amazon EC2]
    G --> K[AWS Systems Manager]
    K --> J
    J --> L[Flask application :5000]
    J --> M[CloudWatch EC2 CPU alarm and log group]
```

**CI flow:** pushes and pull requests targeting `main` build the Docker image, run the container, and validate the `/health` endpoint.

**Deployment flow:** a manually started `workflow_dispatch` workflow authenticates to AWS using GitHub OIDC, builds an ARM64 image using QEMU and Docker Buildx, pushes it to ECR, and runs deployment commands on EC2 through SSM.

## Technology stack

| Area | Implementation |
|---|---|
| Application | Python, Flask; `/` and `/health` endpoints |
| Containerization | Docker, `python:3.12-slim` |
| CI | GitHub Actions; build, run and health-check validation |
| Deployment | GitHub Actions manual workflow (`workflow_dispatch`) |
| Image registry | Amazon ECR |
| Compute | EC2 `t4g.small`, Amazon Linux 2023, ARM64 |
| Deployment access | AWS Systems Manager (SSM), no SSH |
| Infrastructure as code | Terraform |
| Identity and access | GitHub OIDC, AWS IAM roles and scoped policies |
| Monitoring resources | CloudWatch log group (7-day retention) and EC2 CPU alarm (>70%) |
| AWS Region | `ap-south-1` (Mumbai) |

## Security design

- **OIDC authentication:** the deployment workflow assumes the `ai-cloud-github-actions-role` using GitHub's OIDC provider. The role trust policy restricts access to this repository's `main` branch; no long-lived AWS access keys are stored in GitHub.
- **Scoped deployment permissions:** the workflow role can push to the project's ECR repository and call `ssm:SendCommand` using `AWS-RunShellScript` on the intended EC2 instance.
- **No SSH access:** the instance has no EC2 key pair and the security group does not open port 22. Deployment commands are sent through SSM Session Manager.
- **Instance permissions:** the EC2 role includes `AmazonSSMManagedInstanceCore` and ECR read-only access.
- **Network exposure:** the security group allows inbound TCP port 5000 only.

The GitHub OIDC identity provider was created manually in IAM. The project Terraform configuration defines the deployment role, trust policy and related policies.

## Infrastructure managed with Terraform

The `terraform/` directory defines the ECR repository, EC2 instance and instance profile, IAM roles and policy attachments, security group, CloudWatch log group, CloudWatch CPU alarm, and GitHub Actions OIDC role and scoped policies.

## Failure test and recovery

I stopped the running container through SSM to simulate a service failure, confirmed that the application became unreachable, restarted the container manually, and verified that the health endpoint recovered.

| Test stage | Evidence |
|---|---|
| Container stopped and started | [Screenshot](docs/screenshots/failure-1-container-stopped.png) |
| Application unavailable | [Screenshot](docs/screenshots/failure-2-service-unreachable.png) |
| Health endpoint recovered | [Screenshot](docs/screenshots/failure-3-service-recovered.png) |

**Observed limitation:** the container was not restarted automatically and no notification was generated. Recovery was manual; an automatic restart policy has not been configured.

## Implementation evidence

| Stage | Evidence |
|---|---|
| Flask app running locally | [Screenshot](docs/screenshots/flask-app-running-locally.png) |
| Local health endpoint | [Screenshot](docs/screenshots/flask-health-endpoint.png) |
| Docker build and run | [Screenshot](docs/screenshots/docker-build-and-run.png) |
| GitHub Actions CI success | [Screenshot](docs/screenshots/ci-pipeline-success.png) |
| Terraform apply | [Screenshot](docs/screenshots/terraform-apply.png.png) |
| EC2 instance and status checks | [Screenshot](docs/screenshots/ec2-running.png) |
| ECR image pulled and run on EC2 | [Screenshot](docs/screenshots/ecr-pull-and-run.png) |
| GitHub Actions deployment run | [Screenshot](docs/screenshots/cd-deploy-success.png) |
| SSM remote deployment check | [Screenshot](docs/screenshots/cicd-github-to-ec2-deployment.png.png) |
| Application running on EC2 | [Screenshot](docs/screenshots/live-on-ec2.png) |
| CloudWatch log group | [Screenshot](docs/screenshots/cloudwatch-logs.png) |

## Key learning outcomes

- Configured GitHub OIDC trust and IAM permissions to use short-lived AWS credentials instead of stored access keys.
- Matched the Docker image architecture to the ARM64 EC2 instance using QEMU and Docker Buildx.
- Used Terraform to define repeatable AWS infrastructure.
- Used SSM for remote deployment without opening SSH access.
- Tested a failure scenario and documented the difference between manual recovery and automated recovery.

## Current limitations and possible next steps

| Current limitation | Possible improvement |
|---|---|
| Container has no restart policy | Configure a Docker restart policy and test its behavior |
| CloudWatch CPU alarm has no notification action | Add an SNS notification action |
| Application container logs are not forwarded to CloudWatch | Configure the Docker `awslogs` log driver |
| Public IP can change after replacement/redeployment | Use a stable endpoint, such as an Elastic IP or load balancer |
| Application uses plain HTTP on port 5000 | Place an HTTPS-enabled Application Load Balancer in front |
| Deployment workflow is manually triggered | Consider triggering deployment after successful CI on `main` |
| Image uses the `latest` tag | Add immutable commit-SHA image tags |

These are documented future improvements, not currently implemented features.

## Author

**Anjana J**  
B.Tech, Electronics & Communication Engineering — Jyothi Engineering College  
[GitHub profile](https://github.com/Anjana-108)
