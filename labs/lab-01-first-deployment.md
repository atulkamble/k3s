# Lab 1: Deploy Your First Application on K3s

## Objective

Deploy a complete web application stack on K3s, including a web server, database, and configure networking and storage.

## Prerequisites

- K3s cluster running (any platform)
- kubectl configured
- Basic understanding of Kubernetes concepts

## Lab Duration

30-45 minutes

## Architecture

```
┌─────────────────────────────────────────┐
│           K3s Cluster                   │
├─────────────────────────────────────────┤
│                                         │
│  ┌──────────────┐    ┌──────────────┐  │
│  │  Frontend    │───►│   Backend    │  │
│  │  (Nginx)     │    │  (Node.js)   │  │
│  │  Port: 80    │    │  Port: 3000  │  │
│  └──────────────┘    └──────┬───────┘  │
│         ▲                    │          │
│         │                    ▼          │
│         │            ┌──────────────┐  │
│    Ingress          │   Database    │  │
│                     │   (MongoDB)   │  │
│                     │   Port: 27017 │  │
│                     └──────────────┘  │
│                            │           │
│                     PersistentVolume   │
└─────────────────────────────────────────┘
```

## Step 1: Verify Cluster

```bash
# Check cluster status
kubectl get nodes

# Check system pods
kubectl get pods -n kube-system

# Check available storage classes
kubectl get storageclass

# Expected output:
# NAME                   PROVISIONER             RECLAIMPOLICY
# local-path (default)   rancher.io/local-path   Delete
```

## Step 2: Create Namespace

```bash
# Create namespace for our application
kubectl create namespace webapp

# Set as default namespace (optional)
kubectl config set-context --current --namespace=webapp

# Verify
kubectl get namespace webapp
```

## Step 3: Deploy MongoDB Database

### Create Persistent Volume Claim

```bash
kubectl apply -f - <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mongodb-pvc
  namespace: webapp
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
  storageClassName: local-path
EOF
```

### Deploy MongoDB

```bash
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongodb
  namespace: webapp
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mongodb
  template:
    metadata:
      labels:
        app: mongodb
    spec:
      containers:
      - name: mongodb
        image: mongo:6.0
        ports:
        - containerPort: 27017
        env:
        - name: MONGO_INITDB_ROOT_USERNAME
          value: admin
        - name: MONGO_INITDB_ROOT_PASSWORD
          value: password123
        volumeMounts:
        - name: mongodb-storage
          mountPath: /data/db
      volumes:
      - name: mongodb-storage
        persistentVolumeClaim:
          claimName: mongodb-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: mongodb
  namespace: webapp
spec:
  selector:
    app: mongodb
  ports:
  - port: 27017
    targetPort: 27017
  type: ClusterIP
EOF
```

### Verify MongoDB

```bash
# Check deployment
kubectl get deployment mongodb -n webapp

# Check pods
kubectl get pods -n webapp -l app=mongodb

# Check service
kubectl get svc mongodb -n webapp

# Check PVC
kubectl get pvc mongodb-pvc -n webapp

# Wait for pod to be ready
kubectl wait --for=condition=ready pod -l app=mongodb -n webapp --timeout=120s
```

## Step 4: Deploy Backend API

```bash
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: webapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: nginx:alpine  # Replace with your Node.js app
        ports:
        - containerPort: 80
        env:
        - name: MONGODB_URI
          value: mongodb://admin:password123@mongodb:27017/mydb?authSource=admin
        - name: PORT
          value: "80"
---
apiVersion: v1
kind: Service
metadata:
  name: backend
  namespace: webapp
spec:
  selector:
    app: backend
  ports:
  - port: 3000
    targetPort: 80
  type: ClusterIP
EOF
```

### Verify Backend

```bash
# Check deployment
kubectl get deployment backend -n webapp

# Check pods
kubectl get pods -n webapp -l app=backend

# Check service
kubectl get svc backend -n webapp

# Test connectivity to MongoDB from backend
kubectl exec -it deployment/backend -n webapp -- sh -c "nc -zv mongodb 27017"
```

## Step 5: Deploy Frontend

```bash
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: webapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: frontend
        image: nginxdemos/hello:latest
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: frontend
  namespace: webapp
spec:
  selector:
    app: frontend
  ports:
  - port: 80
    targetPort: 80
  type: ClusterIP
EOF
```

## Step 6: Configure Ingress

```bash
kubectl apply -f - <<EOF
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: webapp-ingress
  namespace: webapp
  annotations:
    traefik.ingress.kubernetes.io/router.entrypoints: web
spec:
  rules:
  - host: webapp.local
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: backend
            port:
              number: 3000
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend
            port:
              number: 80
EOF
```

### Configure Local DNS

```bash
# Get node IP
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')

# Add to /etc/hosts (requires sudo)
echo "$NODE_IP webapp.local" | sudo tee -a /etc/hosts

# For macOS/Windows with k3d, use localhost
# echo "127.0.0.1 webapp.local" | sudo tee -a /etc/hosts
```

## Step 7: Test the Application

```bash
# Check all resources
kubectl get all -n webapp

# Check ingress
kubectl get ingress -n webapp

# Test frontend
curl http://webapp.local

# Test API endpoint
curl http://webapp.local/api

# Access in browser
# Open: http://webapp.local
```

## Step 8: Scale the Application

```bash
# Scale frontend
kubectl scale deployment frontend --replicas=3 -n webapp

# Scale backend
kubectl scale deployment backend --replicas=3 -n webapp

# Check pods
kubectl get pods -n webapp

# Watch pods
kubectl get pods -n webapp -w
```

## Step 9: Monitor the Application

```bash
# View logs from frontend
kubectl logs -l app=frontend -n webapp --tail=50

# View logs from backend
kubectl logs -l app=backend -n webapp --tail=50

# View logs from MongoDB
kubectl logs -l app=mongodb -n webapp --tail=50

# Follow logs in real-time
kubectl logs -f deployment/frontend -n webapp

# Check resource usage
kubectl top pods -n webapp
kubectl top nodes
```

## Step 10: Update the Application

```bash
# Update frontend image (example)
kubectl set image deployment/frontend frontend=nginxdemos/hello:0.3 -n webapp

# Watch rollout status
kubectl rollout status deployment/frontend -n webapp

# Check rollout history
kubectl rollout history deployment/frontend -n webapp

# Rollback if needed
kubectl rollout undo deployment/frontend -n webapp
```

## Step 11: Configure Health Checks

```bash
# Add liveness and readiness probes to backend
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: webapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: nginx:alpine
        ports:
        - containerPort: 80
        env:
        - name: MONGODB_URI
          value: mongodb://admin:password123@mongodb:27017/mydb?authSource=admin
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
EOF
```

## Step 12: Add Resource Limits

```bash
# Add resource requests and limits
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: webapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: frontend
        image: nginxdemos/hello:latest
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "128Mi"
            cpu: "200m"
EOF
```

## Troubleshooting

### Pods Not Starting

```bash
# Describe pod to see events
kubectl describe pod <pod-name> -n webapp

# Check events
kubectl get events -n webapp --sort-by='.lastTimestamp'

# Check logs
kubectl logs <pod-name> -n webapp
```

### Ingress Not Working

```bash
# Check ingress status
kubectl get ingress -n webapp
kubectl describe ingress webapp-ingress -n webapp

# Check Traefik logs
kubectl logs -n kube-system -l app.kubernetes.io/name=traefik

# Verify DNS
nslookup webapp.local
```

### Database Connection Issues

```bash
# Test MongoDB connectivity
kubectl exec -it deployment/backend -n webapp -- sh
# Inside pod:
# nc -zv mongodb 27017
# exit

# Check MongoDB logs
kubectl logs -l app=mongodb -n webapp

# Verify service
kubectl get svc mongodb -n webapp
kubectl get endpoints mongodb -n webapp
```

## Cleanup

```bash
# Delete all resources in namespace
kubectl delete namespace webapp

# Or delete individual resources
kubectl delete deployment frontend backend mongodb -n webapp
kubectl delete service frontend backend mongodb -n webapp
kubectl delete ingress webapp-ingress -n webapp
kubectl delete pvc mongodb-pvc -n webapp

# Remove from /etc/hosts
sudo sed -i '/webapp.local/d' /etc/hosts
```

## Bonus Challenges

### Challenge 1: Add SSL/TLS
Configure Let's Encrypt certificates for your ingress

### Challenge 2: Add ConfigMap
Extract configuration to ConfigMaps and Secrets

### Challenge 3: Add Horizontal Pod Autoscaler
Configure HPA based on CPU usage

### Challenge 4: Add Network Policies
Implement network policies to restrict traffic

### Challenge 5: Multi-Environment Setup
Create dev, staging, and prod namespaces

## Key Takeaways

✅ Created multi-tier application with database
✅ Configured persistent storage
✅ Set up ingress for external access
✅ Implemented scaling and updates
✅ Added health checks and resource limits
✅ Learned troubleshooting techniques

## Next Steps

- Complete Lab 2: Multi-Tier Application Deployment
- Learn about StatefulSets for database clustering
- Explore Helm for package management
- Implement monitoring with Prometheus

## Additional Resources

- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [K3s Traefik Configuration](https://docs.k3s.io/networking#traefik-ingress-controller)
