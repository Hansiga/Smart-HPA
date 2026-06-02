# 🚀 Priority-Aware Smart HPA for Kubernetes

## 📖 Project Overview

Priority-Aware Smart HPA is a Java Spring Boot project that demonstrates custom autoscaling in Kubernetes.

The project contains three microservices:

- Order Service (High Priority)
- Payment Service (Medium Priority)
- Notification Service (Low Priority)

A custom Smart HPA Controller monitors service load and automatically scales applications based on their priority level.

The goal of this project is to understand Kubernetes autoscaling, Docker containerization, microservices architecture, and monitoring tools.

<img width="1672" height="941" alt="ChatGPT Image Jun 2, 2026, 10_40_32 AM" src="https://github.com/user-attachments/assets/90204046-86f1-4b53-9d23-085ce5122024" />


---

## ✨ Features

- Custom autoscaling controller
- Priority-based scaling strategy
- Kubernetes deployment
- Docker containerization
- REST API development
- Service monitoring dashboard
- Automated scaling decisions
- Prometheus monitoring

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| Java 17 | Backend Development |
| Spring Boot | REST APIs |
| Maven | Build Tool |
| Docker | Containerization |
| Kubernetes | Container Orchestration |
| Jenkins | CI/CD Pipeline |
| Prometheus | Monitoring |
| Postman | API Testing |
| Thymeleaf | Dashboard UI |

---

## 🏗️ Project Architecture

```text
User
  |
  v
Smart HPA Controller
  |
  +----> Order Service
  |
  +----> Payment Service
  |
  +----> Notification Service
  |
  v
Kubernetes Cluster
```

The controller checks service load and scales applications according to their priority.

---

## 📁 Folder Structure

```text
project-root/
│
├── order-service/
├── payment-service/
├── notification-service/
├── smart-hpa-controller/
└── k8s/
```

---

## 🔗 API Endpoints

### Smart HPA Controller

| Method | Endpoint | Description |
|----------|-----------|-------------|
| POST | /smart-scale | Trigger smart scaling |
| POST | /scale/{deployment}/{replicas} | Manual scaling |
| GET | /dashboard | View dashboard |

### Order Service

- GET /order/health
- GET /order/load

### Payment Service

- GET /payment/health
- GET /payment/load

### Notification Service

- GET /notify/health

---

## ⚙️ Prerequisites

- Java 17
- Maven
- Docker
- Kubernetes / Minikube
- kubectl

---

## 🚀 Setup & Run

### Clone Repository

```bash
git clone <repository-url>
cd project-name
```

### Build Services

```bash
cd order-service
./mvnw clean package

cd ../payment-service
./mvnw clean package

cd ../notification-service
./mvnw clean package
```

### Build Controller

```bash
cd smart-hpa-controller
mvn clean package
```

### Run Applications

```bash
java -jar target/*.jar
```

### Deploy to Kubernetes

```bash
kubectl apply -f k8s/
```

---

# 🖼️ Project Screenshots

## ☸️ Kubernetes Cluster

Shows running pods and autoscaling configuration.

<img src="https://github.com/user-attachments/assets/508d6a43-9794-41c7-aa38-a5c6ff0736ed"/>

---


## 🐳 Docker

Docker containers running successfully.

<img src="https://github.com/user-attachments/assets/1a19e080-329e-4602-b71c-c814846a2207"/>

---

## 🔄 Jenkins Pipeline

Automated build and deployment process.

<img src="https://github.com/user-attachments/assets/718eb1ab-e47a-4b41-98c4-e2d8746cfdec"/>

---

## 📬 Postman Testing

API testing and endpoint verification.

<img src="https://github.com/user-attachments/assets/9fb8e307-eaf5-47fd-a1d0-34be7850479e"/>

---

## 📈 Prometheus Monitoring

Application metrics and monitoring dashboard.

<img src="https://github.com/user-attachments/assets/38b41f8a-6153-40aa-93aa-fb126d4c9cc8"/>

---

## 📚 What I Learned

- Spring Boot REST API Development
- Docker Containerization
- Kubernetes Deployments
- Horizontal Pod Autoscaling
- Jenkins CI/CD
- Prometheus Monitoring
- Microservices Architecture

---

## 🔮 Future Improvements

- Integrate real Kubernetes Metrics API
- Add Grafana dashboards
- Add authentication and authorization
- Support dynamic priority configuration
- Improve monitoring and alerting

---
