# 🚀 K3s Course (Multi‑Platform): macOS • Windows • Linux • AWS EC2 • Azure VM

**Audience:** DevOps/Cloud Engineers, SREs, Trainers

**Format:** Instructor‑led + hands‑on labs • 16–20 hours (4 half‑days or 2 full weekends)

**Outcomes:**

* Install and operate **K3s** on macOS, Windows, Linux, AWS EC2, and Azure VMs
* Build single‑node and **multi‑node (HA)** clusters with server/agent topology
* Use **kubectl**, **Helm**, **Ingress (Traefik)**, TLS (cert‑manager), **Storage** (local/Longhorn), and **Monitoring** (Prometheus/Grafana)
* Deploy microservices via CI/CD (GitHub Actions) and perform **backup/restore** (Velero)
* Troubleshoot nodes, pods, networking, storage, and upgrades

---

## 🗂️ Course Structure & Schedule (Suggested)

**Day 1 – Foundations**

1. K8s vs K3s architecture, components, CRI & CNI basics
2. K3s server/agent, embedded etcd/SQLite, Traefik, flannel
3. Install on **Linux (local VM)**; kubectl basics; Namespaces; RBAC

**Day 2 – Multi‑Platform Installs**
4. **macOS** via Colima/Lima (Linux VM) → K3s
5. **Windows 11** via WSL2 Ubuntu → K3s
6. **AWS EC2** (Ubuntu 22.04) → Single & multi‑node
7. **Azure VM** (Ubuntu 22.04) → Single & multi‑node

**Day 3 – Apps, Ingress, Storage**
8. Helm, sample app, Traefik Ingress, TLS with cert‑manager
9. Storage options: local‑path vs **Longhorn**; PV/PVC labs
10. Upgrades, backup/restore with Velero (S3/Azure Blob)

**Day 4 – Observability & CI/CD**
11. Prometheus + Grafana on K3s
12. GitHub Actions → build/push to registry → deploy to K3s
13. Troubleshooting playbook; hardening & cost tips in cloud

---

## 🧰 Prerequisites

* **General:** Basic Linux CLI, Docker/Container basics, Git/GitHub
* **macOS:** macOS 12+; Homebrew; 8 GB RAM minimum; **Colima** or **Lima**
* **Windows:** Windows 11; **WSL2** + Ubuntu 22.04; 8 GB RAM minimum
* **Linux:** Ubuntu 22.04/24.04 or Rocky 9
* **Cloud:** AWS account (EC2/VPC/SecurityGroups/KeyPair), Azure subscription (RG/VNet/NSG)

---

## 📦 Lab Repo Template (recommended)

```
k3s-course/
├─ 01-linux-install/
├─ 02-macos-colima/
├─ 03-windows-wsl2/
├─ 04-ec2/
├─ 05-azure-vm/
├─ 10-helm-app/
├─ 11-ingress-traefik-cert/
├─ 12-storage-longhorn/
├─ 13-monitoring/
├─ 14-ci-cd-github-actions/
└─ 15-backup-velero/
```

Include per‑module: `README.md`, scripts (`install.sh`, `cleanup.sh`), manifests (`k8s/`), and diagrams.

---

## 🔧 Install Quickstarts (per platform)

### A) Linux (Ubuntu 22.04/24.04)

```bash
# 1) Prep
sudo apt update -y && sudo apt install -y curl jq apt-transport-https
# 2) Install K3s server (single-node)
curl -sfL https://get.k3s.io | sh -
# 3) Verify
sudo kubectl get nodes -o wide
sudo systemctl status k3s
# 4) kubeconfig for local user
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
kubectl get ns
```

**Uninstall:** `sudo /usr/local/bin/k3s-uninstall.sh`

**Air‑gapped/NoTraefik example:**

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="--disable traefik" sh -
```

**Multi‑node (HA) outline:**

* Server 1 (with embedded etcd):

  ```bash
  curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="server --cluster-init" sh -
  ```
* Server 2..N (join):

  ```bash
  curl -sfL https://get.k3s.io | K3S_URL=https://<SERVER1_IP>:6443 \
  K3S_TOKEN=<cat /var/lib/rancher/k3s/server/node-token on Server1> \
  INSTALL_K3S_EXEC="server" sh -
  ```
* Agents (workers):

  ```bash
  curl -sfL https://get.k3s.io | K3S_URL=https://<ANY_SERVER_IP>:6443 \
  K3S_TOKEN=<same token> INSTALL_K3S_EXEC="agent" sh -
  ```

### B) macOS (via Colima → Linux VM → K3s)

```bash
# Install prerequisites
brew install colima kubectl helm jq
colima start --cpu 4 --memory 8 --disk 50
# Enter the Linux VM
colima ssh
# Inside VM (Alpine/Ubuntu depending on runtime)
curl -sfL https://get.k3s.io | sh -
sudo kubectl get nodes
# Copy kubeconfig back to macOS (optional)
exit
colima ssh 'sudo cat /etc/rancher/k3s/k3s.yaml' > ~/.kube/k3s-colima.yaml
# Replace server: 127.0.0.1 in kubeconfig to the VM IP
VMIP=$(colima ssh "ip -4 -brief a | awk '/eth|ens|enp/{print \$3}' | cut -d/ -f1 | head -1")
sed -i.bak "s/127.0.0.1/$VMIP/" ~/.kube/k3s-colima.yaml
export KUBECONFIG=~/.kube/k3s-colima.yaml
kubectl get nodes
```

**Stop/Cleanup:** `colima stop` / `colima delete` (inside VM: `k3s-uninstall.sh`)

*Alternative:* **Lima** with Ubuntu VM, same K3s commands.

### C) Windows 11 (WSL2 Ubuntu)

```powershell
# PowerShell (run once)
wsl --install -d Ubuntu-22.04
wsl -l -v
wsl -d Ubuntu-22.04
```

```bash
# Inside WSL Ubuntu
sudo apt update -y && sudo apt install -y curl jq
curl -sfL https://get.k3s.io | sh -
mkdir -p ~/.kube && sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config && \
  sudo chown $(id -u):$(id -g) ~/.kube/config
kubectl get nodes
```

**Note:** Exposing Ingress/NodePorts to Windows host may need WSL `localhostForwarding=true` or `wsl.exe --shutdown` after enabling.

### D) AWS EC2 (Ubuntu 22.04) – Single‑Node

**Security Group:** Allow **22/tcp**, **6443/tcp** (API), **80/443** (Ingress), NodePort range if needed (30000‑32767).

```bash
# Cloud‑init user data (paste into EC2 launch → Advanced):
#cloud-config
package_update: true
packages: [curl, jq]
runcmd:
  - |
    curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="server --disable traefik" sh -
    mkdir -p /home/ubuntu/.kube
    cp /etc/rancher/k3s/k3s.yaml /home/ubuntu/.kube/config
    chown ubuntu:ubuntu /home/ubuntu/.kube/config
```

**Post‑launch:**

```bash
ssh -i key.pem ubuntu@<EC2_PUBLIC_IP>
kubectl get nodes -o wide
```

### E) Azure VM (Ubuntu 22.04) – Single‑Node

**NSG Rules:** Allow **22**, **6443**, **80/443** similar to EC2.

```bash
# Cloud‑init
#cloud-config
package_update: true
packages: [curl, jq]
runcmd:
  - |
    curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="server --disable traefik" sh -
    mkdir -p /home/azureuser/.kube
    cp /etc/rancher/k3s/k3s.yaml /home/azureuser/.kube/config
    chown azureuser:azureuser /home/azureuser/.kube/config
```

**Login & verify:** `ssh azureuser@<PUBLIC_IP>` → `kubectl get nodes`

---

## 🧪 Lab 1: Multi‑Node (HA) K3s on Cloud (EC2/Azure)

**Goal:** 3 servers (embedded etcd) + 2 agents

1. Provision 5 VMs (Ubuntu 22.04), set NSG/SG rules (22, 6443, 80/443)
2. On **Server1**:

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="server --cluster-init --write-kubeconfig-mode 644" sh -
```

3. Get **node-token**:

```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

4. On **Server2..3** (servers):

```bash
curl -sfL https://get.k3s.io | K3S_URL=https://<SERVER1_IP>:6443 \
K3S_TOKEN=<token> INSTALL_K3S_EXEC="server --write-kubeconfig-mode 644" sh -
```

5. On **Agent1..2** (workers):

```bash
curl -sfL https://get.k3s.io | K3S_URL=https://<ANY_SERVER_IP>:6443 \
K3S_TOKEN=<token> INSTALL_K3S_EXEC="agent" sh -
```

6. Validate:

```bash
kubectl get nodes -o wide
kubectl -n kube-system get pods -o wide
```

---

## 🌐 Lab 2: Ingress (Traefik) + TLS (cert‑manager)

**Enable Traefik** (if disabled earlier) by installing via Helm **or** reinstall K3s without `--disable traefik`.

**Install cert‑manager:**

```bash
kubectl create ns cert-manager
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --set crds.enabled=true
```

**Issue self‑signed cert + IngressRoute/Ingress** for a sample app.

---

## 💾 Lab 3: Storage – Longhorn

```bash
kubectl create ns longhorn-system
helm repo add longhorn https://charts.longhorn.io
helm repo update
helm install longhorn longhorn/longhorn -n longhorn-system
kubectl -n longhorn-system get pods
```

Create a PVC and deploy a StatefulSet to validate RWO volumes.

---

## 📈 Lab 4: Monitoring – Prometheus & Grafana

```bash
kubectl create ns monitoring
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
helm install kube-prom prometheus-community/kube-prometheus-stack -n monitoring
kubectl get pods -n monitoring
```

Expose Grafana via Ingress; login with default admin password from the Helm chart secret.

---

## 🔄 Lab 5: CI/CD with GitHub Actions → K3s

**Goal:** Build Docker image, push to registry, deploy via Helm chart.

1. Create `helm/` chart for your app
2. GitHub Secrets: `REGISTRY_USER`, `REGISTRY_TOKEN`, `KUBECONFIG` (base64)
3. Workflow `.github/workflows/deploy.yml` (template):

```yaml
name: ci-cd-k3s
on:
  push:
    branches: ["main"]
jobs:
  build-push-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-qemu-action@v3
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          username: ${{ secrets.REGISTRY_USER }}
          password: ${{ secrets.REGISTRY_TOKEN }}
      - name: Build & Push
        run: |
          docker build -t $REGISTRY_USER/myapp:${GITHUB_SHA::7} .
          docker tag $REGISTRY_USER/myapp:${GITHUB_SHA::7} $REGISTRY_USER/myapp:latest
          docker push $REGISTRY_USER/myapp:${GITHUB_SHA::7}
          docker push $REGISTRY_USER/myapp:latest
      - name: Kubeconfig
        run: |
          mkdir -p ~/.kube
          echo "$KUBECONFIG_B64" | base64 -d > ~/.kube/config
        env:
          KUBECONFIG_B64: ${{ secrets.KUBECONFIG }}
      - name: Helm Deploy
        run: |
          helm upgrade --install myapp ./helm/myapp -n apps --create-namespace \
            --set image.repository=$REGISTRY_USER/myapp \
            --set image.tag=latest
```

---

## 🧯 Troubleshooting Playbook (Quick)

* **Node NotReady:**

  * `kubectl describe node <n>` → check conditions
  * Check `systemctl status k3s*`; logs: `journalctl -u k3s -f`
* **Pods Pending:**

  * `kubectl describe pod <p>` for scheduling or PVC issues
  * Check default storage class: `kubectl get sc`
* **Ingress 404/Timeout:**

  * `kubectl -n kube-system get pods -l app.kubernetes.io/name=traefik -o wide`
  * Verify DNS → LB/NodePort → Traefik → Service → Pod chain
* **ImagePullBackOff:**

  * Secrets, registry auth; test with `docker login` on node; check image name/tag
* **CNI/Networking:**

  * Flannel logs: `kubectl -n kube-system logs ds/flannel -c kube-flannel`
* **Upgrade K3s:**

  * `sudo k3s --version`; drain node → upgrade script or reinstall via get.k3s.io; review release notes

---

## 🛡️ Hardening & Ops Tips

* Set **PodSecurity** defaults; NetworkPolicies for namespaces
* Restrict LoadBalancer/Ingress exposure; use **Let's Encrypt** or custom CA
* Use **external-dns** for automatic DNS (Route53/Azure DNS)
* Centralize logs (Loki) and metrics; rotate secrets with External Secrets
* Backups: **Velero** to S3/Azure Blob; test restores

---

## 🧪 Capstone Project (Suggested)

**"Shop API on K3s"**: Build a 3‑tier app (API, frontend, DB) with:

* Helm charts, HPA, Ingress + TLS, PVC (Longhorn), Grafana dashboard
* CI/CD pipeline (Actions) & canary/blue‑green rollout
* Backup/restore DB with Velero snapshot

**Deliverables:** repo link, manifests, screenshots, cost notes (EC2/Azure)

---

## ✅ Assessment & Rubric

* **Installs (30%)**: all five platforms working
* **App Deploy (30%)**: Helm + Ingress + TLS + PVC
* **Observability (20%)**: Prom/Grafana dashboards
* **Ops (20%)**: Backup/restore + troubleshooting report

---

## 🧹 Cleanup Cheatsheet

* **Linux/Cloud:** `sudo /usr/local/bin/k3s-uninstall.sh` (server); `k3s-agent-uninstall.sh` (agent)
* **macOS (Colima):** inside VM `k3s-uninstall.sh`; host: `colima stop && colima delete`
* **Windows (WSL2):** inside WSL uninstall; `wsl --shutdown` if needed
* **Cloud:** delete EC2/VMs, EBS/Managed Disks, Public IPs, NSGs/SGs

---

## 📎 Appendix

**Common Ports**

* API: 6443/TCP; Ingress HTTP/HTTPS: 80/443; NodePort: 30000–32767

**Useful Commands**

```bash
kubectl get all -A
kubectl get events -A --sort-by=.lastTimestamp | tail -50
kubectl top nodes; kubectl top pods -A
kubectl rollout status deploy/<name> -n <ns>
```

**Links** (search "K3s docs", "Longhorn chart", "kube‑prometheus‑stack" for latest)

---

### Trainer Notes

* Keep a spare **pre‑baked AMI**/Azure image with Docker, Helm, jq ready
* Pre‑create DNS (dev.example.com) → Ingress quick wins
* Have a fallback **k3d** demo (Docker‑based) if VM resources are tight on macOS/Windows

---

## 📚 Course Materials & Resources

### Prerequisites Checklist

Before starting the course, ensure students have:

- [ ] Access to a computer with admin/sudo privileges
- [ ] Basic terminal/command-line experience
- [ ] Docker Desktop installed (for macOS/Windows students)
- [ ] Text editor (VS Code recommended)
- [ ] Git installed
- [ ] Cloud accounts set up (AWS/Azure) with billing alerts
- [ ] SSH key pair generated

### Recommended Reading (Pre-course)

1. **Container Fundamentals**
   - Docker basics and container concepts
   - Image building and registry operations
   
2. **Kubernetes Concepts**
   - Pods, Services, Deployments
   - ConfigMaps and Secrets
   - Basic YAML syntax

3. **Networking Basics**
   - IP addressing and subnetting
   - DNS resolution
   - Load balancing concepts

### Lab Environment Setup Guide

#### Option 1: Local Development (Recommended for Days 1-2)
- **macOS**: Colima + K3s
- **Windows**: WSL2 + K3s
- **Linux**: Native K3s

#### Option 2: Cloud-Based (Required for Days 3-4)
- **AWS**: EC2 instances with appropriate IAM roles
- **Azure**: VMs with managed identities
- Budget: ~$50-100 for full course if managed properly

### Daily Learning Objectives

#### Day 1 Objectives
By end of Day 1, students will:
- Explain the difference between K3s and standard Kubernetes
- Install K3s on a Linux system
- Use kubectl to interact with the cluster
- Create and manage namespaces
- Understand basic RBAC concepts

#### Day 2 Objectives
By end of Day 2, students will:
- Install K3s on macOS using Colima
- Install K3s on Windows using WSL2
- Deploy K3s on AWS EC2 instances
- Deploy K3s on Azure VMs
- Configure kubeconfig for remote cluster access

#### Day 3 Objectives
By end of Day 3, students will:
- Deploy applications using Helm
- Configure Traefik Ingress with TLS
- Set up persistent storage with Longhorn
- Implement backup and restore with Velero
- Perform K3s version upgrades

#### Day 4 Objectives
By end of Day 4, students will:
- Deploy Prometheus and Grafana monitoring stack
- Create custom Grafana dashboards
- Build CI/CD pipelines with GitHub Actions
- Troubleshoot common K3s issues
- Apply security and cost optimization best practices

### Assessment Methods

#### Knowledge Checks (Daily)
- 5-10 multiple choice questions
- Practical command execution
- Configuration review

#### Hands-On Labs (Graded)
- Lab completion percentage
- Working deployments verification
- Clean architecture and documentation

#### Final Capstone Project
- Complete multi-tier application
- All course concepts integrated
- Documentation and presentation
- Cost analysis and optimization report

### Troubleshooting Common Issues

#### Installation Issues
- Port conflicts (6443, 80, 443)
- Insufficient permissions
- Network connectivity problems
- Resource constraints (CPU/RAM)

#### Runtime Issues
- Pod scheduling failures
- Image pull errors
- PVC binding problems
- Ingress configuration mistakes

#### Cloud-Specific Issues
- Security group misconfigurations
- IAM/RBAC permission errors
- Network ACL problems
- Cost overruns

### Additional Hands-On Exercises

#### Exercise 1: Custom Storage Class
Create a custom StorageClass with specific parameters and deploy applications using it.

#### Exercise 2: Network Policies
Implement network policies to restrict traffic between namespaces and pods.

#### Exercise 3: HorizontalPodAutoscaler
Configure HPA based on CPU and custom metrics.

#### Exercise 4: Multi-Environment Setup
Create dev, staging, and production environments with different configurations.

#### Exercise 5: Disaster Recovery Drill
Practice backup and restore procedures with Velero.

### Certification Preparation

This course prepares students for:
- Certified Kubernetes Administrator (CKA)
- Certified Kubernetes Application Developer (CKAD)
- Cloud provider specific certifications (AWS/Azure)

### Post-Course Resources

#### Community
- K3s Slack channel
- CNCF community forums
- Rancher community meetings
- Local Kubernetes meetups

#### Advanced Learning Paths
1. **Service Mesh**: Istio/Linkerd on K3s
2. **GitOps**: ArgoCD/Flux implementation
3. **Observability**: Complete stack (Logs, Metrics, Traces)
4. **Security**: Policy engines, Secret management
5. **Multi-Cluster**: Federation and management

#### Practice Projects
1. Build a personal blog platform on K3s
2. Deploy a complete e-commerce application
3. Create a monitoring solution for home lab
4. Set up a CI/CD platform (Jenkins/GitLab)
5. Deploy a microservices demo application

### Cost Management

#### AWS Estimated Costs (4-day course)
- EC2 instances (t3.medium × 5): ~$60
- EBS volumes: ~$10
- Data transfer: ~$5
- **Total: ~$75**

#### Azure Estimated Costs (4-day course)
- VMs (Standard_B2s × 5): ~$70
- Managed Disks: ~$10
- Networking: ~$5
- **Total: ~$85**

#### Cost Optimization Tips
- Use spot instances for non-critical workloads
- Stop instances when not in use
- Use smaller instance types for learning
- Set up billing alerts
- Clean up resources immediately after labs

### Instructor Preparation

#### Week Before Course
- [ ] Test all lab environments
- [ ] Verify cloud account access
- [ ] Prepare pre-baked images
- [ ] Set up DNS records
- [ ] Create student handouts
- [ ] Test all commands and scripts

#### Day Before Course
- [ ] Final environment check
- [ ] Backup lab materials
- [ ] Prepare demo scenarios
- [ ] Test screen sharing/recording
- [ ] Prepare Q&A session topics

#### During Course
- [ ] Record sessions (with permission)
- [ ] Take notes on student questions
- [ ] Track common issues
- [ ] Gather feedback daily
- [ ] Adjust pace as needed

### Student Success Tips

1. **Take Notes**: Document commands and configurations
2. **Practice Daily**: Repetition builds muscle memory
3. **Break Things**: Learn by troubleshooting in safe environments
4. **Ask Questions**: No question is too basic
5. **Network**: Connect with other students
6. **Build Projects**: Apply learning to real scenarios
7. **Stay Current**: Follow K3s release notes and community
8. **Share Knowledge**: Write blog posts, create tutorials

### Alternative Tools Reference

#### K3s Alternatives (for comparison)
- **K3d**: K3s in Docker
- **Kind**: Kubernetes in Docker
- **Minikube**: Single-node Kubernetes
- **MicroK8s**: Canonical's lightweight K8s
- **K0s**: Zero-friction Kubernetes

#### Storage Alternatives to Longhorn
- **Rook-Ceph**: Distributed storage
- **OpenEBS**: Container-attached storage
- **NFS provisioner**: Network file system
- **Cloud provider storage**: EBS, Azure Disk

#### Monitoring Alternatives
- **VictoriaMetrics**: Time-series database
- **Datadog**: Commercial APM
- **New Relic**: Commercial monitoring
- **ELK Stack**: Elasticsearch, Logstash, Kibana

### Quick Reference Cards

Provide students with laminated quick reference cards containing:
- Most common kubectl commands
- K3s-specific commands
- Troubleshooting flowcharts
- Port reference guide
- YAML snippets

### Bonus Content

#### Raspberry Pi Cluster Lab (Optional)
For students with Raspberry Pi devices:
- Build a 3-node K3s cluster
- Deploy lightweight applications
- Demonstrate edge computing scenarios
- Cost: ~$150-200 for hardware

#### IoT Integration Demo
Show how K3s fits in IoT scenarios:
- Edge data processing
- Sensor data aggregation
- Local AI/ML inference
- Remote management

---

## 📋 Course Completion Certificate

Upon successful completion of all modules and the capstone project, students receive:

**Certificate of Completion: K3s Multi-Platform Engineering**

Demonstrating proficiency in:
- K3s installation and operation across 5 platforms
- Multi-node cluster deployment and HA configuration
- Application deployment with Helm, Ingress, and Storage
- Monitoring, CI/CD, and production operations
- Troubleshooting and cost optimization

---

**Course Version:** 1.0 (October 2025)
**Last Updated:** October 19, 2025
**Next Review:** January 2026
