# Lesson 2.2: Installing K3s on Windows

## Overview

Learn how to install and run K3s on Windows using various methods. Like macOS, Windows requires containerized or virtualized solutions for K3s.

## Prerequisites

- Windows 10/11 (64-bit)
- At least 4GB of RAM
- Administrative privileges
- WSL 2 (for some methods)

## Installation Methods

### Method 1: Using Rancher Desktop (Recommended)

Rancher Desktop provides the easiest K3s experience on Windows.

#### Step 1: Install Rancher Desktop

1. Download from [rancherdesktop.io](https://rancherdesktop.io/)
2. Run the installer (`Rancher.Desktop.Setup.exe`)
3. Follow the installation wizard

Or using Windows Package Manager:

```powershell
winget install suse.RancherDesktop
```

#### Step 2: Configure Rancher Desktop

1. Launch Rancher Desktop
2. On first run, choose:
   - **Kubernetes**: Enabled
   - **Kubernetes version**: Latest stable
   - **Container Runtime**: containerd (recommended)
   - **Kubernetes variant**: k3s

3. Click "Accept" and wait for initialization

#### Step 3: Verify Installation

Open PowerShell or Command Prompt:

```powershell
# Check kubectl
kubectl version

# View nodes
kubectl get nodes

# Check cluster info
kubectl cluster-info

# View all resources
kubectl get all -A
```

### Method 2: Using k3d with Docker Desktop

k3d runs K3s clusters inside Docker containers.

#### Step 1: Install Docker Desktop

1. Download [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop)
2. Install and enable WSL 2 backend
3. Start Docker Desktop

Or using winget:

```powershell
winget install Docker.DockerDesktop
```

#### Step 2: Install k3d

Using PowerShell:

```powershell
# Download k3d
$ProgressPreference = 'SilentlyContinue'
Invoke-WebRequest -Uri "https://github.com/k3d-io/k3d/releases/latest/download/k3d-windows-amd64.exe" -OutFile "$env:ProgramFiles\k3d\k3d.exe"

# Add to PATH
$env:Path += ";$env:ProgramFiles\k3d"
```

Or using Chocolatey:

```powershell
choco install k3d
```

Or using Scoop:

```powershell
scoop install k3d
```

#### Step 3: Create a K3s Cluster

```powershell
# Create simple cluster
k3d cluster create mycluster

# Create with port mappings
k3d cluster create dev `
  --servers 1 `
  --agents 2 `
  --port "8080:80@loadbalancer" `
  --port "8443:443@loadbalancer"

# Create with specific version
k3d cluster create prod --image rancher/k3s:v1.27.4-k3s1
```

#### Step 4: Verify Installation

```powershell
# List clusters
k3d cluster list

# Get cluster info
kubectl cluster-info

# Check nodes
kubectl get nodes

# View all pods
kubectl get pods -A
```

### Method 3: Using WSL 2 with Native K3s

Run native K3s inside WSL 2 Ubuntu for the most authentic experience.

#### Step 1: Install WSL 2

```powershell
# Enable WSL
wsl --install

# Or update existing WSL
wsl --update

# Install Ubuntu
wsl --install -d Ubuntu-22.04

# Restart your computer if prompted
```

#### Step 2: Configure WSL 2

Create or edit `%USERPROFILE%\.wslconfig`:

```ini
[wsl2]
memory=4GB
processors=2
swap=2GB
```

Restart WSL:

```powershell
wsl --shutdown
```

#### Step 3: Install K3s in WSL

Open WSL Ubuntu:

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install K3s
curl -sfL https://get.k3s.io | sh -

# Check status
sudo systemctl status k3s

# Verify installation
sudo k3s kubectl get nodes
```

#### Step 4: Configure kubectl on Windows

In WSL Ubuntu:

```bash
# Create .kube directory
mkdir -p ~/.kube

# Copy kubeconfig
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config

# Update server address (use WSL IP)
WSL_IP=$(ip addr show eth0 | grep "inet\b" | awk '{print $2}' | cut -d/ -f1)
sed -i "s/127.0.0.1/$WSL_IP/" ~/.kube/config
```

In Windows PowerShell:

```powershell
# Install kubectl
winget install Kubernetes.kubectl

# Copy config from WSL
wsl -d Ubuntu-22.04 cat ~/.kube/config > $env:USERPROFILE\.kube\config

# Test connection
kubectl get nodes
```

### Method 4: Using Multipass

Multipass creates Ubuntu VMs for running K3s.

#### Step 1: Install Multipass

Download from [multipass.run](https://multipass.run/) or use Chocolatey:

```powershell
choco install multipass
```

#### Step 2: Create Ubuntu VM

```powershell
# Create VM
multipass launch --name k3s-vm `
  --cpus 2 `
  --memory 2G `
  --disk 10G `
  22.04

# Check VM
multipass list
```

#### Step 3: Install K3s in VM

```powershell
# Access VM
multipass shell k3s-vm

# In the VM, install K3s
curl -sfL https://get.k3s.io | sh -

# Verify
sudo k3s kubectl get nodes

# Exit VM
exit
```

#### Step 4: Configure kubectl on Windows

```powershell
# Get kubeconfig from VM
multipass exec k3s-vm -- sudo cat /etc/rancher/k3s/k3s.yaml > $env:USERPROFILE\.kube\k3s-config

# Get VM IP
$VM_IP = multipass info k3s-vm | Select-String "IPv4" | ForEach-Object { $_.ToString().Split()[1] }

# Update kubeconfig
(Get-Content $env:USERPROFILE\.kube\k3s-config) -replace '127.0.0.1', $VM_IP | Set-Content $env:USERPROFILE\.kube\k3s-config

# Set environment variable
$env:KUBECONFIG = "$env:USERPROFILE\.kube\k3s-config"

# Test
kubectl get nodes
```

## Configuration Examples

### k3d Configuration (YAML)

Create `k3d-config.yaml`:

```yaml
apiVersion: k3d.io/v1alpha5
kind: Simple
metadata:
  name: devcluster
servers: 1
agents: 2
image: rancher/k3s:v1.27.4-k3s1
ports:
  - port: 8080:80
    nodeFilters:
      - loadbalancer
  - port: 8443:443
    nodeFilters:
      - loadbalancer
volumes:
  - volume: C:/k3d-storage:/storage
    nodeFilters:
      - all
options:
  k3s:
    extraArgs:
      - arg: --disable=traefik
        nodeFilters:
          - server:*
  kubeconfig:
    updateDefaultKubeconfig: true
    switchCurrentContext: true
```

Use it:

```powershell
k3d cluster create --config k3d-config.yaml
```

### K3s Server Configuration (WSL)

Create `/etc/rancher/k3s/config.yaml` in WSL:

```yaml
write-kubeconfig-mode: "0644"
tls-san:
  - "$(hostname -I | awk '{print $1}')"
disable:
  - traefik
node-name: "k3s-server"
```

## Accessing Services

### Port Forwarding

```powershell
# Forward pod port
kubectl port-forward pod/myapp 8080:80

# Forward service port
kubectl port-forward service/myapp 8080:80

# Access in browser
Start-Process http://localhost:8080
```

### Using LoadBalancer with k3d

```powershell
# Create cluster with ports
k3d cluster create demo `
  --port "8080:80@loadbalancer" `
  --port "8443:443@loadbalancer"

# Deploy nginx
kubectl create deployment nginx --image=nginx
kubectl expose deployment nginx --port=80 --type=LoadBalancer

# Access at http://localhost:8080
Start-Process http://localhost:8080
```

## Troubleshooting

### Common Issues

#### 1. kubectl not recognized

```powershell
# Install kubectl
winget install Kubernetes.kubectl

# Or using Chocolatey
choco install kubernetes-cli

# Verify PATH
$env:Path -split ';' | Select-String kubectl
```

#### 2. Docker Desktop not running

```powershell
# Check Docker
docker info

# Start Docker Desktop
Start-Process "C:\Program Files\Docker\Docker\Docker Desktop.exe"

# Wait for Docker to be ready
while (!(docker info 2>&1 | Select-String "Server Version")) {
    Start-Sleep -Seconds 2
}
```

#### 3. WSL 2 issues

```powershell
# Check WSL status
wsl --list --verbose

# Set default version
wsl --set-default-version 2

# Update WSL
wsl --update

# Restart WSL
wsl --shutdown
```

#### 4. k3d cluster won't start

```powershell
# Check Docker resources
docker stats --no-stream

# View k3d logs
docker logs k3d-mycluster-server-0

# Delete and recreate
k3d cluster delete mycluster
k3d cluster create mycluster
```

#### 5. Multipass VM issues

```powershell
# Check VM status
multipass list

# View VM info
multipass info k3s-vm

# Restart VM
multipass restart k3s-vm

# View logs
multipass exec k3s-vm -- sudo journalctl -u k3s
```

## Performance Optimization

### Windows Defender Exclusions

Add exclusions to improve performance:

```powershell
# Run as Administrator
Add-MpPreference -ExclusionPath "C:\Program Files\Docker"
Add-MpPreference -ExclusionPath "$env:USERPROFILE\.kube"
Add-MpPreference -ExclusionPath "$env:LOCALAPPDATA\Docker"
Add-MpPreference -ExclusionProcess "k3d.exe"
Add-MpPreference -ExclusionProcess "kubectl.exe"
```

### Docker Desktop Optimization

1. Open Docker Desktop Settings
2. Go to Resources
3. Increase:
   - CPUs: 4
   - Memory: 8GB
   - Swap: 2GB
   - Disk image size: 64GB

### WSL 2 Optimization

Edit `%USERPROFILE%\.wslconfig`:

```ini
[wsl2]
memory=8GB
processors=4
swap=4GB
localhostForwarding=true

[experimental]
autoMemoryReclaim=gradual
```

## Uninstallation

### Remove k3d

```powershell
# Delete all clusters
k3d cluster delete --all

# Uninstall (if using Chocolatey)
choco uninstall k3d

# Or manually delete
Remove-Item "$env:ProgramFiles\k3d" -Recurse -Force
```

### Remove Rancher Desktop

```powershell
# Using winget
winget uninstall suse.RancherDesktop

# Or using Control Panel
# Programs > Uninstall a program > Rancher Desktop
```

### Remove WSL K3s

```bash
# In WSL
sudo /usr/local/bin/k3s-uninstall.sh
```

### Remove Multipass

```powershell
# Delete all VMs
multipass delete --all --purge

# Uninstall
choco uninstall multipass
```

## Best Practices for Windows

1. **Use Rancher Desktop for simplicity**: Best for beginners
2. **Use k3d for flexibility**: Best for developers
3. **Use WSL 2 for authenticity**: Most Linux-like experience
4. **Keep Docker Desktop updated**: Latest features and fixes
5. **Use PowerShell 7**: Better scripting capabilities
6. **Configure antivirus exclusions**: Improve performance
7. **Use version control for configs**: Track your k3d/k3s configurations

## Quick Reference Commands

```powershell
# k3d
k3d cluster create <name>
k3d cluster list
k3d cluster start/stop <name>
k3d cluster delete <name>

# kubectl
kubectl config get-contexts
kubectl config use-context <context>
kubectl get all -A

# WSL
wsl --list --verbose
wsl --shutdown
wsl -d Ubuntu-22.04

# Multipass
multipass launch --name <name>
multipass list
multipass shell <name>
multipass stop/start <name>
```

## Next Steps

- Deploy a sample application
- Configure ingress controller
- Set up persistent storage
- Explore multi-node clusters

## Additional Resources

- [k3d Windows Documentation](https://k3d.io/v5.5.1/usage/windows/)
- [Rancher Desktop Documentation](https://docs.rancherdesktop.io/)
- [WSL 2 Documentation](https://docs.microsoft.com/en-us/windows/wsl/)
- [Docker Desktop for Windows](https://docs.docker.com/desktop/windows/)

## Lab Exercise

**Task**: Create a k3d cluster and deploy a web application accessible from Windows.

```powershell
# Create cluster with port mapping
k3d cluster create lab `
  --agents 2 `
  --port "8080:80@loadbalancer"

# Deploy application
kubectl create deployment webapp --image=nginxdemos/hello
kubectl expose deployment webapp --port=80 --type=LoadBalancer

# Verify deployment
kubectl get all

# Access application
Start-Process http://localhost:8080

# Cleanup
k3d cluster delete lab
```
