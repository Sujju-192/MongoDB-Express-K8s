# Kubernetes MongoDB + Mongo Express Deployment 🚀

A Kubernetes-based project that deploys **MongoDB** and **Mongo Express** on a local **Minikube cluster**. The project demonstrates container orchestration concepts such as Deployments, Services, ConfigMaps, Secrets, and service communication inside a Kubernetes cluster.

---

## 📌 Project Overview

This project was built while learning Kubernetes and focuses on understanding:

- Kubernetes architecture and components
- Deployments and Pods
- Services (ClusterIP & LoadBalancer)
- ConfigMaps and Secrets
- Internal communication between applications
- Exposing applications externally
- Working with Minikube and kubectl
- Debugging and troubleshooting Kubernetes resources

---

## 🛠 Tech Stack

| Technology | Purpose |
|------------|----------|
| Kubernetes | Container orchestration |
| Minikube | Local Kubernetes cluster |
| kubectl | Kubernetes CLI |
| MongoDB | Database |
| Mongo Express | Database management UI |
| Docker | Container runtime |

---

## 📂 Project Structure

```text
k8s-mongodb-mongoexpress/
│
├── k8s-configuration/
│   ├── mongo-secret.yml
│   ├── mongo-configmap.yml
│   ├── mongodb.yml
│   └── mongo-express.yml
│
├── screenshots/
│   ├── mongo-express-ui.png
│   └── architecture.png
│
└── README.md
```

---

## ⚙ Kubernetes Components Used

| Component | Purpose |
|-----------|----------|
| Deployment | Manages pods and replicas |
| Service | Provides networking access |
| ConfigMap | Stores application configuration |
| Secret | Stores sensitive credentials |
| Pod | Smallest deployable unit |
| LoadBalancer | Exposes app externally |

---

## 🏗 Architecture

```text
Browser
   ↓
Mongo Express Service (LoadBalancer)
   ↓
Mongo Express Pod
   ↓
MongoDB Service (ClusterIP)
   ↓
MongoDB Pod
```

---

## 🚀 Setup and Run

### Start Minikube

```bash
minikube start
```

### Verify cluster status

```bash
kubectl get nodes
```

Expected output:

```bash
NAME       STATUS   ROLES           AGE
minikube   Ready    control-plane   1d
```

---

## Apply Kubernetes configurations

### Create Secret

```bash
kubectl apply -f mongo-secret.yml
```

### Create ConfigMap

```bash
kubectl apply -f mongo-configmap.yml
```

### Deploy MongoDB

```bash
kubectl apply -f mongodb.yml
```

### Deploy Mongo Express

```bash
kubectl apply -f mongo-express.yml
```

---

## Verify Deployments

Check pods:

```bash
kubectl get pods
```

Check services:

```bash
kubectl get services
```

Check deployments:

```bash
kubectl get deployments
```

---

## Access Mongo Express

Run:

```bash
minikube service mongo-express-service
```

This opens a browser URL similar to:

```text
http://127.0.0.1:49707
```

Default login:

```text
Username: admin
Password: pass
```

---

## 📸 Project Screenshots

### Mongo Express Dashboard

![Mongo Express UI](screenshots/mongo-express-ui.png)

### Kubernetes Architecture

![Architecture](screenshots/architecture.png)

---

## Useful kubectl Commands

### Get all resources

```bash
kubectl get all
```

### Describe pod

```bash
kubectl describe pod <pod-name>
```

### Check logs

```bash
kubectl logs <pod-name>
```

### Execute inside container

```bash
kubectl exec -it <pod-name> -- bash
```

### Delete deployment

```bash
kubectl delete deployment <deployment-name>
```

---

## Problems Faced & Fixes

### Issue: YAML validation error

Error:

```bash
unknown field valueFrom.key
unknown field valueFrom.name
```

Cause:

Incorrect indentation under `secretKeyRef`.

Solution:

```yaml
valueFrom:
  secretKeyRef:
    name: mongodb-secret
    key: mongo-root-username
```

---

### Issue: LoadBalancer EXTERNAL-IP showing pending

Error:

```bash
EXTERNAL-IP <pending>
```

Cause:

Minikube does not automatically provide cloud load balancers.

Solution:

```bash
minikube service mongo-express-service
```

or:

```bash
minikube tunnel
```

---

## Learning Outcomes

Through this project I learned:

- Kubernetes resource creation
- Pod and Service communication
- Configuration management using ConfigMaps
- Secure data storage using Secrets
- Service exposure techniques
- Debugging Kubernetes applications
- Working with kubectl and Minikube

---

## Future Improvements

- Add Ingress Controller
- Deploy on cloud Kubernetes (AWS EKS/GKE)
- Add Persistent Volumes
- Add Helm charts
- Implement CI/CD pipeline using GitHub Actions

---

## 👨‍💻 Author

Suraj Das

GitHub: https://github.com/yourusername
