# K3s Complete Course

## 🎯 Course Overview

This comprehensive course covers K3s (Lightweight Kubernetes) deployment and management across multiple platforms including macOS, Windows, Linux, AWS EC2, and Azure VMs.

### What is K3s?

K3s is a lightweight, certified Kubernetes distribution built for IoT & Edge computing, designed to be easy to install and operate with minimal resource requirements (~512MB RAM).

## 📚 Course Structure

### Module 1: Introduction to K3s
- [Lesson 1.1: What is K3s and Why Use It?](./module-01-introduction/lesson-1.1-what-is-k3s.md)
- [Lesson 1.2: K3s vs K8s Comparison](./module-01-introduction/lesson-1.2-k3s-vs-k8s.md)
- [Lesson 1.3: K3s Architecture](./module-01-introduction/lesson-1.3-architecture.md)

### Module 2: Installation on Different Platforms
- [Lesson 2.1: Installing K3s on macOS](./module-02-installation/lesson-2.1-install-macos.md)
- [Lesson 2.2: Installing K3s on Windows](./module-02-installation/lesson-2.2-install-windows.md)
- [Lesson 2.3: Installing K3s on Linux](./module-02-installation/lesson-2.3-install-linux.md)
- [Lesson 2.4: Installing K3s on AWS EC2](./module-02-installation/lesson-2.4-install-ec2.md)
- [Lesson 2.5: Installing K3s on Azure VMs](./module-02-installation/lesson-2.5-install-azure.md)

### Module 3: K3s Fundamentals
- [Lesson 3.1: K3s CLI and Configuration](./module-03-fundamentals/lesson-3.1-cli-basics.md)
- [Lesson 3.2: Working with Nodes](./module-03-fundamentals/lesson-3.2-nodes.md)
- [Lesson 3.3: Pods and Deployments](./module-03-fundamentals/lesson-3.3-pods-deployments.md)
- [Lesson 3.4: Services and Networking](./module-03-fundamentals/lesson-3.4-services-networking.md)

### Module 4: Multi-Node Clusters
- [Lesson 4.1: Setting up a Multi-Node Cluster](./module-04-multi-node/lesson-4.1-multi-node-setup.md)
- [Lesson 4.2: High Availability Configuration](./module-04-multi-node/lesson-4.2-ha-setup.md)
- [Lesson 4.3: Load Balancing](./module-04-multi-node/lesson-4.3-load-balancing.md)

### Module 5: Storage and Persistence
- [Lesson 5.1: Local Path Provisioner](./module-05-storage/lesson-5.1-local-storage.md)
- [Lesson 5.2: Persistent Volumes](./module-05-storage/lesson-5.2-persistent-volumes.md)
- [Lesson 5.3: Cloud Storage Integration](./module-05-storage/lesson-5.3-cloud-storage.md)

### Module 6: Networking and Ingress
- [Lesson 6.1: Traefik Ingress Controller](./module-06-networking/lesson-6.1-traefik.md)
- [Lesson 6.2: Network Policies](./module-06-networking/lesson-6.2-network-policies.md)
- [Lesson 6.3: SSL/TLS Configuration](./module-06-networking/lesson-6.3-ssl-tls.md)

### Module 7: Security
- [Lesson 7.1: RBAC and Service Accounts](./module-07-security/lesson-7.1-rbac.md)
- [Lesson 7.2: Secrets Management](./module-07-security/lesson-7.2-secrets.md)
- [Lesson 7.3: Security Best Practices](./module-07-security/lesson-7.3-best-practices.md)

### Module 8: Monitoring and Logging
- [Lesson 8.1: Monitoring with Prometheus](./module-08-monitoring/lesson-8.1-prometheus.md)
- [Lesson 8.2: Logging with Loki](./module-08-monitoring/lesson-8.2-loki.md)
- [Lesson 8.3: Visualization with Grafana](./module-08-monitoring/lesson-8.3-grafana.md)

### Module 9: CI/CD Integration
- [Lesson 9.1: GitOps with ArgoCD](./module-09-cicd/lesson-9.1-argocd.md)
- [Lesson 9.2: GitHub Actions Integration](./module-09-cicd/lesson-9.2-github-actions.md)
- [Lesson 9.3: Automated Deployments](./module-09-cicd/lesson-9.3-automated-deployments.md)

### Module 10: Production Best Practices
- [Lesson 10.1: Backup and Recovery](./module-10-production/lesson-10.1-backup-recovery.md)
- [Lesson 10.2: Upgrades and Maintenance](./module-10-production/lesson-10.2-upgrades.md)
- [Lesson 10.3: Troubleshooting](./module-10-production/lesson-10.3-troubleshooting.md)

## 🛠️ Hands-On Labs

- [Lab 1: Deploy Your First Application](./labs/lab-01-first-deployment.md)
- [Lab 2: Multi-Tier Application Deployment](./labs/lab-02-multi-tier-app.md)
- [Lab 3: Setting up CI/CD Pipeline](./labs/lab-03-cicd-pipeline.md)
- [Lab 4: Monitoring Stack Deployment](./labs/lab-04-monitoring-stack.md)
- [Lab 5: Production Cluster Setup](./labs/lab-05-production-cluster.md)

## 📋 Prerequisites

- Basic understanding of Docker and containers
- Familiarity with command-line interfaces
- Basic networking knowledge
- (Optional) Cloud platform account (AWS or Azure)

## 🚀 Getting Started

### Self-Paced Learning
1. Choose your platform from Module 2
2. Follow the installation guide
3. Complete the fundamentals in Module 3
4. Progress through advanced modules based on your needs

### 🎓 Instructor-Led Training

Looking for a structured training program? Check out our **[Comprehensive Training Course](./TRAINING-COURSE.md)** which includes:
- **16-20 hour instructor-led format** (4 half-days or 2 full weekends)
- **Detailed daily schedules** with learning objectives
- **5 hands-on labs** with step-by-step instructions
- **Quick-start installation guides** for all platforms (including Colima/Lima for macOS)
- **Capstone project** with assessment rubric
- **Cost management** and optimization tips ($75-85 for full course)
- **Troubleshooting playbook** for common issues
- **CI/CD integration** with GitHub Actions
- **Advanced topics**: Longhorn storage, Prometheus/Grafana monitoring, Velero backup/restore

Perfect for DevOps/Cloud Engineers, SREs, and corporate training programs!

## 📖 Additional Resources

- [Cheat Sheet](./resources/cheat-sheet.md) - Quick command reference
- [Training Course](./TRAINING-COURSE.md) - Comprehensive instructor-led program
- [Troubleshooting Guide](./resources/troubleshooting-guide.md)
- [Common Patterns](./resources/common-patterns.md)
- [Sample Applications](./resources/sample-apps/)

## 🤝 Contributing

This course is open for contributions. Feel free to submit issues or pull requests.

## 📝 License

MIT License
