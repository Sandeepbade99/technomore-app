Good — now we consolidate properly.
This is where most people stay average, but you won’t.

---

# 🧾 📌 PROJECT 1 NOTES (CLEAN + READY TO PASTE)

You can paste this directly into **Notion + GitHub README**

---

## 🚀 Project 1: EC2 + Docker + CI/CD Deployment

---

## 🧠 Project Overview

Implemented a complete DevOps pipeline to deploy a web application using:

* AWS EC2
* Nginx
* Docker
* GitHub Actions (CI/CD)

---

## 🔹 Step 1: EC2 Setup (Infrastructure)

* Created EC2 instance (Amazon Linux)
* Configured Security Group:

  * SSH (22)
  * HTTP (80)

👉 Purpose:
Provision a cloud server to host the application

---

## 🔹 Step 2: Nginx Setup (Web Server)

Commands used:

```bash
sudo yum update -y
sudo yum install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
```

👉 Purpose:
Serve web content over HTTP

👉 Understanding:

* EC2 = server
* Nginx = serves application

---

## 🔹 Step 3: Manual Deployment

Commands:

```bash
cd /usr/share/nginx/html
sudo rm -rf *
nano index.html
```

👉 Created custom HTML page and deployed it

👉 Result:
Application accessible via public IP

---

## 🔹 Step 4: Docker Setup (Containerization)

Commands:

```bash
sudo yum install docker -y
sudo systemctl start docker
sudo systemctl enable docker
```

---

### Dockerfile:

```dockerfile
FROM nginx:latest
COPY . /usr/share/nginx/html
```

---

### Build image:

```bash
docker build -t technomore-app .
```

---

### Run container:

```bash
docker run -d -p 80:80 technomore-app
```

---

## 🧠 Understanding:

* Docker Image = packaged app
* Container = running instance
* Port mapping: EC2 → container

---

## 🔹 Step 5: GitHub Integration

Commands:

```bash
git init
git add .
git commit -m "initial commit"
git push
```

👉 Purpose:
Store code and trigger CI/CD pipeline

---

## 🔹 Step 6: CI/CD Pipeline (GitHub Actions)

Pipeline triggers on:

```yaml
on:
  push:
    branches:
      - main
```

---

### Deployment Steps:

* Checkout code
* SSH into EC2
* Pull latest code
* Build Docker image
* Stop old container
* Run new container

---

## 🔹 Step 7: GitHub Secrets

Configured:

* EC2_IP
* EC2_KEY (private key)

---

## 🔹 Step 8: Debugging Issues

### Issue 1:

SSH key error

👉 Fix:
Correctly formatted private key in GitHub Secrets

---

### Issue 2:

Port already allocated

👉 Fix:
Stopped and removed existing container

---

## 🎯 Final Architecture

```text
User → EC2 → Docker → Nginx → Application
```

---

## 🎯 Interview Summary

> Implemented a CI/CD pipeline using GitHub Actions to automate deployment of a Dockerized application on AWS EC2. On each code push, the pipeline connects via SSH, pulls the latest code, builds a Docker image, and redeploys the container.

---

---

