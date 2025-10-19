# K3s Course - Getting Started Guide

## Welcome to the K3s Complete Course! 🚀

This comprehensive course teaches you everything about K3s (Lightweight Kubernetes) across all major platforms: macOS, Windows, Linux, AWS EC2, and Azure VMs.

## 📁 Course Structure

### What's Included

```
k3s/
├── README.md                          # Course overview and structure
├── module-01-introduction/            # Introduction to K3s
│   ├── lesson-1.1-what-is-k3s.md
│   ├── lesson-1.2-k3s-vs-k8s.md
│   └── lesson-1.3-architecture.md
├── module-02-installation/            # Platform-specific installations
│   ├── lesson-2.1-install-macos.md
│   ├── lesson-2.2-install-windows.md
│   ├── lesson-2.3-install-linux.md
│   ├── lesson-2.4-install-ec2.md
│   └── lesson-2.5-install-azure.md
├── labs/                              # Hands-on practice
│   └── lab-01-first-deployment.md
└── resources/                         # Reference materials
    └── cheat-sheet.md
```

## 🎯 Learning Path

### For Complete Beginners

1. **Start with Module 1** - Understanding K3s
   - Read Lesson 1.1 to understand what K3s is
   - Review Lesson 1.2 to see how it compares to Kubernetes
   - Study Lesson 1.3 to learn the architecture

2. **Choose Your Platform** (Module 2)
   - **macOS users**: Lesson 2.1
   - **Windows users**: Lesson 2.2
   - **Linux users**: Lesson 2.3
   - **AWS users**: Lesson 2.4
   - **Azure users**: Lesson 2.5

3. **Complete Lab 1** - Deploy Your First Application
   - Hands-on practice with real deployments

4. **Keep the Cheat Sheet handy** - Quick reference for commands

### For Experienced Kubernetes Users

1. **Quick review**: Lesson 1.2 (K3s vs K8s comparison)
2. **Jump to your platform**: Module 2, pick your lesson
3. **Explore advanced features**: Architecture deep dive (Lesson 1.3)
4. **Try the labs**: Hands-on practice

## 🛠️ What You'll Learn

### Core Skills
- ✅ Install K3s on any platform
- ✅ Deploy applications to K3s
- ✅ Configure networking and ingress
- ✅ Manage storage and persistence
- ✅ Scale applications
- ✅ Troubleshoot common issues
- ✅ Set up high availability
- ✅ Implement best practices

### Platform-Specific Knowledge
- **macOS**: k3d, Rancher Desktop, Multipass
- **Windows**: WSL 2, k3d, Rancher Desktop, Multipass
- **Linux**: Native K3s installation and clustering
- **AWS EC2**: CloudFormation, Terraform, manual setup
- **Azure**: ARM templates, Terraform, Azure CLI

## 🚀 Quick Start (5 Minutes)

### Want to try K3s right now?

**On Linux:**
```bash
curl -sfL https://get.k3s.io | sh -
sudo kubectl get nodes
```

**On macOS/Windows with Docker:**
```bash
# Install k3d
brew install k3d  # macOS
# or
choco install k3d  # Windows

# Create cluster
k3d cluster create demo
kubectl get nodes
```

## 📚 Module Details

### Module 1: Introduction to K3s (30 minutes)
Learn what K3s is, why it's useful, and how it differs from standard Kubernetes. Understand the architecture and components.

**Key Topics:**
- What is K3s and its benefits
- K3s vs Kubernetes comparison
- Architecture and components
- Use cases and scenarios

### Module 2: Installation (1-2 hours per platform)
Detailed installation guides for each platform with multiple methods, configuration options, and troubleshooting.

**Covered Platforms:**
- macOS (k3d, Rancher Desktop, Multipass)
- Windows (WSL 2, k3d, Rancher Desktop, Multipass)
- Linux (Native installation, multi-node setup)
- AWS EC2 (CLI, CloudFormation, Terraform)
- Azure VMs (CLI, ARM Templates, Terraform)

### Labs: Hands-On Practice (45 minutes each)
Real-world scenarios and practical exercises to reinforce your learning.

**Lab 1: Deploy Your First Application**
- Multi-tier application stack
- Database with persistence
- Frontend and backend services
- Ingress configuration
- Scaling and updates

## 🎓 Prerequisites

### Required
- Basic command-line knowledge
- Understanding of containers (Docker basics)
- Text editor familiarity

### Helpful but Not Required
- Basic networking concepts
- YAML syntax knowledge
- Previous Kubernetes experience
- Cloud platform experience (for AWS/Azure modules)

## 💻 System Requirements

### Minimum
- **CPU**: 1 core
- **RAM**: 512MB for K3s (2GB+ recommended)
- **Disk**: 10GB free space
- **OS**: Modern macOS, Windows 10/11, or Linux

### Recommended for Learning
- **CPU**: 2+ cores
- **RAM**: 4GB+
- **Disk**: 20GB+ free space
- **Internet**: Stable connection for downloads

## 🔧 Tools You'll Use

### Required Tools
- `kubectl` - Kubernetes command-line tool
- Terminal/Command Prompt
- Text editor (VS Code recommended)

### Platform-Specific
- **macOS/Windows**: Docker Desktop, k3d, or Rancher Desktop
- **Linux**: curl, systemd
- **AWS**: AWS CLI, optionally Terraform
- **Azure**: Azure CLI, optionally Terraform

## 📖 How to Use This Course

### Self-Paced Learning
1. Work through modules sequentially
2. Complete hands-on labs after each module
3. Use the cheat sheet as reference
4. Practice, practice, practice!

### Quick Reference
- Jump to specific platform installations
- Use cheat sheet for command reference
- Refer to troubleshooting sections as needed

### Certification Prep
- Complete all modules and labs
- Practice on multiple platforms
- Build your own projects
- Contribute to open source

## 🎯 Learning Objectives

By the end of this course, you'll be able to:

1. **Understand K3s**
   - Explain what K3s is and its use cases
   - Compare K3s to standard Kubernetes
   - Describe K3s architecture

2. **Install K3s**
   - Install K3s on any supported platform
   - Configure K3s for different scenarios
   - Set up multi-node clusters

3. **Deploy Applications**
   - Deploy containerized applications
   - Configure networking and services
   - Manage persistent storage
   - Set up ingress controllers

4. **Operate K3s**
   - Scale applications
   - Update and rollback deployments
   - Monitor cluster health
   - Troubleshoot common issues

5. **Production Skills**
   - Implement high availability
   - Configure security
   - Optimize performance
   - Follow best practices

## 🤝 Community and Support

### Getting Help
- Check the troubleshooting sections in each lesson
- Review the cheat sheet for command reference
- Consult official K3s documentation
- Join K3s community forums

### Contributing
This course is open for improvements:
- Report issues or errors
- Suggest new content
- Share your experiences
- Contribute examples

## 📝 Tips for Success

1. **Hands-On Practice**: Don't just read, actually run the commands
2. **Take Notes**: Document your learnings and configurations
3. **Experiment**: Try variations of the examples
4. **Break Things**: Learn by troubleshooting (in safe environments!)
5. **Build Projects**: Apply what you learn to real scenarios
6. **Stay Curious**: Explore beyond the course content

## 🗺️ Your Learning Journey

```
Start Here → Module 1 → Choose Platform → Module 2 → Lab 1 → Advanced Topics
     ↓           ↓            ↓              ↓          ↓            ↓
  Overview   Foundation   Installation   Practice   Projects   Production
```

## ⏱️ Estimated Time Commitment

- **Quick Start**: 1 hour (install + basic usage)
- **Module 1**: 30-45 minutes
- **Module 2**: 1-2 hours per platform
- **Labs**: 45 minutes each
- **Complete Course**: 10-15 hours total
- **Mastery**: Ongoing practice!

## 🎓 Next Steps After This Course

1. **Advanced Kubernetes Topics**
   - StatefulSets and DaemonSets
   - Custom Resource Definitions (CRDs)
   - Operators and controllers

2. **DevOps Integration**
   - CI/CD with K3s
   - GitOps workflows
   - Infrastructure as Code

3. **Production Deployment**
   - Security hardening
   - Monitoring and logging
   - Backup and disaster recovery
   - Cost optimization

4. **Specialization**
   - Edge computing with K3s
   - IoT deployments
   - Multi-cluster management
   - Service mesh integration

## 📚 Additional Resources

### Official Documentation
- [K3s Documentation](https://docs.k3s.io/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [CNCF Landscape](https://landscape.cncf.io/)

### Community
- [K3s GitHub](https://github.com/k3s-io/k3s)
- [Rancher Community](https://rancher.com/community)
- [CNCF Slack](https://slack.cncf.io/)

### Tools
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [k3d](https://k3d.io/)
- [Rancher Desktop](https://rancherdesktop.io/)
- [k9s](https://k9scli.io/) - Terminal UI for Kubernetes

## 🎉 Ready to Start?

1. **Read the README.md** for complete course overview
2. **Start with Module 1** to build your foundation
3. **Pick your platform** and follow the installation guide
4. **Complete Lab 1** to get hands-on experience
5. **Keep learning** and building!

---

**Remember**: The best way to learn K3s is by doing. Don't be afraid to experiment, break things (in safe environments), and learn from mistakes. The K3s community is here to help!

**Happy Learning! 🚀**
