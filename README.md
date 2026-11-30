# 🖨️ CampusPrint — Self-Service College Printing Kiosk

CampusPrint is a self-service college printing solution designed to simplify document printing for students. This project demonstrates how a modern web application can be containerized, deployed, scaled, monitored, and continuously updated using cloud-native DevOps technologies.

The project combines application development with AWS, Terraform, Docker, Kubernetes, CI/CD automation, and monitoring to demonstrate an end-to-end Cloud & DevOps deployment workflow.

## 🚀 Project Overview

CampusPrint demonstrates a cloud-native application deployment workflow using Infrastructure as Code, containerization, orchestration, CI/CD, automated deployment, and observability.

### Key Highlights

- Web application built with TypeScript.
- AWS infrastructure provisioned using Terraform (Infrastructure as Code).
- Application containerized using Docker.
- Automated CI/CD pipeline using GitHub Actions.
- Docker images built and published to Docker Hub.
- Application deployed on Amazon Elastic Kubernetes Service (EKS).
- Kubernetes Deployments and Services for application management.
- Horizontal Pod Autoscaler (HPA) for automatic workload scaling.
- Prometheus and Grafana for monitoring and visualization.
- Helm used for Kubernetes tooling and deployment management.
- Automated image update workflow using an in-cluster image updater.
- Slack notifications for CI/CD pipeline status and HPA alerts.

## 🏗️ Architecture

### Infrastructure Provisioning

Terraform is used to provision and manage the AWS infrastructure required for the project.

```text
          Terraform Configuration
                    |
                    v
             AWS Infrastructure
                    |
          +---------+---------+
          |         |         |
         VPC       EC2       EKS
                              |
                       Kubernetes Cluster
```

### CI/CD and Deployment Workflow

```text
              Developer
                  |
                  v
              GitHub Repo
                  |
                  v
          GitHub Actions CI/CD
                  |
          +-------+--------+
          |                |
      Install & Test    Docker Build
                           |
                           v
                      Docker Hub
                           |
                           v
                 In-Cluster Image Updater
                           |
                           v
                    Amazon EKS
                           |
                 Kubernetes Deployment
                           |
                           v
                    CampusPrint App
                           |
                           v
                   Kubernetes Service
                           |
                           v
                         Users

       Monitoring: Prometheus + Grafana
       Autoscaling: Kubernetes HPA
       Notifications: Slack
```

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend / Application | TypeScript, Bun |
| Containerization | Docker |
| Container Registry | Docker Hub |
| CI/CD | GitHub Actions |
| Cloud Platform | AWS |
| Infrastructure as Code | Terraform |
| Cloud Infrastructure | AWS VPC, EC2, Amazon EKS |
| Container Orchestration | Kubernetes |
| Kubernetes Management | Helm |
| Deployment Automation | In-cluster Image Updater |
| Autoscaling | Kubernetes HPA |
| Monitoring | Prometheus |
| Visualization | Grafana |
| Notifications | Slack |
| Operating System / Environment | Linux |

## 🏗️ Infrastructure as Code — Terraform

AWS infrastructure for CampusPrint was provisioned and managed using Terraform.

### Key Implementation

- Defined AWS infrastructure using Terraform configuration files.
- Used Infrastructure as Code principles to manage cloud resources.
- Provisioned the cloud infrastructure required for the EKS deployment.
- Managed infrastructure through Terraform rather than relying entirely on manual provisioning.

Terraform helped make infrastructure provisioning more structured, repeatable, and maintainable.

## ⚙️ CI/CD Workflow

The project uses GitHub Actions to automate application validation and Docker image publishing.

### Workflow

1. Developer pushes code to the main branch.
2. GitHub Actions triggers the CI/CD pipeline.
3. Repository is checked out.
4. Bun dependencies are installed.
5. TypeScript lint/check is executed.
6. Frontend production build is generated.
7. Docker image build is validated.
8. The publish job builds and pushes the image to Docker Hub.
9. Images are published using two tags:
   - `latest`
   - Git commit SHA
10. The in-cluster image updater detects the published image update.
11. Kubernetes deployment updates with the new image.

### Docker Image

`makdev85/campusprint`

Docker Hub: https://hub.docker.com/r/makdev85/campusprint

## ☁️ AWS & Kubernetes Deployment

The application is deployed on Amazon Elastic Kubernetes Service (EKS).

### Kubernetes Components

- **Deployment:** Manages CampusPrint application pods.
- **Pods:** Run the containerized application.
- **Service:** Exposes the application through Kubernetes networking.
- **HPA:** Automatically adjusts the number of application replicas based on CPU utilization.
- **Image Updater:** Detects new container images and automates application updates.

### Horizontal Pod Autoscaler (HPA)

The application uses Kubernetes Horizontal Pod Autoscaler to scale workloads based on CPU utilization.

Configured scaling:

| Configuration | Value |
|---|---|
| Minimum Replicas | 2 |
| Maximum Replicas | 5 |
| Target CPU Utilization | 70% |

Resource requests and limits are configured for the application containers to support resource management and HPA-based scaling.

## 📊 Monitoring & Observability

Prometheus and Grafana are used to monitor the Kubernetes environment and visualize infrastructure and workload metrics.

### Prometheus

- Collects metrics from the Kubernetes environment.
- Supports monitoring of cluster and application workloads.
- Provides resource utilization metrics.

### Grafana

- Visualizes monitoring metrics through dashboards.
- Helps observe application and cluster performance.
- Provides visibility into resource utilization and Kubernetes workloads.

### Metrics Server

- Provides resource metrics such as CPU and memory usage.
- Supports Kubernetes HPA resource utilization calculations.

## 🔔 Slack Notifications

Slack integration provides visibility into important CI/CD and Kubernetes events.

### CI/CD Notifications

- GitHub Actions pipeline status notifications.
- Success and failure visibility through Slack.

### HPA Alerts

- Notifications related to Kubernetes HPA monitoring and scaling events.
- Helps provide visibility into workload scaling activity.

## 🔄 End-to-End Deployment Flow

```text
          Infrastructure Provisioning
                      |
                      v
                 Terraform
                      |
                      v
                AWS Resources
                      |
                      v
                  Amazon EKS

              Application Workflow
                      |
                      v
                 Code Change
                      |
                      v
                Git Push to GitHub
                      |
                      v
              GitHub Actions CI/CD
                      |
                      v
                 Build & Test
                      |
                      v
                Docker Image Build
                      |
                      v
              Push Image to Docker Hub
                      |
                      v
             Image Updater Detects Update
                      |
                      v
            Kubernetes Deployment Update
                      |
                      v
               New Application Pods
                      |
                      v
                CampusPrint Updated

        Monitoring: Prometheus + Grafana
        Scaling: Kubernetes HPA
        Notifications: Slack
```

## 📸 Project Screenshots

The following screenshots demonstrate the application, AWS infrastructure, CI/CD pipeline, Kubernetes deployment, monitoring, and Slack notifications.

### 1. CampusPrint Application

The deployed CampusPrint self-service printing application.

![CampusPrint Homepage](docs/screenshots/campusprint-homepage.png)

### 2. AWS EKS Infrastructure

Amazon EKS cluster running the CampusPrint workloads.

![AWS EKS Cluster](docs/screenshots/aws-eks-cluster.png)

### 3. Docker Hub

Published Docker images and version tags.

![Docker Hub Image Tags](docs/screenshots/dockerhub-image-tags.png)

### 4. Kubernetes Deployment

CampusPrint application pods running on Amazon EKS.

![EKS Deployment Pods](docs/screenshots/eks-deployment-pods.png)

### 5. Horizontal Pod Autoscaler (HPA)

Kubernetes autoscaling configuration and replica management.

![Kubernetes HPA](docs/screenshots/kubernetes-hpa.png)

### 6. GitHub Actions CI/CD

Automated CI/CD workflow execution.

![GitHub Actions Success](docs/screenshots/github-actions-success.png)

### 7. Automated Deployment

Application deployment update workflow.

![Automatic Deployment](docs/screenshots/automatic-deployment.png)

### 8. Slack CI/CD Notifications

Slack notifications for CI/CD pipeline status updates.

![Slack CI/CD Notification](docs/screenshots/slack-cicd-notification.png)

### 9. Slack HPA Alerts

Slack alerts for Kubernetes HPA monitoring and scaling events.

![Slack HPA Alert](docs/screenshots/slack-hpa-alert.png)

### 10. Grafana Monitoring Dashboard

Monitoring and visualization of Kubernetes workloads and infrastructure metrics.

![Grafana Dashboard](docs/screenshots/grafana-dashboard.png)

## 💻 Local Development

### Prerequisites

- Git
- Bun
- Docker

### Clone the Repository

```bash
git clone https://github.com/Makdev85/campusprint.git
cd campusprint
```

### Install Dependencies

```bash
bun install --frozen-lockfile
```

### Run Lint Checks

```bash
bun run lint
```

### Build the Application

```bash
bun run build
```

For local development, use the development script defined in `package.json`.

## 🐳 Docker

### Build the Docker Image

```bash
docker build -t campusprint .
```

### Run the Container

```bash
docker run -p 8080:80 campusprint
```

Open the application:

http://localhost:8080

## 📁 Repository Structure

```text
campusprint/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── docs/
│   └── screenshots/
│       ├── automatic-deployment.png
│       ├── aws-eks-cluster.png
│       ├── campusprint-homepage.png
│       ├── dockerhub-image-tags.png
│       ├── eks-deployment-pods.png
│       ├── github-actions-success.png
│       ├── grafana-dashboard.png
│       ├── kubernetes-hpa.png
│       ├── slack-cicd-notification.png
│       └── slack-hpa-alert.png
│
├── k8s/
│
├── src/
│
├── .dockerignore
├── .env.example
├── .gitignore
├── Dockerfile
├── bun.lock
├── index.html
├── nginx.conf
├── package.json
├── README.md
├── tsconfig.json
└── vite.config.ts
```

*Note: The repository structure above is a representative overview. Terraform configuration files and other supporting files can be added to this tree if they exist in the repository.*

## 🎯 Learning Outcomes

Through this project, I gained practical experience with:

- Provisioning and managing AWS infrastructure using Terraform.
- Applying Infrastructure as Code (IaC) principles.
- Containerizing applications using Docker.
- Creating automated CI/CD pipelines with GitHub Actions.
- Building and publishing Docker images to Docker Hub.
- Deploying containerized workloads on Amazon EKS.
- Managing Kubernetes Deployments, Services, and HPA.
- Implementing automated image-based deployment updates.
- Monitoring Kubernetes workloads using Prometheus and Grafana.
- Integrating Slack notifications for CI/CD and HPA events.
- Troubleshooting Kubernetes workloads, resource allocation, and cloud infrastructure connectivity.
- Understanding cloud-native application deployment and operations.

## 👨‍💻 Author

**Mustafa**

B.Tech Computer Science Engineering

GitHub: [@Makdev85](https://github.com/Makdev85)
LinkedIn: [mak-dev85](https://www.linkedin.com/in/mak-dev85/)

## ⭐ Support

If you find this project interesting, consider giving the repository a ⭐ on GitHub!

**CampusPrint — Making college printing simpler through cloud-native technology.**


#
