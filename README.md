# AWS-Based Three-Tier Web Application Deployment with DevOps CI/CD and Monitoring

## Project Overview

This project demonstrates the deployment of a three-tier web application on Amazon Web Services (AWS), using Docker for containerization, Jenkins for CI/CD automation, and Prometheus + Grafana for infrastructure monitoring.

The application follows a three-tier architecture consisting of a React frontend, Node.js backend, and MySQL database hosted on Amazon RDS.

The objective is to implement a practical DevOps workflow covering application deployment, containerization, automated builds, deployment automation, cloud infrastructure, and monitoring.

## Architecture

**Application flow:**

User → Amazon CloudFront → Application Load Balancer → Frontend / Backend → Amazon RDS

**Infrastructure components:**

- **Frontend:** React.js, TypeScript, Vite, Nginx
- **Backend:** Node.js, Express.js
- **Database:** Amazon RDS MySQL
- **Compute:** Amazon EC2
- **Containerization:** Docker
- **Container Registry:** Docker Hub
- **CI/CD:** Jenkins
- **Monitoring:** Prometheus and Grafana
- **Metrics Collection:** Prometheus Node Exporter
- **Networking:** Amazon VPC, Public and Private Subnets, Internet Gateway, NAT Gateway
- **Load Balancing:** Application Load Balancer (ALB)
- **Content Delivery:** Amazon CloudFront
- **Deployment Automation:** AWS Systems Manager (SSM)
- **Storage:** Amazon S3

## Technology Stack

| Category | Technologies |
|---|---|
| Cloud | AWS |
| Frontend | React.js, TypeScript, Vite |
| Backend | Node.js, Express.js |
| Database | MySQL, Amazon RDS |
| Containers | Docker |
| Container Registry | Docker Hub |
| CI/CD | Jenkins |
| Monitoring | Prometheus, Grafana |
| Metrics Exporter | Node Exporter |
| Web Server | Nginx |
| Version Control | Git, GitHub |
| Infrastructure | VPC, EC2, ALB, S3, CloudFront |

## AWS Infrastructure

The project uses the following AWS resources:

1. Amazon VPC with CIDR `10.0.0.0/16`
2. Public and private subnets across two Availability Zones
3. Internet Gateway and NAT Gateway
4. EC2 instance for application deployment
5. EC2 instance for Jenkins CI/CD and monitoring
6. Amazon RDS MySQL database in private networking
7. Application Load Balancer
8. Private S3 bucket for frontend hosting
9. CloudFront distribution with Origin Access Control (OAC)
10. IAM roles and Security Groups
11. AWS Systems Manager for remote deployment automation

## Docker Implementation

Both application tiers are containerized.

- Frontend Docker image: React application served through Nginx.
- Backend Docker image: Node.js and Express application.
- Images are built and pushed to Docker Hub through Jenkins.

The database runs separately on Amazon RDS instead of inside a Docker container.

## CI/CD Pipeline Using Jenkins

Jenkins automates the application build and deployment process.

### Pipeline Workflow

1. Developer pushes code changes to GitHub.
2. Jenkins retrieves the latest source code.
3. Jenkins builds the backend Docker image.
4. Jenkins builds the frontend Docker image.
5. Docker images are tagged and pushed to Docker Hub.
6. Jenkins triggers deployment commands using AWS Systems Manager.
7. Updated application containers are deployed on the application EC2 instance.
8. Deployment status is checked through Jenkins.

## Monitoring Using Prometheus and Grafana

Prometheus collects infrastructure metrics from both EC2 instances using Node Exporter.

Grafana is integrated with Prometheus to visualize server performance through a custom dashboard.

### Monitoring Dashboard

The dashboard includes:

| Metric | Application EC2 | Jenkins EC2 |
|---|---|---|
| CPU Usage | Yes | Yes |
| Memory Usage | Yes | Yes |
| Disk Usage | Yes | Yes |
| Availability | Yes | Yes |

**Monitoring components:**

- Prometheus: Metrics collection and storage.
- Node Exporter: Linux server metrics.
- Grafana: Dashboard visualization.

## Project Deployment Workflow

```text
          Developer
              |
              v
          GitHub Repo
              |
              v
            Jenkins
              |
        Build Docker Images
              |
              v
           Docker Hub
              |
              v
      AWS Systems Manager
              |
              v
        Application EC2
          /         \
         v           v
     Frontend      Backend
     Container    Container
                       |
                       v
                   Amazon RDS
                    MySQL

       Monitoring:
       Node Exporter
              |
              v
          Prometheus
              |
              v
            Grafana
```

## Key DevOps Concepts Implemented

- AWS cloud infrastructure setup
- VPC and subnet configuration
- Public and private network architecture
- EC2 instance provisioning
- Security Group configuration
- Amazon RDS database connectivity
- Docker image creation and container management
- Docker Hub integration
- Jenkins CI/CD pipeline
- Automated deployment using AWS Systems Manager
- Prometheus metrics collection
- Grafana dashboard creation
- Linux server administration
- Application health checks

## Repository Structure

```text
AWS-Based-Three-Tier-Web-Application-Deployment/
│
├── backend/
│   ├── configs/
│   ├── controllers/
│   ├── routes/
│   ├── utils/
│   ├── app.js
│   ├── server.js
│   ├── db.sql
│   └── package.json
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.ts
│
├── Jenkinsfile
└── README.md
```

## Learning Outcomes

Through this hands-on project, I gained practical experience in:

- Deploying a multi-tier application on AWS.
- Understanding AWS networking and security.
- Containerizing frontend and backend applications.
- Automating application deployment using Jenkins.
- Integrating GitHub, Jenkins and Docker Hub.
- Deploying application updates through AWS Systems Manager.
- Monitoring Linux infrastructure using Prometheus and Grafana.

## Future Enhancements

- Configure automated alerting using Grafana.
- Implement HTTPS with a custom domain and SSL certificate.
- Add application-level health monitoring.
- Improve deployment rollback and failure handling.
- Explore infrastructure automation using Terraform.
- Implement advanced monitoring and logging.

## Author

**Tushar Bhendarkar**

DevOps | AWS Cloud | Linux | Docker | Jenkins | CI/CD | Prometheus | Grafana

GitHub: https://github.com/tusharbhendarkar30

---

*This project is developed for hands-on learning and demonstration of AWS and DevOps practices. AWS resources and configurations may be modified or removed after testing.*
The original three-tier web application source code was obtained from a publicly available GitHub repository and used as the application base for this project.



