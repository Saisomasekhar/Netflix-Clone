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

### 1. Jenkins Dashboard

![Jenkins Dashboard](images/jenkins-dashboard.png)

### 2. Jenkins Pipeline Execution

![Jenkins Pipeline](images/jenkins-pipeline.png)

### 3. SonarQube Code Analysis

![SonarQube Analysis](images/sonarqube-analysis.png)

### 4. OWASP Dependency Check

![OWASP Scan](images/owasp-scan.png)

### 5. Trivy Security Scan

![Trivy Scan](images/trivy-scan.png)

### 6. Docker Images and Containers

![Docker Containers](images/docker-containers.png)

### 7. Netflix Clone Application

![Netflix Clone Application](images/netflix-application.png)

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

Skills: AWS | Jenkins | Git | GitHub | Docker | SonarQube | Trivy | OWASP | Linux | CI/CD

---

⭐ If you find this project useful, feel free to star this repository!



<!-- <div align="center">
  <a href="http://netflix-clone-with-tmdb-using-react-mui.vercel.app/">
    <img src="./public/assets/netflix-logo.png" alt="Logo" width="100" height="32">
  </a>

  <h3 align="center">Netflix Clone</h3>

  <p align="center">
    <a href="https://netflix-clone-react-typescript.vercel.app/">View Demo</a>
    ·
    <a href="https://github.com/crazy-man22/netflix-clone-react-typescript/issues">Report Bug</a>
    ·
    <a href="https://github.com/crazy-man22/netflix-clone-react-typescript/issues">Request Feature</a>
  </p>
</div>

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#prerequests">Prerequests</a>
    </li>
    <li>
      <a href="#which-features-this-project-deals-with">Which features this project deals with</a>
    </li>
    <li><a href="#third-party-libraries-used-except-for-react-and-rtk">Third Party libraries used except for React and RTK</a></li>
    <li>
      <a href="#contact">Contact</a>
    </li>
  </ol>
</details>

<br />

<div align="center">
  <img src="./public/assets/home-page.png" alt="Logo" width="100%" height="100%">
  <p align="center">Home Page</p>
  <img src="./public/assets/mini-portal.png" alt="Logo" width="100%" height="100%">
  <p align="center">Mini Portal</p>
  <img src="./public/assets/detail-modal.png" alt="Logo" width="100%" height="100%">
  <p align="center">Detail Modal</p>
  <img src="./public/assets/grid-genre.png" alt="Logo" width="100%" height="100%">
  <p align="center">Grid Genre Page</p>
  <img src="./public/assets/watch.png" alt="Logo" width="100%" height="100%">
  <p align="center">Watch Page with customer contol bar</p>
</div>

## Prerequests

- Create an account if you don't have on [TMDB](https://www.themoviedb.org/).
  Because I use its free API to consume movie/tv data.
- And then follow the [documentation](https://developers.themoviedb.org/3/getting-started/introduction) to create API Key
- Finally, if you use v3 of TMDB API, create a file named `.env`, and copy and paste the content of `.env.example`.
  And then paste the API Key you just created.

## Which features this project deal with

- How to create and use [Custom Hooks](https://reactjs.org/docs/hooks-custom.html)
- How to use [Context](https://reactjs.org/docs/context.html) and its provider
- How to use lazy and Suspense for [Code-Splitting](https://reactjs.org/docs/code-splitting.html)
- How to use a new [lazy](https://reactrouter.com/en/main/route/lazy) feature of react-router to reduce bundle size.
- How to use data [loader](https://reactrouter.com/en/main/route/loader) of react-router, and how to use redux dispatch in the loader to fetch data before rendering component.
- How to use [Portal](https://reactjs.org/docs/portals.html)
- How to use [Fowarding Refs](https://reactjs.org/docs/forwarding-refs.html) to make components reusuable
- How to create and use [HOC](https://reactjs.org/docs/higher-order-components.html)
- How to customize default theme of [MUI](https://mui.com/)
- How to use [RTK](https://redux-toolkit.js.org/introduction/getting-started)
- How to use [RTK Query](https://redux-toolkit.js.org/rtk-query/overview)
- How to customize default classname of [MUI](https://mui.com/material-ui/experimental-api/classname-generator)
- Infinite Scrolling(using [Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API))
- How to make awesome carousel using [slick-carousel](https://react-slick.neostack.com)

## Third Party libraries used except for React and RTK

- [react-router-dom@v6.9](https://reactrouter.com/en/main)
- [MUI(Material UI)](https://mui.com/)
- [framer-motion](https://www.framer.com/docs/)
- [video.js](https://videojs.com)
- [react-slick](https://react-slick.neostack.com/)

## Install with Docker

```sh
docker build --build-arg TMDB_V3_API_KEY=your_api_key_here -t netflix-clone .

docker run --name netflix-clone-website --rm -d -p 80:80 netflix-clone
```

## Todo

- Make the animation of video card portal more similar to Netflix.
- Improve performance. I am using `context` and `provider` but all components subscribed to the context's value are re-rendered. These re-renders happen even if the part of the value is not used in render of the component. there are [several ways](https://blog.axlight.com/posts/4-options-to-prevent-extra-rerenders-with-react-context/) to prevent the re-renders from these behaviours. In addition to them, there may be several performance issues.
- Replace bundler([Vite](https://vitejs.dev/guide)) with [Turbopack](https://turbo.build/pack/docs/why-turbopack). Turbopack is introduced in Next.js conf recently. It's very fast but it's nor ready to use right now. it just support Next.js, and they plan to support all others as soon as possible. so if it's ready to use, replace [Vite](https://vitejs.dev/guide) with [Turbopack](https://turbo.build/pack/docs/why-turbopack).
- Add accessibilities for better UX.
- Add Tests. -->
