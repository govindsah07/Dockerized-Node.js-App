# 🚀 DevOps Production App (Docker + CI/CD + AWS)

This project demonstrates a complete DevOps workflow including application development, containerization, CI/CD, and cloud deployment.

---

## 📌 Project Overview

A simple Node.js web application that is:
- Containerized using Docker  
- Automated with Jenkins CI/CD pipeline  
- Deployed on AWS EC2  

---

## 🛠️ Tech Stack

- Node.js  
- Docker  
- Jenkins  
- AWS EC2  
- Linux  

---

## 📁 Project Structure

devops-project/
│── app.js  
│── package.json  
│── Dockerfile  
│── .dockerignore  
│── Jenkinsfile  
│── README.md  

---

## ⚙️ Step 1: Clone Repository

git clone https://github.com/govindsah07/devops-project.git  
cd devops-project  

---

## 🧑‍💻 Step 2: Run Application Locally

npm install  
node app.js  

Open in browser:  
http://localhost:3000  

---

## 🐳 Step 3: Docker Setup

docker build -t devops-project .  
docker run -d -p 3000:3000 devops-project  

---

## 🔁 Step 4: Jenkins CI/CD Pipeline

### Steps:
1. Open Jenkins Dashboard  
2. Create New Pipeline Job  
3. Connect GitHub repository  
4. Add Jenkinsfile from repo  
5. Click **Build Now**

### Pipeline Flow:
- Build Docker Image  
- Run Docker Container  

---

## ☁️ Step 5: AWS EC2 Deployment

ssh ubuntu@govind-ec2-ip  

git clone https://github.com/govindsah07/devops-project.git  
cd devops-project  

docker build -t devops-project .  
docker run -d -p 3000:3000 devops-project  

Access application:  
http://apps:3000  

---

## 📊 Features

- Docker containerization  
- CI/CD automation with Jenkins  
- Cloud deployment on AWS  
- Simple and scalable Node.js application  

---

## 🎯 Learning Outcomes

- Hands-on experience with Docker  
- Understanding CI/CD pipelines  
- Deploying applications on AWS  
- End-to-end DevOps workflow  

---

Govind
