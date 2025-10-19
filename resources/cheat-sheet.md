# K3s Cheat Sheet

## Quick Reference for K3s Commands and Operations

### Installation

```bash
# Install K3s server
curl -sfL https://get.k3s.io | sh -

# Install specific version
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.27.4+k3s1 sh -

# Install without Traefik
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="--disable traefik" sh -

# Install K3s agent
curl -sfL https://get.k3s.io | K3S_URL=https://server:6443 K3S_TOKEN=<token> sh -

# Uninstall K3s server
/usr/local/bin/k3s-uninstall.sh

# Uninstall K3s agent
/usr/local/bin/k3s-agent-uninstall.sh
```

### Service Management

```bash
# Start K3s
sudo systemctl start k3s

# Stop K3s
sudo systemctl stop k3s

# Restart K3s
sudo systemctl restart k3s

# Check status
sudo systemctl status k3s

# Enable at boot
sudo systemctl enable k3s

# View logs
sudo journalctl -u k3s -f

# View logs (last 100 lines)
sudo journalctl -u k3s -n 100 --no-pager
```

### kubectl Configuration

```bash
# Copy kubeconfig for regular user
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config

# Set kubeconfig environment variable
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml

# Use k3s kubectl
sudo k3s kubectl get nodes
```

### Cluster Information

```bash
# Get cluster info
kubectl cluster-info

# Get nodes
kubectl get nodes
kubectl get nodes -o wide

# Get node details
kubectl describe node <node-name>

# Get K3s version
k3s --version

# Get server token (for adding agents)
sudo cat /var/lib/rancher/k3s/server/node-token

# Get kubeconfig
sudo cat /etc/rancher/k3s/k3s.yaml
```

### Pods

```bash
# List all pods
kubectl get pods -A

# List pods in namespace
kubectl get pods -n <namespace>

# Get pod details
kubectl describe pod <pod-name> -n <namespace>

# Get pod logs
kubectl logs <pod-name> -n <namespace>

# Follow logs
kubectl logs -f <pod-name> -n <namespace>

# Execute command in pod
kubectl exec -it <pod-name> -n <namespace> -- /bin/sh

# Delete pod
kubectl delete pod <pod-name> -n <namespace>

# Get pod with labels
kubectl get pods -l app=nginx

# Watch pods
kubectl get pods -w
```

### Deployments

```bash
# Create deployment
kubectl create deployment nginx --image=nginx

# Get deployments
kubectl get deployments
kubectl get deploy

# Scale deployment
kubectl scale deployment nginx --replicas=3

# Update image
kubectl set image deployment/nginx nginx=nginx:1.21

# Rollout status
kubectl rollout status deployment/nginx

# Rollout history
kubectl rollout history deployment/nginx

# Rollback
kubectl rollout undo deployment/nginx

# Delete deployment
kubectl delete deployment nginx
```

### Services

```bash
# Expose deployment
kubectl expose deployment nginx --port=80 --type=NodePort

# Get services
kubectl get services
kubectl get svc

# Get service details
kubectl describe service nginx

# Delete service
kubectl delete service nginx

# Port forward
kubectl port-forward service/nginx 8080:80
```

### Namespaces

```bash
# List namespaces
kubectl get namespaces
kubectl get ns

# Create namespace
kubectl create namespace myapp

# Delete namespace
kubectl delete namespace myapp

# Set default namespace
kubectl config set-context --current --namespace=myapp

# Get all resources in namespace
kubectl get all -n myapp
```

### ConfigMaps and Secrets

```bash
# Create ConfigMap
kubectl create configmap myconfig --from-literal=key=value

# Create ConfigMap from file
kubectl create configmap myconfig --from-file=config.yaml

# Get ConfigMaps
kubectl get configmaps
kubectl get cm

# Create Secret
kubectl create secret generic mysecret --from-literal=password=secret123

# Get Secrets
kubectl get secrets

# Decode secret
kubectl get secret mysecret -o jsonpath='{.data.password}' | base64 -d
```

### Persistent Volumes

```bash
# Get storage classes
kubectl get storageclass
kubectl get sc

# Get persistent volumes
kubectl get persistentvolumes
kubectl get pv

# Get persistent volume claims
kubectl get persistentvolumeclaims
kubectl get pvc

# Describe PVC
kubectl describe pvc <pvc-name>
```

### Ingress

```bash
# Get ingress
kubectl get ingress
kubectl get ing

# Describe ingress
kubectl describe ingress <ingress-name>

# Get Traefik dashboard
kubectl port-forward -n kube-system \
  $(kubectl get pods -n kube-system -l app.kubernetes.io/name=traefik -o name) 9000:9000
# Access: http://localhost:9000/dashboard/
```

### Labels and Selectors

```bash
# Add label
kubectl label pod <pod-name> env=prod

# Remove label
kubectl label pod <pod-name> env-

# Get pods by label
kubectl get pods -l env=prod

# Get pods with multiple labels
kubectl get pods -l 'env=prod,tier=frontend'
```

### Resource Management

```bash
# Get resource usage
kubectl top nodes
kubectl top pods

# Describe resource quotas
kubectl describe resourcequota

# Get limit ranges
kubectl get limitrange
```

### Troubleshooting

```bash
# Get events
kubectl get events --sort-by='.lastTimestamp'

# Get events in namespace
kubectl get events -n <namespace>

# Debug pod
kubectl debug <pod-name> -it --image=busybox

# Run temporary pod
kubectl run -it --rm debug --image=busybox --restart=Never -- sh

# Check cluster component status
kubectl get componentstatuses
kubectl get cs

# Get API resources
kubectl api-resources

# Explain resource
kubectl explain pod
kubectl explain pod.spec.containers
```

### YAML Manipulation

```bash
# Get YAML
kubectl get pod <pod-name> -o yaml

# Get JSON
kubectl get pod <pod-name> -o json

# Apply from file
kubectl apply -f deployment.yaml

# Apply from URL
kubectl apply -f https://example.com/manifest.yaml

# Delete from file
kubectl delete -f deployment.yaml

# Dry run
kubectl apply -f deployment.yaml --dry-run=client

# Validate YAML
kubectl apply -f deployment.yaml --dry-run=server
```

### Context and Configuration

```bash
# Get contexts
kubectl config get-contexts

# Switch context
kubectl config use-context <context-name>

# Get current context
kubectl config current-context

# View kubeconfig
kubectl config view

# Set namespace in context
kubectl config set-context --current --namespace=myapp
```

### k3d Specific (For Docker-based K3s)

```bash
# Create cluster
k3d cluster create mycluster

# Create with options
k3d cluster create mycluster --agents 3 --port "8080:80@loadbalancer"

# List clusters
k3d cluster list

# Start/Stop cluster
k3d cluster start mycluster
k3d cluster stop mycluster

# Delete cluster
k3d cluster delete mycluster

# Get kubeconfig
k3d kubeconfig get mycluster

# Import image
k3d image import myimage:latest -c mycluster
```

### K3s Server Options

```bash
# Common server flags
--disable traefik                    # Disable Traefik
--disable servicelb                  # Disable ServiceLB
--disable metrics-server             # Disable metrics server
--write-kubeconfig-mode "0644"       # Set kubeconfig permissions
--tls-san <ip>                       # Add TLS SAN
--cluster-init                       # Initialize HA cluster
--server https://server:6443         # Join existing server
--datastore-endpoint "mysql://..."   # Use external database
--node-name <name>                   # Set node name
--node-label <key=value>             # Add node label
--kubelet-arg <arg>                  # Pass arg to kubelet
```

### Quick Deployment Templates

#### Nginx Deployment
```bash
kubectl create deployment nginx --image=nginx:latest --replicas=3
kubectl expose deployment nginx --port=80 --type=LoadBalancer
```

#### MySQL with PVC
```bash
kubectl create -f - <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql
spec:
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        env:
        - name: MYSQL_ROOT_PASSWORD
          value: password
        volumeMounts:
        - name: mysql-storage
          mountPath: /var/lib/mysql
      volumes:
      - name: mysql-storage
        persistentVolumeClaim:
          claimName: mysql-pvc
EOF
```

### Useful Aliases

```bash
# Add to ~/.bashrc or ~/.zshrc
alias k='kubectl'
alias kgp='kubectl get pods'
alias kgpa='kubectl get pods -A'
alias kgs='kubectl get svc'
alias kgn='kubectl get nodes'
alias kdp='kubectl describe pod'
alias kds='kubectl describe service'
alias kl='kubectl logs'
alias klf='kubectl logs -f'
alias kex='kubectl exec -it'
alias kaf='kubectl apply -f'
alias kdf='kubectl delete -f'
```

### Common JSONPath Queries

```bash
# Get pod IPs
kubectl get pods -o jsonpath='{.items[*].status.podIP}'

# Get node names
kubectl get nodes -o jsonpath='{.items[*].metadata.name}'

# Get image names from pods
kubectl get pods -o jsonpath='{.items[*].spec.containers[*].image}'

# Get service NodePorts
kubectl get svc -o jsonpath='{.items[*].spec.ports[*].nodePort}'

# Get PVC status
kubectl get pvc -o jsonpath='{.items[*].status.phase}'
```

### Performance Tips

```bash
# Use --cache for large clusters
kubectl get pods --cache=true

# Limit output
kubectl get pods --limit=20

# Use field selectors
kubectl get pods --field-selector=status.phase=Running

# Use label selectors efficiently
kubectl get pods -l 'env in (prod,staging)'
```

### Security Commands

```bash
# Check RBAC permissions
kubectl auth can-i create pods
kubectl auth can-i '*' '*'

# Get service accounts
kubectl get serviceaccounts

# Get roles and role bindings
kubectl get roles
kubectl get rolebindings

# Get cluster roles
kubectl get clusterroles
kubectl get clusterrolebindings

# Check pod security
kubectl get psp  # PodSecurityPolicy (deprecated)
```

### Backup and Restore

```bash
# Backup all resources
kubectl get all --all-namespaces -o yaml > backup.yaml

# Backup K3s data (server)
sudo cp -r /var/lib/rancher/k3s /backup/k3s-$(date +%Y%m%d)

# Backup specific namespace
kubectl get all -n myapp -o yaml > myapp-backup.yaml

# Restore from backup
kubectl apply -f backup.yaml
```

### Network Commands

```bash
# Get all services with endpoints
kubectl get endpoints

# Test DNS
kubectl run -it --rm debug --image=busybox --restart=Never -- nslookup kubernetes

# Test connectivity
kubectl run -it --rm debug --image=nicolaka/netshoot --restart=Never -- bash

# Port forward multiple ports
kubectl port-forward pod/myapp 8080:80 8443:443
```

### Maintenance

```bash
# Drain node
kubectl drain <node-name> --ignore-daemonsets

# Cordon node (mark unschedulable)
kubectl cordon <node-name>

# Uncordon node
kubectl uncordon <node-name>

# Delete failed pods
kubectl delete pods --field-selector=status.phase=Failed -A

# Force delete pod
kubectl delete pod <pod-name> --grace-period=0 --force
```

## Tips and Tricks

1. **Use short names**: `po` for pods, `svc` for services, `deploy` for deployments
2. **Use `-o wide`**: Get more information
3. **Use `-w`**: Watch resources in real-time
4. **Use `--dry-run=client -o yaml`**: Generate YAML templates
5. **Use `kubectl diff`**: Preview changes before applying
6. **Use `kubectl explain`**: Get documentation for resources
7. **Set aliases**: Save time with common commands
8. **Use tab completion**: Enable kubectl autocomplete

## Installation of kubectl autocomplete

```bash
# Bash
echo 'source <(kubectl completion bash)' >>~/.bashrc
echo 'alias k=kubectl' >>~/.bashrc
echo 'complete -F __start_kubectl k' >>~/.bashrc

# Zsh
echo 'source <(kubectl completion zsh)' >>~/.zshrc
echo 'alias k=kubectl' >>~/.zshrc
echo 'complete -F __start_kubectl k' >>~/.zshrc
```

---

**Pro Tip**: Keep this cheat sheet handy and refer to it while working with K3s. Practice makes perfect!
