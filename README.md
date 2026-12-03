# 🎬 Netflix Clone – End-to-End DevSecOps CI/CD Project

## 📌 Project Overview

This project demonstrates the implementation of an end-to-end **DevSecOps CI/CD pipeline** for a Netflix Clone application.

The application is integrated with Jenkins to automate the build, code quality analysis, security scanning, Docker image creation, and deployment process.

The main objective is to implement automation, security, and continuous delivery practices using industry-standard DevOps tools.

## 🏗️ Project Architecture
![Netflix Clone DevSecOps Architecture](upsampled_img_14927741036840648404.png)
![Netflix Clone DevSecOps Architecture](images/architecture.png)

## 🛠️ Technologies Used

| Category | Tools |
|---|---|
| Cloud Platform | AWS EC2 |
| Source Code Management | Git, GitHub |
| CI/CD | Jenkins |
| Build Tool | Node.js, Yarn |
| Code Quality | SonarQube |
| Dependency Scanning | OWASP Dependency-Check |
| Container Security | Trivy |
| Containerization | Docker |
| Notifications | Email |
| Operating System | Ubuntu Linux |

## 🚀 Project Workflow

1. Developer pushes application code to GitHub.
2. Jenkins fetches the latest source code.
3. Node.js dependencies are installed.
4. Application tests are executed.
5. SonarQube performs static code analysis.
6. SonarQube Quality Gate validates code quality.
7. OWASP Dependency-Check scans application dependencies.
8. Trivy scans the Docker image for vulnerabilities.
9. Docker builds the application image.
10. Jenkins sends pipeline status notifications.

## 📋 Prerequisites

Before starting the project, make sure you have:

- AWS account
- Ubuntu EC2 instance
- Git and GitHub account
- Java (required for Jenkins)
- Jenkins
- Node.js and Yarn
- SonarQube
- Docker
- OWASP Dependency-Check Jenkins plugin
- Trivy

## ⚙️ Installation and Configuration

### 1. Launch AWS EC2 Instance

1. Log in to the AWS Management Console.
2. Navigate to EC2.
3. Launch an Ubuntu instance.
4. Configure the security group to allow the required ports.

| Port | Purpose |
|---|---|
| 22 | SSH |
| 8080 | Jenkins |
| 9000 | SonarQube |
| 80 | Application HTTP access |

Use appropriate source IP restrictions instead of exposing administration ports publicly.

Connect to the instance:

```bash
ssh -i your-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

### 2. Update Ubuntu Packages

```bash
sudo apt update
sudo apt upgrade -y
```

### 3. Install Java

```bash
sudo apt install fontconfig openjdk-21-jre -y
```

Verify:

```bash
java -version
```

### 4. Install Jenkins

Add the Jenkins repository and install Jenkins using the official installation instructions:

https://www.jenkins.io/doc/book/installing/linux/

Start Jenkins:

```bash
sudo systemctl enable jenkins
sudo systemctl start jenkins
sudo systemctl status jenkins
```

Access Jenkins:

```text
http://YOUR_EC2_PUBLIC_IP:8080
```

Retrieve the initial password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Complete the initial Jenkins setup and install the required plugins.

### 5. Install Docker

```bash
sudo apt install docker.io -y

sudo systemctl enable docker
sudo systemctl start docker

sudo usermod -aG docker ubuntu
sudo usermod -aG docker jenkins
```

Verify:

```bash
docker --version
```

Restart Jenkins after configuring its Docker permissions:

```bash
sudo systemctl restart jenkins
```

### 6. Install Node.js and Yarn

Install the Node.js version compatible with the application.

Verify:

```bash
node -v
npm -v
yarn -v
```

You can also configure NodeJS through Jenkins Global Tool Configuration.

### 7. Install SonarQube

Run SonarQube using Docker:

```bash
docker run -d \
  --name sonar \
  -p 9000:9000 \
  sonarqube:lts-community
```

Access:

```text
http://YOUR_EC2_PUBLIC_IP:9000
```

Configure the following in Jenkins:

- SonarQube Scanner
- SonarQube Server URL
- SonarQube Authentication Token
- SonarQube project key

### 8. Install Trivy

Follow the official Ubuntu installation instructions:

https://trivy.dev/latest/getting-started/installation/

Verify:

```bash
trivy --version
```

### 9. Configure OWASP Dependency-Check

1. Open Jenkins Dashboard.
2. Navigate to Manage Jenkins.
3. Select Plugins.
4. Install OWASP Dependency-Check.
5. Configure Dependency-Check under Global Tool Configuration.
6. Configure the tool name in your Jenkins pipeline.

## 🔗 GitHub Repository Integration

Clone the project:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd YOUR_PROJECT_DIRECTORY
```

Configure GitHub credentials in Jenkins.

Create a Jenkins Pipeline job and connect it to your GitHub repository.

## 📊 Monitoring and Observability

This project integrates Prometheus, Grafana, and Node Exporter to monitor infrastructure and visualize system-level metrics.

### Monitoring Architecture

Monitoring workflow:

1. Node Exporter collects EC2 system metrics.
2. Prometheus scrapes metrics from Node Exporter.
3. Grafana connects to Prometheus as a data source.
4. Grafana dashboards visualize CPU, memory, disk, and network utilization.

### 1. Install Prometheus

Update packages:

```bash
sudo apt update
sudo apt install prometheus -y
```

Enable and start Prometheus:

```bash
sudo systemctl enable prometheus
sudo systemctl start prometheus
sudo systemctl status prometheus
```

Verify installation:

```bash
prometheus --version
```

Access Prometheus:

```text
http://YOUR_EC2_PUBLIC_IP:9090
```

### 2. Install Node Exporter

Node Exporter collects Linux system metrics such as CPU, memory, disk, and network statistics.

Download Node Exporter:

```bash
cd /tmp

wget https://github.com/prometheus/node_exporter/releases/latest/download/node_exporter-linux-amd64.tar.gz

tar -xvf node_exporter-linux-amd64.tar.gz
```

Move the binary:

```bash
sudo mv node_exporter-*/node_exporter /usr/local/bin/
```

Create a system user:

```bash
sudo useradd --no-create-home --shell /usr/sbin/nologin node_exporter
```

Create a systemd service:

```bash
sudo nano /etc/systemd/system/node_exporter.service
```

Add:

```ini
[Unit]
Description=Prometheus Node Exporter
After=network.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
```

Start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable node_exporter
sudo systemctl start node_exporter
sudo systemctl status node_exporter
```

Verify metrics:

```text
http://YOUR_EC2_PUBLIC_IP:9100/metrics
```

### 3. Configure Prometheus to Monitor Node Exporter

Edit the Prometheus configuration:

```bash
sudo nano /etc/prometheus/prometheus.yml
```

Add the following scrape configuration under `scrape_configs`:

```yaml
scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['localhost:9100']
```

For monitoring another EC2 instance, replace `localhost` with its private IP address:

```yaml
  - job_name: 'node-exporter'
    static_configs:
      - targets: ['172.31.x.x:9100']
```

Restart Prometheus:

```bash
sudo systemctl restart prometheus
```

Check the targets:

```text
http://YOUR_EC2_PUBLIC_IP:9090/targets
```

The Node Exporter target should show as UP.

**Important:** When monitoring remote EC2 instances, allow TCP port 9100 from the Prometheus server's private IP or security group. Use private IP addresses for communication within the same VPC.

### 4. Install Grafana

Install the required packages:

```bash
sudo apt-get install -y apt-transport-https software-properties-common wget
```

Add the Grafana GPG key:

```bash
sudo mkdir -p /etc/apt/keyrings/

wget -q -O - https://apt.grafana.com/gpg.key | \
  gpg --dearmor | \
  sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null
```

Add the Grafana repository:

```bash
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" | \
  sudo tee /etc/apt/sources.list.d/grafana.list
```

Install Grafana:

```bash
sudo apt-get update
sudo apt-get install grafana -y
```

Start Grafana:

```bash
sudo systemctl enable grafana-server
sudo systemctl start grafana-server
sudo systemctl status grafana-server
```

Access Grafana:

```text
http://YOUR_EC2_PUBLIC_IP:3000
```

Default login:

```text
Username: admin
Password: admin
```

Change the default password when prompted.

### 5. Configure Prometheus as Grafana Data Source

1. Log in to Grafana.
2. Navigate to Connections → Data Sources.
3. Click Add data source.
4. Select Prometheus.
5. Enter the Prometheus URL:

```text
http://localhost:9090
```

6. Click Save & Test.

If Grafana and Prometheus are installed on different machines, use the Prometheus server's private IP address instead.

### 6. Import Node Exporter Dashboard

1. Open Grafana.
2. Navigate to Dashboards.
3. Click New → Import.
4. Enter dashboard ID:

```text
1860
```

5. Select your Prometheus data source.
6. Click Import.

You can now monitor:

- CPU utilization
- Memory utilization
- Disk usage
- Network traffic
- System uptime
- Filesystem metrics

---

## ☸️ Kubernetes Installation and Configuration

Kubernetes is used to orchestrate containerized applications, manage application deployments, and provide scalable container management.

### 1. Install kubectl

Download the latest stable kubectl release:

```bash
sudo apt-get update
sudo apt-get install -y curl

curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

Verify:

```bash
kubectl version --client
```

### 2. Install Minikube (Local Kubernetes Cluster)

Install Docker:

```bash
sudo apt install docker.io -y

sudo systemctl enable docker
sudo systemctl start docker
```

Install Minikube:

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64

sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

Start the Kubernetes cluster:

```bash
minikube start --driver=docker
```

Verify:

```bash
kubectl get nodes
kubectl get pods -A
```

### 3. Install Helm

Helm is a Kubernetes package manager used to deploy and manage applications.

Install Helm:

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

Verify:

```bash
helm version
```

### 4. Create a Kubernetes Deployment

Create a deployment YAML file:

```bash
nano netflix-deployment.yaml
```

Add:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: netflix-app
  labels:
    app: netflix-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: netflix-app
  template:
    metadata:
      labels:
        app: netflix-app
    spec:
      containers:
      - name: netflix-app
        image: saisomasekhar27/netflix:latest
        ports:
        - containerPort: 80
```

Apply the deployment:

```bash
kubectl apply -f netflix-deployment.yaml
```

Verify:

```bash
kubectl get deployments
kubectl get pods
```

### 5. Create Kubernetes Service

Create a service YAML file:

```bash
nano netflix-service.yaml
```

Add:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: netflix-app
  labels:
    app: netflix-app
spec:
  type: NodePort
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30007
  selector:
    app: netflix-app
```

Apply:

```bash
kubectl apply -f netflix-service.yaml
```

Verify:

```bash
kubectl get services
```

For Minikube, access the application:

```bash
minikube service netflix-service
```

### 6. Kubernetes Useful Commands

```bash
# Get cluster nodes
kubectl get nodes

# Get all pods
kubectl get pods -A

# Get deployments
kubectl get deployments

# Get services
kubectl get services

# Describe pod
kubectl describe pod POD_NAME

# View pod logs
kubectl logs POD_NAME

# Scale deployment
kubectl scale deployment netflix-clone --replicas=3

# Delete deployment
kubectl delete -f netflix-deployment.yaml

# Delete service
kubectl delete -f netflix-service.yaml
```

### 7. Deploy Kubernetes Monitoring (Optional)

For Kubernetes cluster monitoring, you can deploy the Prometheus and Grafana stack using Helm.

Add the Prometheus Community repository:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm repo update
```

Create a monitoring namespace:

```bash
kubectl create namespace monitoring
```

Install the monitoring stack:

```bash
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring
```

Verify:

```bash
kubectl get pods -n monitoring
kubectl get services -n monitoring
```

Access Grafana using port forwarding:

```bash
kubectl port-forward svc/monitoring-grafana 3000:80 -n monitoring
```

Open:

```text
http://localhost:3000
```

Retrieve the Grafana admin password (default chart secret):

```bash
kubectl get secret monitoring-grafana \
  -n monitoring \
  -o jsonpath="{.data.admin-password}" | base64 --decode

echo
```

The chart also deploys Prometheus, Alertmanager, and node-exporter components. Avoid installing duplicate Node Exporter instances on the same nodes if this monitoring stack already manages them.

---

## 📈 Monitoring and Kubernetes Benefits

- Real-time infrastructure monitoring using Prometheus.
- Linux server metrics collection using Node Exporter.
- Dashboard visualization using Grafana.
- Container orchestration using Kubernetes.
- Application deployment and scaling.
- Monitoring Kubernetes nodes and workloads.
- Improved infrastructure visibility and troubleshooting.

## 🔄 Jenkins CI/CD Pipeline

The pipeline automates the following stages:

| Stage | Description |
|---|---|
| Clean Workspace | Removes previous build files |
| Git Checkout | Pulls source code from GitHub |
| Install Dependencies | Installs Node.js dependencies |
| Test | Executes application tests |
| SonarQube Analysis | Performs static code analysis |
| Quality Gate | Checks SonarQube quality status |
| OWASP Scan | Identifies vulnerable dependencies |
| Docker Build | Creates the Docker image |
| Trivy Scan | Scans image vulnerabilities |
| Deployment | Deploys the application using the configured deployment method |
| Email Notification | Sends pipeline execution status |

## 🐳 Docker Commands

Build Docker image:

```bash
docker build -t netflix-clone .
```

List Docker images:

```bash
docker images
```

Run the application:

```bash
docker run -d \
  --name netflix-clone \
  -p 80:80 \
  netflix-clone
```

Check running containers:

```bash
docker ps
```

Access the application:

```text
http://YOUR_EC2_PUBLIC_IP
```

Adjust the container port mapping according to your Dockerfile and application configuration.

## 🔍 Security Scanning

### SonarQube

Used to identify:
- Code quality issues
- Bugs
- Code smells
- Security hotspots

### OWASP Dependency-Check

Used to identify known vulnerabilities in third-party dependencies.

### Trivy

Used to scan Docker images for:
- Critical vulnerabilities
- High vulnerabilities
- Medium vulnerabilities
- Low vulnerabilities

## 📸 Project Screenshots

### 1. Jenkins Pipeline Execution

![Jenkins Dashboard](<jenkins success.png>)

### 2. SonarQube Code Analysis

![SonarQube Analysis](sonarqube.png)

### 3. Docker Images and Containers

![Docker Containers](<Screenshot 2026-12-03 122719.png>)

### 4. Netflix Clone Application

![Netflix Clone Application](netflix.png)

### 5. Grafana Dashboards

![](linux-grafana.png)

![](grafana-cluster.png)

![](grafana-jenkins.png)

## 🎯 Key Learnings

- Implemented an end-to-end CI/CD pipeline using Jenkins.
- Integrated GitHub with Jenkins for automated source code checkout.
- Performed static code analysis using SonarQube.
- Implemented Quality Gate validation.
- Integrated OWASP Dependency-Check for dependency vulnerability scanning.
- Used Trivy for Docker image security scanning.
- Containerized the application using Docker.
- Automated application build and deployment workflows.
- Configured email notifications for pipeline status.

## 👨‍💻 Author

**Sai Somasekhar**

Aspiring AWS DevOps Engineer

Skills: AWS | Jenkins | Git | GitHub | Docker | SonarQube | Trivy | OWASP | Linux | CI/CD | Kubernetes 

---

⭐ If you find this project useful, feel free to star this repository!
