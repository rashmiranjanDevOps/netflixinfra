# 🎬 Netflix Application – Jenkins CI/CD Project

##  Project Overview

This repository contains the application source code used in a Jenkins CI/CD pipeline.

Jenkins pulls this code from GitHub, builds the project, and deploys it to Tomcat servers.

This project demonstrates a complete CI/CD workflow using Jenkins.

---

##  CI/CD Workflow

1. Developer pushes code to GitHub.
2. Jenkins pulls the latest code.
3. Jenkins builds the application.
4. Jenkins deploys the build artifact to Tomcat servers.
5. Application becomes accessible to users.

---

## 🛠 Technologies Used

- Java / Web Application
- Maven (Build Tool)
- Jenkins (CI/CD Automation)
- Tomcat (Application Server)
- Git & GitHub
- Linux

---

## 📂 Project Structure

```
.
├── src/
├── pom.xml
├── Jenkinsfile
└── README.md
```

---

## ⚙️ How Jenkins Uses This Repository

- Connected to GitHub repository
- Polls SCM or uses Webhook trigger
- Executes Jenkins pipeline
- Builds using Maven
- Deploys WAR file to Tomcat server

---

##  How to Build Locally

### 1. Clone Repository

```bash
git clone https://github.com/rashmiranjanDevOps/netflixinfra-jenkins.git
cd netflixinfra-jenkins
```

### 2. Build Using Maven

```bash
mvn clean package
```

After build, WAR file will be available inside:

```
target/
```

---

##  Project Objective

This project demonstrates:

- CI/CD implementation using Jenkins
- Automated build and deployment
- Git-based version control workflow
- Production-like multi-server deployment

---

##  Future Improvements

- Add Docker support
- Add Kubernetes deployment
- Add SonarQube code analysis
- Add Trivy security scanning
- Add Slack notifications

---

##  Author

Rashmi Ranjan Panigrahy  
DevOps | AWS | Jenkins | Terraform
