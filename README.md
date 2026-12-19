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


## Captures d'écran d'exécution

### 1. Endpoints `/api/hello` et `/actuator/health` (`:8080`)
![Endpoints `/api/hello` et `/actuator/health` (`:8080`)](screenshots/01-api-hello-actuator-live.png)

### 2. Manifests Kubernetes (`ConfigMap`, `Deployment`, `Service`)
![Manifests Kubernetes (`ConfigMap`, `Deployment`, `Service`)](screenshots/02-manifests-kubernetes.png)

### 3. Build JAR & tests Spring Boot (`demo-k8s`)
![Build JAR & tests Spring Boot (`demo-k8s`)](screenshots/03-build-jar-et-tests.png)
