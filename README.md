# TP 33 : Déploiement d'une application Spring Boot sur Kubernetes

## 1. Build JAR & Image Docker dans Minikube
```bash
./mvnw clean package -DskipTests
minikube start
eval $(minikube docker-env)
docker build -t demo-k8s:1.0.0 .
```

## 2. Déploiement Kubernetes (`lab-k8s`)
```bash
kubectl create namespace lab-k8s
kubectl apply -f k8s/k8s-configmap.yaml
kubectl apply -f k8s/k8s-deployment.yaml
kubectl apply -f k8s/k8s-service.yaml
kubectl get pods -n lab-k8s
kubectl get svc -n lab-k8s
```
Accès : `http://$(minikube ip):30080/api/hello`

## Capture d'écran d'exécution

Commande exécutée : `.\mvnw.cmd test && .\mvnw.cmd -DskipTests package`

![Capture d'exécution - tp33-micro](screenshots/execution.png)
