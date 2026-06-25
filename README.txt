# TP CI/CD DevOps — GitLab, Kubernetes, Trivy, HPA & Canary Release

## Prérequis

- Docker Desktop avec Kubernetes activé
- kubectl installé
- GitLab account avec un projet créé

---

## Étape 1 — Cloner le projet

```bash
git clone https://github.com/moisawade/html5up-forty.git
cd html5up-forty
```

---

## Étape 2 — Dockerfile

Créer un fichier `Dockerfile` à la racine du projet :

```dockerfile
FROM nginx:alpine3.23

COPY . /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

---

## Étape 3 — Build et test en local

```bash
# Build de l'image
docker build -t myapp:latest .

# Test rapide en local
docker run -d -p 8080:80 myapp:latest

# Ouvrir http://localhost:8080 dans le navigateur
```

---

## Étape 4 — Structure des fichiers Kubernetes

```
k8s/
├── deployment.yaml
├── deployment-canary.yaml
├── service.yaml
└── hpa.yaml
```

### k8s/deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
      version: stable
  template:
    metadata:
      labels:
        app: myapp
        version: stable
    spec:
      containers:
        - name: myapp
          image: myapp:latest
          imagePullPolicy: Never
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "250m"
              memory: "256Mi"
```

### k8s/deployment-canary.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: myapp
      version: canary
  template:
    metadata:
      labels:
        app: myapp
        version: canary
    spec:
      containers:
        - name: myapp
          image: myapp:canary
          imagePullPolicy: Never
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "250m"
              memory: "256Mi"
```

### k8s/service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  selector:
    app: myapp
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: NodePort
```

### k8s/hpa.yaml

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: myapp-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 70
```

---

## Étape 5 — Déploiement sur Kubernetes local

```bash
# Appliquer tous les fichiers d'un coup
kubectl apply -f k8s/

# Vérifier les pods
kubectl get pods

# Vérifier les deployments
kubectl get deployments

# Vérifier les services
kubectl get services

# Récupérer le port NodePort exposé
kubectl get service myapp-service
```

Ouvrir `http://localhost:<NODE_PORT>` dans le navigateur.

---

## Étape 6 — Pipeline GitLab CI/CD

Créer un fichier `.gitlab-ci.yml` à la racine :

```yaml
stages:
  - build
  - trivy_scan
  - push
  - deploy

variables:
  IMAGE_TAG: $CI_REGISTRY_IMAGE:$CI_COMMIT_REF_NAME

build:
  stage: build
  image: docker:latest
  services:
    - docker:dind
  script:
    - docker build -t $IMAGE_TAG .

trivy_scan:
  stage: trivy_scan
  image: aquasec/trivy:latest
  script:
    - trivy image --exit-code 0 --severity HIGH,CRITICAL $IMAGE_TAG

push:
  stage: push
  image: docker:latest
  services:
    - docker:dind
  script:
    - echo $CI_REGISTRY_PASSWORD | docker login $CI_REGISTRY -u $CI_REGISTRY_USER --password-stdin
    - docker push $IMAGE_TAG

deploy:
  stage: deploy
  image: bitnami/kubectl:latest
  script:
    - kubectl apply -f k8s/deployment.yaml
    - kubectl apply -f k8s/service.yaml
```

---

## Étape 7 — Scan de sécurité Trivy (en local)

```bash
# Scanner l'image localement
trivy image myapp:latest

# Scanner avec seuil de sévérité
trivy image --severity HIGH,CRITICAL myapp:latest
```

---

## Étape 8 — Canary Release

```bash
# Déployer la version canary
kubectl apply -f k8s/deployment-canary.yaml

# Vérifier la répartition (stable: 2 pods, canary: 1 pod = ~33% canary)
kubectl get pods -l app=myapp

# Supprimer le canary après validation
kubectl delete -f k8s/deployment-canary.yaml
```

---

## Étape 9 — Auto-scaling HPA

```bash
# Appliquer le HPA
kubectl apply -f k8s/hpa.yaml

# Vérifier le statut du HPA
kubectl get hpa

# Surveiller en temps réel
kubectl get hpa -w
```

---

## Commandes utiles

```bash
# Voir les logs d'un pod
kubectl logs <nom-du-pod>

# Décrire un pod (debug)
kubectl describe pod <nom-du-pod>

# Supprimer tous les déploiements du TP
kubectl delete -f k8s/

# Voir toutes les ressources
kubectl get all
```