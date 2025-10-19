# Lesson 2.5: Installing K3s on Azure Virtual Machines

## Overview

Learn how to deploy K3s on Azure Virtual Machines (VMs), including single-node and high-availability multi-node clusters.

## Prerequisites

- Azure subscription with appropriate permissions
- Azure CLI installed and configured
- SSH key pair for VM access
- Basic understanding of Azure networking

## Architecture Options

### Single Server (Development)
```
┌─────────────────────┐
│   Azure VM          │
│   K3s Server        │
│   Standard_B2s      │
│   2vCPU, 4GB RAM    │
└─────────────────────┘
```

### Multi-Node with Load Balancer (Production)
```
        ┌──────────────────────┐
        │   Azure Load Bal     │
        └──────────┬───────────┘
                   │
    ┌──────────────┼──────────────┐
    │              │              │
┌───▼───┐      ┌───▼───┐      ┌───▼───┐
│Server1│      │Server2│      │Server3│
│ etcd  │◄────►│ etcd  │◄────►│ etcd  │
└───┬───┘      └───┬───┘      └───┬───┘
    │              │              │
    └──────────────┼──────────────┘
                   │
        ┌──────────┼──────────┐
        │          │          │
    ┌───▼───┐  ┌───▼───┐  ┌───▼───┐
    │Agent 1│  │Agent 2│  │Agent 3│
    └───────┘  └───────┘  └───────┘
```

## Method 1: Azure CLI Installation

### Step 1: Login to Azure

```bash
# Login
az login

# Set subscription (if multiple)
az account set --subscription "Your-Subscription-Name"

# Verify
az account show
```

### Step 2: Create Resource Group

```bash
# Create resource group
az group create \
  --name k3s-rg \
  --location eastus

# List available locations
az account list-locations --output table
```

### Step 3: Create Virtual Network

```bash
# Create VNet
az network vnet create \
  --resource-group k3s-rg \
  --name k3s-vnet \
  --address-prefix 10.0.0.0/16 \
  --subnet-name k3s-subnet \
  --subnet-prefix 10.0.1.0/24

# Create Network Security Group
az network nsg create \
  --resource-group k3s-rg \
  --name k3s-nsg

# Add security rules
# SSH
az network nsg rule create \
  --resource-group k3s-rg \
  --nsg-name k3s-nsg \
  --name allow-ssh \
  --priority 100 \
  --source-address-prefixes '*' \
  --destination-port-ranges 22 \
  --protocol Tcp \
  --access Allow

# K3s API
az network nsg rule create \
  --resource-group k3s-rg \
  --nsg-name k3s-nsg \
  --name allow-k3s-api \
  --priority 101 \
  --source-address-prefixes '*' \
  --destination-port-ranges 6443 \
  --protocol Tcp \
  --access Allow

# HTTP/HTTPS
az network nsg rule create \
  --resource-group k3s-rg \
  --nsg-name k3s-nsg \
  --name allow-http-https \
  --priority 102 \
  --source-address-prefixes '*' \
  --destination-port-ranges 80 443 \
  --protocol Tcp \
  --access Allow

# Allow internal communication
az network nsg rule create \
  --resource-group k3s-rg \
  --nsg-name k3s-nsg \
  --name allow-internal \
  --priority 103 \
  --source-address-prefixes 10.0.0.0/16 \
  --destination-address-prefixes 10.0.0.0/16 \
  --destination-port-ranges '*' \
  --protocol '*' \
  --access Allow

# Associate NSG with subnet
az network vnet subnet update \
  --resource-group k3s-rg \
  --vnet-name k3s-vnet \
  --name k3s-subnet \
  --network-security-group k3s-nsg
```

### Step 4: Create Public IP

```bash
# Create public IP
az network public-ip create \
  --resource-group k3s-rg \
  --name k3s-server-ip \
  --allocation-method Static \
  --sku Standard

# Get the IP address
PUBLIC_IP=$(az network public-ip show \
  --resource-group k3s-rg \
  --name k3s-server-ip \
  --query ipAddress \
  --output tsv)

echo "Public IP: $PUBLIC_IP"
```

### Step 5: Create Virtual Machine

```bash
# Generate SSH key (if needed)
ssh-keygen -t rsa -b 4096 -f ~/.ssh/k3s-azure-key -N ""

# Create VM
az vm create \
  --resource-group k3s-rg \
  --name k3s-server \
  --image Ubuntu2204 \
  --size Standard_B2s \
  --admin-username azureuser \
  --ssh-key-values ~/.ssh/k3s-azure-key.pub \
  --public-ip-address k3s-server-ip \
  --vnet-name k3s-vnet \
  --subnet k3s-subnet \
  --nsg k3s-nsg \
  --os-disk-size-gb 30 \
  --storage-sku Standard_LRS

# Get VM details
az vm show \
  --resource-group k3s-rg \
  --name k3s-server \
  --show-details
```

### Step 6: Install K3s on Azure VM

```bash
# SSH into VM
ssh -i ~/.ssh/k3s-azure-key azureuser@$PUBLIC_IP

# Update system
sudo apt update && sudo apt upgrade -y

# Install K3s
curl -sfL https://get.k3s.io | sh -s - \
  --tls-san $PUBLIC_IP \
  --tls-san $(hostname)

# Check installation
sudo systemctl status k3s
sudo kubectl get nodes
```

### Step 7: Configure kubectl Locally

```bash
# Exit SSH and run locally
# Copy kubeconfig from Azure VM
scp -i ~/.ssh/k3s-azure-key azureuser@$PUBLIC_IP:/etc/rancher/k3s/k3s.yaml ~/.kube/k3s-azure-config

# Update server address
sed -i '' "s/127.0.0.1/$PUBLIC_IP/g" ~/.kube/k3s-azure-config

# Export kubeconfig
export KUBECONFIG=~/.kube/k3s-azure-config

# Test connection
kubectl get nodes
```

## Method 2: Azure Resource Manager (ARM) Template

### Create ARM Template

Save as `k3s-template.json`:

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "vmName": {
      "type": "string",
      "defaultValue": "k3s-server",
      "metadata": {
        "description": "VM name"
      }
    },
    "vmSize": {
      "type": "string",
      "defaultValue": "Standard_B2s",
      "metadata": {
        "description": "VM size"
      }
    },
    "adminUsername": {
      "type": "string",
      "defaultValue": "azureuser",
      "metadata": {
        "description": "Admin username"
      }
    },
    "sshPublicKey": {
      "type": "securestring",
      "metadata": {
        "description": "SSH public key"
      }
    },
    "location": {
      "type": "string",
      "defaultValue": "[resourceGroup().location]",
      "metadata": {
        "description": "Location for resources"
      }
    }
  },
  "variables": {
    "vnetName": "k3s-vnet",
    "subnetName": "k3s-subnet",
    "nsgName": "k3s-nsg",
    "publicIPName": "k3s-public-ip",
    "nicName": "k3s-nic"
  },
  "resources": [
    {
      "type": "Microsoft.Network/virtualNetworks",
      "apiVersion": "2021-02-01",
      "name": "[variables('vnetName')]",
      "location": "[parameters('location')]",
      "properties": {
        "addressSpace": {
          "addressPrefixes": [
            "10.0.0.0/16"
          ]
        },
        "subnets": [
          {
            "name": "[variables('subnetName')]",
            "properties": {
              "addressPrefix": "10.0.1.0/24"
            }
          }
        ]
      }
    },
    {
      "type": "Microsoft.Network/networkSecurityGroups",
      "apiVersion": "2021-02-01",
      "name": "[variables('nsgName')]",
      "location": "[parameters('location')]",
      "properties": {
        "securityRules": [
          {
            "name": "SSH",
            "properties": {
              "priority": 100,
              "protocol": "Tcp",
              "access": "Allow",
              "direction": "Inbound",
              "sourceAddressPrefix": "*",
              "sourcePortRange": "*",
              "destinationAddressPrefix": "*",
              "destinationPortRange": "22"
            }
          },
          {
            "name": "K3s-API",
            "properties": {
              "priority": 101,
              "protocol": "Tcp",
              "access": "Allow",
              "direction": "Inbound",
              "sourceAddressPrefix": "*",
              "sourcePortRange": "*",
              "destinationAddressPrefix": "*",
              "destinationPortRange": "6443"
            }
          },
          {
            "name": "HTTP-HTTPS",
            "properties": {
              "priority": 102,
              "protocol": "Tcp",
              "access": "Allow",
              "direction": "Inbound",
              "sourceAddressPrefix": "*",
              "sourcePortRange": "*",
              "destinationAddressPrefix": "*",
              "destinationPortRanges": [
                "80",
                "443"
              ]
            }
          }
        ]
      }
    },
    {
      "type": "Microsoft.Network/publicIPAddresses",
      "apiVersion": "2021-02-01",
      "name": "[variables('publicIPName')]",
      "location": "[parameters('location')]",
      "sku": {
        "name": "Standard"
      },
      "properties": {
        "publicIPAllocationMethod": "Static"
      }
    },
    {
      "type": "Microsoft.Network/networkInterfaces",
      "apiVersion": "2021-02-01",
      "name": "[variables('nicName')]",
      "location": "[parameters('location')]",
      "dependsOn": [
        "[resourceId('Microsoft.Network/publicIPAddresses', variables('publicIPName'))]",
        "[resourceId('Microsoft.Network/virtualNetworks', variables('vnetName'))]",
        "[resourceId('Microsoft.Network/networkSecurityGroups', variables('nsgName'))]"
      ],
      "properties": {
        "ipConfigurations": [
          {
            "name": "ipconfig1",
            "properties": {
              "subnet": {
                "id": "[resourceId('Microsoft.Network/virtualNetworks/subnets', variables('vnetName'), variables('subnetName'))]"
              },
              "privateIPAllocationMethod": "Dynamic",
              "publicIPAddress": {
                "id": "[resourceId('Microsoft.Network/publicIPAddresses', variables('publicIPName'))]"
              }
            }
          }
        ],
        "networkSecurityGroup": {
          "id": "[resourceId('Microsoft.Network/networkSecurityGroups', variables('nsgName'))]"
        }
      }
    },
    {
      "type": "Microsoft.Compute/virtualMachines",
      "apiVersion": "2021-03-01",
      "name": "[parameters('vmName')]",
      "location": "[parameters('location')]",
      "dependsOn": [
        "[resourceId('Microsoft.Network/networkInterfaces', variables('nicName'))]"
      ],
      "properties": {
        "hardwareProfile": {
          "vmSize": "[parameters('vmSize')]"
        },
        "osProfile": {
          "computerName": "[parameters('vmName')]",
          "adminUsername": "[parameters('adminUsername')]",
          "linuxConfiguration": {
            "disablePasswordAuthentication": true,
            "ssh": {
              "publicKeys": [
                {
                  "path": "[concat('/home/', parameters('adminUsername'), '/.ssh/authorized_keys')]",
                  "keyData": "[parameters('sshPublicKey')]"
                }
              ]
            }
          },
          "customData": "[base64(concat('#!/bin/bash\n',
            'apt-get update\n',
            'apt-get upgrade -y\n',
            'curl -sfL https://get.k3s.io | sh -\n'))]"
        },
        "storageProfile": {
          "imageReference": {
            "publisher": "Canonical",
            "offer": "0001-com-ubuntu-server-jammy",
            "sku": "22_04-lts-gen2",
            "version": "latest"
          },
          "osDisk": {
            "createOption": "FromImage",
            "managedDisk": {
              "storageAccountType": "Standard_LRS"
            },
            "diskSizeGB": 30
          }
        },
        "networkProfile": {
          "networkInterfaces": [
            {
              "id": "[resourceId('Microsoft.Network/networkInterfaces', variables('nicName'))]"
            }
          ]
        }
      }
    }
  ],
  "outputs": {
    "publicIP": {
      "type": "string",
      "value": "[reference(resourceId('Microsoft.Network/publicIPAddresses', variables('publicIPName'))).ipAddress]"
    },
    "sshCommand": {
      "type": "string",
      "value": "[concat('ssh -i ~/.ssh/k3s-azure-key ', parameters('adminUsername'), '@', reference(resourceId('Microsoft.Network/publicIPAddresses', variables('publicIPName'))).ipAddress)]"
    }
  }
}
```

Deploy the template:

```bash
# Create resource group
az group create --name k3s-rg --location eastus

# Get your SSH public key
SSH_KEY=$(cat ~/.ssh/k3s-azure-key.pub)

# Deploy template
az deployment group create \
  --resource-group k3s-rg \
  --template-file k3s-template.json \
  --parameters sshPublicKey="$SSH_KEY"

# Get outputs
az deployment group show \
  --resource-group k3s-rg \
  --name k3s-template \
  --query properties.outputs
```

## Method 3: Terraform for Azure

### Create Terraform Configuration

Create `main.tf`:

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }
}

provider "azurerm" {
  features {}
}

# Resource Group
resource "azurerm_resource_group" "k3s" {
  name     = var.resource_group_name
  location = var.location
}

# Virtual Network
resource "azurerm_virtual_network" "k3s" {
  name                = "k3s-vnet"
  address_space       = ["10.0.0.0/16"]
  location            = azurerm_resource_group.k3s.location
  resource_group_name = azurerm_resource_group.k3s.name
}

# Subnet
resource "azurerm_subnet" "k3s" {
  name                 = "k3s-subnet"
  resource_group_name  = azurerm_resource_group.k3s.name
  virtual_network_name = azurerm_virtual_network.k3s.name
  address_prefixes     = ["10.0.1.0/24"]
}

# Network Security Group
resource "azurerm_network_security_group" "k3s" {
  name                = "k3s-nsg"
  location            = azurerm_resource_group.k3s.location
  resource_group_name = azurerm_resource_group.k3s.name

  security_rule {
    name                       = "SSH"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "22"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }

  security_rule {
    name                       = "K3s-API"
    priority                   = 101
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "6443"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }

  security_rule {
    name                       = "HTTP-HTTPS"
    priority                   = 102
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_ranges    = ["80", "443"]
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }
}

# Public IP
resource "azurerm_public_ip" "k3s" {
  name                = "k3s-public-ip"
  location            = azurerm_resource_group.k3s.location
  resource_group_name = azurerm_resource_group.k3s.name
  allocation_method   = "Static"
  sku                 = "Standard"
}

# Network Interface
resource "azurerm_network_interface" "k3s" {
  name                = "k3s-nic"
  location            = azurerm_resource_group.k3s.location
  resource_group_name = azurerm_resource_group.k3s.name

  ip_configuration {
    name                          = "internal"
    subnet_id                     = azurerm_subnet.k3s.id
    private_ip_address_allocation = "Dynamic"
    public_ip_address_id          = azurerm_public_ip.k3s.id
  }
}

# Associate NSG with NIC
resource "azurerm_network_interface_security_group_association" "k3s" {
  network_interface_id      = azurerm_network_interface.k3s.id
  network_security_group_id = azurerm_network_security_group.k3s.id
}

# Virtual Machine
resource "azurerm_linux_virtual_machine" "k3s" {
  name                = "k3s-server"
  resource_group_name = azurerm_resource_group.k3s.name
  location            = azurerm_resource_group.k3s.location
  size                = var.vm_size
  admin_username      = var.admin_username

  network_interface_ids = [
    azurerm_network_interface.k3s.id,
  ]

  admin_ssh_key {
    username   = var.admin_username
    public_key = file(var.ssh_public_key_path)
  }

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Standard_LRS"
    disk_size_gb         = 30
  }

  source_image_reference {
    publisher = "Canonical"
    offer     = "0001-com-ubuntu-server-jammy"
    sku       = "22_04-lts-gen2"
    version   = "latest"
  }

  custom_data = base64encode(templatefile("${path.module}/cloud-init.yaml", {
    k3s_version = var.k3s_version
  }))
}

# Outputs
output "public_ip_address" {
  value = azurerm_public_ip.k3s.ip_address
}

output "ssh_command" {
  value = "ssh -i ${var.ssh_private_key_path} ${var.admin_username}@${azurerm_public_ip.k3s.ip_address}"
}

output "resource_group_name" {
  value = azurerm_resource_group.k3s.name
}
```

Create `variables.tf`:

```hcl
variable "resource_group_name" {
  description = "Resource group name"
  type        = string
  default     = "k3s-rg"
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "eastus"
}

variable "vm_size" {
  description = "VM size"
  type        = string
  default     = "Standard_B2s"
}

variable "admin_username" {
  description = "Admin username"
  type        = string
  default     = "azureuser"
}

variable "ssh_public_key_path" {
  description = "Path to SSH public key"
  type        = string
  default     = "~/.ssh/k3s-azure-key.pub"
}

variable "ssh_private_key_path" {
  description = "Path to SSH private key"
  type        = string
  default     = "~/.ssh/k3s-azure-key"
}

variable "k3s_version" {
  description = "K3s version"
  type        = string
  default     = "v1.27.4+k3s1"
}
```

Create `cloud-init.yaml`:

```yaml
#cloud-config
package_update: true
package_upgrade: true

runcmd:
  - curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=${k3s_version} sh -s - --tls-san $(curl -s -H Metadata:true "http://169.254.169.254/metadata/instance/network/interface/0/ipv4/ipAddress/0/publicIpAddress?api-version=2021-02-01&format=text")
  - sleep 30
  - systemctl status k3s
```

Deploy with Terraform:

```bash
# Login to Azure
az login

# Initialize Terraform
terraform init

# Plan
terraform plan

# Apply
terraform apply -auto-approve

# Get outputs
terraform output

# Destroy when done
terraform destroy -auto-approve
```

## High Availability on Azure

### Setup with Azure Load Balancer

```bash
# Create availability set
az vm availability-set create \
  --resource-group k3s-rg \
  --name k3s-as \
  --platform-fault-domain-count 2 \
  --platform-update-domain-count 5

# Create 3 VMs in availability set
# (Repeat for each server)

# Create load balancer
az network lb create \
  --resource-group k3s-rg \
  --name k3s-lb \
  --sku Standard \
  --frontend-ip-name k3s-frontend \
  --backend-pool-name k3s-backend

# Create health probe
az network lb probe create \
  --resource-group k3s-rg \
  --lb-name k3s-lb \
  --name k3s-health \
  --protocol tcp \
  --port 6443

# Create load balancing rule
az network lb rule create \
  --resource-group k3s-rg \
  --lb-name k3s-lb \
  --name k3s-rule \
  --protocol tcp \
  --frontend-port 6443 \
  --backend-port 6443 \
  --frontend-ip-name k3s-frontend \
  --backend-pool-name k3s-backend \
  --probe-name k3s-health

# Add VMs to backend pool
# ... (network interface configuration)
```

## Storage Options on Azure

### Azure Disk

```bash
# Azuredisk CSI driver is built-in to K3s

# Create StorageClass
kubectl apply -f - <<EOF
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: azure-disk
provisioner: disk.csi.azure.com
parameters:
  skuName: Standard_LRS
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
EOF
```

### Azure Files

```bash
# Create StorageClass for Azure Files
kubectl apply -f - <<EOF
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: azure-file
provisioner: file.csi.azure.com
parameters:
  skuName: Standard_LRS
reclaimPolicy: Delete
volumeBindingMode: Immediate
allowVolumeExpansion: true
mountOptions:
  - dir_mode=0777
  - file_mode=0777
EOF
```

## Monitoring and Diagnostics

### Azure Monitor Integration

```bash
# Enable Azure Monitor for containers
# Install Azure Monitor agent

# Configure log collection
# /var/log/syslog for K3s logs
```

## Cost Optimization

### VM Size Recommendations

- **Development**: Standard_B1s ($7.59/month)
- **Small Production**: Standard_B2s ($30.37/month)
- **Production**: Standard_D2s_v5 ($70.08/month)

### Spot VMs

```bash
# Create spot VM for agent nodes
az vm create \
  --resource-group k3s-rg \
  --name k3s-agent-spot \
  --priority Spot \
  --max-price -1 \
  --eviction-policy Deallocate \
  ...
```

## Cleanup

```bash
# Delete resource group (deletes all resources)
az group delete --name k3s-rg --yes --no-wait

# Or with Terraform
terraform destroy -auto-approve
```

## Best Practices for Azure

1. **Use managed identities**: Avoid credential management
2. **Enable Azure Backup**: Regular VM and disk backups
3. **Use availability zones**: For production deployments
4. **Implement Azure Policy**: Enforce compliance
5. **Use Azure Key Vault**: Store secrets securely
6. **Enable Azure Security Center**: Monitor security
7. **Use NSG flow logs**: Network traffic analysis
8. **Tag all resources**: Cost management and organization
9. **Use Azure Advisor**: Optimization recommendations
10. **Configure auto-shutdown**: Save costs for dev/test

## Next Steps

- Configure Azure Storage for persistent volumes
- Set up Azure Monitor for cluster monitoring
- Implement Azure Active Directory integration
- Configure Azure Load Balancer for HA

## Additional Resources

- [K3s Documentation](https://docs.k3s.io/)
- [Azure VM Documentation](https://docs.microsoft.com/azure/virtual-machines/)
- [Azure Kubernetes Best Practices](https://docs.microsoft.com/azure/aks/)
- [K3s on Azure GitHub Examples](https://github.com/k3s-io/k3s)

## Lab Exercise

**Task**: Deploy a K3s cluster on Azure with persistent storage.

```bash
# Create all resources
az group create --name k3s-lab --location eastus

# Deploy VM with K3s (use ARM template or CLI)

# SSH to VM and verify K3s
ssh azureuser@<public-ip>
sudo kubectl get nodes

# Create a deployment with persistent volume
kubectl apply -f - <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: azure-disk-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: local-path
  resources:
    requests:
      storage: 5Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-with-storage
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx
        volumeMounts:
        - name: data
          mountPath: /usr/share/nginx/html
      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: azure-disk-pvc
EOF

# Verify
kubectl get pvc
kubectl get pods

# Cleanup
az group delete --name k3s-lab --yes --no-wait
```
