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
- **Load Balancing:** Application Load Balancer (
