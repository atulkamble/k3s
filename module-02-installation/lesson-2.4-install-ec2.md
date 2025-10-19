# Lesson 2.4: Installing K3s on AWS EC2

## Overview

Learn how to deploy K3s on Amazon EC2 instances, including single-node and multi-node clusters with high availability configurations.

## Prerequisites

- AWS Account with appropriate permissions
- AWS CLI installed and configured
- SSH key pair for EC2 instances
- Basic understanding of AWS VPC and Security Groups

## Architecture Options

### Single Server (Development)
```
┌─────────────────────┐
│   EC2 Instance      │
│   K3s Server        │
│   t3.medium         │
│   2vCPU, 4GB RAM    │
└─────────────────────┘
```

### Multi-Node (Production)
```
        ┌─────────────────────┐
        │  Application LB     │
        └──────────┬──────────┘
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

## Method 1: Manual Installation

### Step 1: Create VPC and Security Groups

#### Using AWS CLI

```bash
# Create VPC
VPC_ID=$(aws ec2 create-vpc \
  --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=k3s-vpc}]' \
  --query 'Vpc.VpcId' \
  --output text)

# Create Internet Gateway
IGW_ID=$(aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=k3s-igw}]' \
  --query 'InternetGateway.InternetGatewayId' \
  --output text)

# Attach IGW to VPC
aws ec2 attach-internet-gateway \
  --vpc-id $VPC_ID \
  --internet-gateway-id $IGW_ID

# Create Subnet
SUBNET_ID=$(aws ec2 create-subnet \
  --vpc-id $VPC_ID \
  --cidr-block 10.0.1.0/24 \
  --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=k3s-subnet}]' \
  --query 'Subnet.SubnetId' \
  --output text)

# Create Route Table
RTB_ID=$(aws ec2 create-route-table \
  --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=k3s-rtb}]' \
  --query 'RouteTable.RouteTableId' \
  --output text)

# Create route to IGW
aws ec2 create-route \
  --route-table-id $RTB_ID \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id $IGW_ID

# Associate route table with subnet
aws ec2 associate-route-table \
  --subnet-id $SUBNET_ID \
  --route-table-id $RTB_ID

# Create Security Group
SG_ID=$(aws ec2 create-security-group \
  --group-name k3s-sg \
  --description "K3s Security Group" \
  --vpc-id $VPC_ID \
  --query 'GroupId' \
  --output text)

# Add ingress rules
# SSH
aws ec2 authorize-security-group-ingress \
  --group-id $SG_ID \
  --protocol tcp \
  --port 22 \
  --cidr 0.0.0.0/0

# K3s API Server
aws ec2 authorize-security-group-ingress \
  --group-id $SG_ID \
  --protocol tcp \
  --port 6443 \
  --cidr 0.0.0.0/0

# HTTP/HTTPS
aws ec2 authorize-security-group-ingress \
  --group-id $SG_ID \
  --protocol tcp \
  --port 80 \
  --cidr 0.0.0.0/0

aws ec2 authorize-security-group-ingress \
  --group-id $SG_ID \
  --protocol tcp \
  --port 443 \
  --cidr 0.0.0.0/0

# Allow all traffic within security group
aws ec2 authorize-security-group-ingress \
  --group-id $SG_ID \
  --source-group $SG_ID \
  --protocol all
```

### Step 2: Launch EC2 Instance

```bash
# Get latest Ubuntu AMI
AMI_ID=$(aws ec2 describe-images \
  --owners 099720109477 \
  --filters 'Name=name,Values=ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*' \
  --query 'sort_by(Images, &CreationDate)[-1].ImageId' \
  --output text)

# Launch instance
INSTANCE_ID=$(aws ec2 run-instances \
  --image-id $AMI_ID \
  --instance-type t3.medium \
  --key-name your-key-pair \
  --security-group-ids $SG_ID \
  --subnet-id $SUBNET_ID \
  --associate-public-ip-address \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=k3s-server}]' \
  --block-device-mappings 'DeviceName=/dev/sda1,Ebs={VolumeSize=20,VolumeType=gp3}' \
  --query 'Instances[0].InstanceId' \
  --output text)

# Get public IP
PUBLIC_IP=$(aws ec2 describe-instances \
  --instance-ids $INSTANCE_ID \
  --query 'Reservations[0].Instances[0].PublicIpAddress' \
  --output text)

echo "Instance launched: $INSTANCE_ID"
echo "Public IP: $PUBLIC_IP"
```

### Step 3: Install K3s on EC2

```bash
# SSH into instance
ssh -i your-key.pem ubuntu@$PUBLIC_IP

# Update system
sudo apt update && sudo apt upgrade -y

# Install K3s
curl -sfL https://get.k3s.io | sh -s - \
  --tls-san $PUBLIC_IP \
  --tls-san $(curl -s http://169.254.169.254/latest/meta-data/public-hostname)

# Check installation
sudo systemctl status k3s
sudo kubectl get nodes
```

### Step 4: Configure kubectl Locally

```bash
# Copy kubeconfig from EC2
scp -i your-key.pem ubuntu@$PUBLIC_IP:/etc/rancher/k3s/k3s.yaml ~/.kube/k3s-ec2-config

# Update server address
sed -i '' "s/127.0.0.1/$PUBLIC_IP/g" ~/.kube/k3s-ec2-config

# Export kubeconfig
export KUBECONFIG=~/.kube/k3s-ec2-config

# Test connection
kubectl get nodes
```

## Method 2: CloudFormation Template

### K3s Single Server CloudFormation

Save as `k3s-single-server.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'K3s Single Server on EC2'

Parameters:
  KeyName:
    Description: EC2 Key Pair for SSH access
    Type: AWS::EC2::KeyPair::KeyName
  
  InstanceType:
    Description: EC2 instance type
    Type: String
    Default: t3.medium
    AllowedValues:
      - t3.small
      - t3.medium
      - t3.large
      - t3.xlarge
  
  SSHLocation:
    Description: IP address range that can SSH
    Type: String
    Default: 0.0.0.0/0
    MinLength: '9'
    MaxLength: '18'

Resources:
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16
      EnableDnsHostnames: true
      EnableDnsSupport: true
      Tags:
        - Key: Name
          Value: k3s-vpc

  InternetGateway:
    Type: AWS::EC2::InternetGateway
    Properties:
      Tags:
        - Key: Name
          Value: k3s-igw

  AttachGateway:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref VPC
      InternetGatewayId: !Ref InternetGateway

  PublicSubnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: 10.0.1.0/24
      MapPublicIpOnLaunch: true
      AvailabilityZone: !Select [0, !GetAZs '']
      Tags:
        - Key: Name
          Value: k3s-public-subnet

  RouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref VPC
      Tags:
        - Key: Name
          Value: k3s-route-table

  Route:
    Type: AWS::EC2::Route
    DependsOn: AttachGateway
    Properties:
      RouteTableId: !Ref RouteTable
      DestinationCidrBlock: 0.0.0.0/0
      GatewayId: !Ref InternetGateway

  SubnetRouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PublicSubnet
      RouteTableId: !Ref RouteTable

  SecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: K3s Security Group
      VpcId: !Ref VPC
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: !Ref SSHLocation
        - IpProtocol: tcp
          FromPort: 6443
          ToPort: 6443
          CidrIp: 0.0.0.0/0
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0
        - IpProtocol: tcp
          FromPort: 443
          ToPort: 443
          CidrIp: 0.0.0.0/0
      Tags:
        - Key: Name
          Value: k3s-security-group

  SecurityGroupIngress:
    Type: AWS::EC2::SecurityGroupIngress
    Properties:
      GroupId: !Ref SecurityGroup
      IpProtocol: -1
      SourceSecurityGroupId: !Ref SecurityGroup

  K3sServer:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: !Ref InstanceType
      KeyName: !Ref KeyName
      ImageId: !Sub '{{resolve:ssm:/aws/service/canonical/ubuntu/server/22.04/stable/current/amd64/hvm/ebs-gp2/ami-id}}'
      NetworkInterfaces:
        - AssociatePublicIpAddress: true
          DeviceIndex: 0
          GroupSet:
            - !Ref SecurityGroup
          SubnetId: !Ref PublicSubnet
      BlockDeviceMappings:
        - DeviceName: /dev/sda1
          Ebs:
            VolumeSize: 20
            VolumeType: gp3
      UserData:
        Fn::Base64: !Sub |
          #!/bin/bash
          set -e
          
          # Update system
          apt-get update
          apt-get upgrade -y
          
          # Install K3s
          curl -sfL https://get.k3s.io | sh -s - \
            --tls-san $(curl -s http://169.254.169.254/latest/meta-data/public-ipv4) \
            --tls-san $(curl -s http://169.254.169.254/latest/meta-data/public-hostname)
          
          # Wait for K3s to be ready
          sleep 30
          
          # Create a marker file
          touch /tmp/k3s-installed
      Tags:
        - Key: Name
          Value: k3s-server

Outputs:
  ServerPublicIP:
    Description: Public IP of K3s server
    Value: !GetAtt K3sServer.PublicIp
  
  ServerPublicDNS:
    Description: Public DNS of K3s server
    Value: !GetAtt K3sServer.PublicDnsName
  
  SSHCommand:
    Description: SSH command to connect
    Value: !Sub 'ssh -i ${KeyName}.pem ubuntu@${K3sServer.PublicIp}'
  
  KubeconfigCommand:
    Description: Command to get kubeconfig
    Value: !Sub 'scp -i ${KeyName}.pem ubuntu@${K3sServer.PublicIp}:/etc/rancher/k3s/k3s.yaml ~/.kube/config'
```

Deploy the stack:

```bash
# Deploy CloudFormation stack
aws cloudformation create-stack \
  --stack-name k3s-cluster \
  --template-body file://k3s-single-server.yaml \
  --parameters ParameterKey=KeyName,ParameterValue=your-key-pair

# Wait for stack to complete
aws cloudformation wait stack-create-complete \
  --stack-name k3s-cluster

# Get outputs
aws cloudformation describe-stacks \
  --stack-name k3s-cluster \
  --query 'Stacks[0].Outputs'
```

## Method 3: Terraform Deployment

### Create Terraform Configuration

Create `main.tf`:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

# VPC
resource "aws_vpc" "k3s" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name = "k3s-vpc"
  }
}

# Internet Gateway
resource "aws_internet_gateway" "k3s" {
  vpc_id = aws_vpc.k3s.id

  tags = {
    Name = "k3s-igw"
  }
}

# Public Subnet
resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.k3s.id
  cidr_block              = "10.0.1.0/24"
  map_public_ip_on_launch = true
  availability_zone       = data.aws_availability_zones.available.names[0]

  tags = {
    Name = "k3s-public-subnet"
  }
}

# Route Table
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.k3s.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.k3s.id
  }

  tags = {
    Name = "k3s-public-rt"
  }
}

resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}

# Security Group
resource "aws_security_group" "k3s" {
  name        = "k3s-sg"
  description = "K3s Security Group"
  vpc_id      = aws_vpc.k3s.id

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 6443
    to_port     = 6443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port = 0
    to_port   = 0
    protocol  = "-1"
    self      = true
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "k3s-sg"
  }
}

# K3s Server Instance
resource "aws_instance" "k3s_server" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = var.instance_type
  key_name      = var.key_name
  subnet_id     = aws_subnet.public.id

  vpc_security_group_ids = [aws_security_group.k3s.id]

  root_block_device {
    volume_size = 20
    volume_type = "gp3"
  }

  user_data = templatefile("${path.module}/user-data.sh", {
    k3s_version = var.k3s_version
  })

  tags = {
    Name = "k3s-server"
  }
}

# Data sources
data "aws_availability_zones" "available" {
  state = "available"
}

data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

# Outputs
output "server_public_ip" {
  value = aws_instance.k3s_server.public_ip
}

output "server_public_dns" {
  value = aws_instance.k3s_server.public_dns
}

output "ssh_command" {
  value = "ssh -i ${var.key_name}.pem ubuntu@${aws_instance.k3s_server.public_ip}"
}
```

Create `variables.tf`:

```hcl
variable "aws_region" {
  description = "AWS region"
  type        = string
  default     = "us-east-1"
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.medium"
}

variable "key_name" {
  description = "EC2 key pair name"
  type        = string
}

variable "k3s_version" {
  description = "K3s version"
  type        = string
  default     = "v1.27.4+k3s1"
}
```

Create `user-data.sh`:

```bash
#!/bin/bash
set -e

# Update system
apt-get update
apt-get upgrade -y

# Get instance metadata
PUBLIC_IP=$(curl -s http://169.254.169.254/latest/meta-data/public-ipv4)
PUBLIC_DNS=$(curl -s http://169.254.169.254/latest/meta-data/public-hostname)

# Install K3s
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=${k3s_version} sh -s - \
  --tls-san $PUBLIC_IP \
  --tls-san $PUBLIC_DNS

# Wait for K3s
sleep 30

echo "K3s installation complete!"
```

Deploy with Terraform:

```bash
# Initialize Terraform
terraform init

# Plan deployment
terraform plan -var="key_name=your-key-pair"

# Apply configuration
terraform apply -var="key_name=your-key-pair" -auto-approve

# Get outputs
terraform output

# Destroy when done
terraform destroy -var="key_name=your-key-pair" -auto-approve
```

## High Availability Setup on EC2

### Using Embedded etcd (Recommended)

```bash
# Launch 3 server instances (use CloudFormation/Terraform for multiple)

# Server 1 (Initialize cluster)
curl -sfL https://get.k3s.io | sh -s - server \
  --cluster-init \
  --tls-san $(curl -s http://169.254.169.254/latest/meta-data/public-ipv4)

# Get token
K3S_TOKEN=$(sudo cat /var/lib/rancher/k3s/server/node-token)

# Server 2 & 3 (Join cluster)
curl -sfL https://get.k3s.io | K3S_TOKEN=$K3S_TOKEN sh -s - server \
  --server https://<server1-private-ip>:6443 \
  --tls-san $(curl -s http://169.254.169.254/latest/meta-data/public-ipv4)
```

### Using Application Load Balancer

```bash
# Create ALB for K3s API (port 6443)
# Point K3s servers to ALB DNS
# Configure health checks on /livez endpoint
```

## Storage Options on EC2

### EBS Volumes

```bash
# Create and attach EBS volume via AWS CLI/Console

# Format and mount
sudo mkfs.ext4 /dev/xvdf
sudo mkdir -p /mnt/data
sudo mount /dev/xvdf /mnt/data

# Add to fstab
echo '/dev/xvdf /mnt/data ext4 defaults,nofail 0 2' | sudo tee -a /etc/fstab

# Configure K3s to use this path
# Create StorageClass or modify local-path-provisioner
```

### EFS Integration

```bash
# Install EFS CSI driver
kubectl apply -k "github.com/kubernetes-sigs/aws-efs-csi-driver/deploy/kubernetes/overlays/stable/?ref=release-1.5"

# Create StorageClass
kubectl apply -f - <<EOF
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: efs-sc
provisioner: efs.csi.aws.com
parameters:
  provisioningMode: efs-ap
  fileSystemId: fs-xxxxxxxxx
  directoryPerms: "700"
EOF
```

## Monitoring and Logging

### CloudWatch Integration

```bash
# Install CloudWatch agent
wget https://s3.amazonaws.com/amazoncloudwatch-agent/ubuntu/amd64/latest/amazon-cloudwatch-agent.deb
sudo dpkg -i -E ./amazon-cloudwatch-agent.deb

# Configure agent to collect K3s logs
# /var/log/syslog (contains K3s logs)
```

## Cost Optimization

### Instance Selection
- **Development**: t3.small ($15/month)
- **Small Production**: t3.medium ($30/month)
- **Production**: t3.large+ or compute-optimized

### Spot Instances

```bash
# Use spot instances for agent nodes
# Configure auto-scaling with spot fleet
# Keep servers on on-demand instances
```

## Cleanup

```bash
# Terminate instances
aws ec2 terminate-instances --instance-ids $INSTANCE_ID

# Delete CloudFormation stack
aws cloudformation delete-stack --stack-name k3s-cluster

# Terraform destroy
terraform destroy -var="key_name=your-key-pair"
```

## Best Practices for EC2

1. **Use IMDSv2**: Enhanced security for instance metadata
2. **Enable CloudWatch monitoring**: Track resource usage
3. **Use Systems Manager**: Manage instances without SSH
4. **Implement backup strategy**: Snapshot EBS volumes regularly
5. **Use Auto Scaling**: For agent nodes
6. **Configure ALB health checks**: Monitor cluster health
7. **Use private subnets**: For agent nodes when possible
8. **Enable VPC Flow Logs**: Network monitoring
9. **Tag all resources**: Cost tracking and management
10. **Use IAM roles**: Avoid hardcoding credentials

## Next Steps

- Configure persistent storage with EBS/EFS
- Set up monitoring with CloudWatch
- Implement CI/CD pipeline
- Configure auto-scaling for agent nodes

## Additional Resources

- [K3s on AWS Best Practices](https://docs.k3s.io/installation/requirements)
- [AWS EC2 Documentation](https://docs.aws.amazon.com/ec2/)
- [K3s GitHub](https://github.com/k3s-io/k3s)
