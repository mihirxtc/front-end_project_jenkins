# Node.js Front-End CI/CD Pipeline with Jenkins 🚀

This repository contains the configuration and steps for setting up a **Continuous Integration/Continuous Deployment (CI/CD)** pipeline for a **Node.js front-end application** using **Jenkins**.  
The pipeline automates the **build, test, and package** stages to ensure a reliable and efficient development workflow.

---

## 📌 Project Outline
The pipeline is designed to **trigger automatically** on a `git push` event to the repository.  
The process is broken down into three key stages:

1. **Build**
2. **Test**
3. **Package**

---

## ⚙️ Prerequisites
To get this project up and running, you’ll need a **Docker environment with Jenkins**.  

This setup uses:
- A **custom Dockerfile** → to configure the Jenkins image with Docker + required tools.  
- A **docker-compose.yml** → to define services, networks, and persistent volumes.  

### 🐳 Dockerfile
- Builds a Jenkins image with Docker and other essential tools pre-installed.
- Ensures Jenkins can interact with the Docker daemon on the host machine.

### 🐳 Docker Compose
- Defines services, networks, and volumes.
- Uses a **custom bridge network** for communication between services.
- Mounts **volumes** for persistent data and configurations.

#### Start Jenkins
```bash
docker compose up -d
Verify Jenkins Container
bash
Copy code
docker exec -it <jenkins-container-id> bash
Example check:

bash
Copy code
zip --version
(to confirm tools are installed correctly)

🛠️ Jenkins Setup
1️⃣ Create a Folder for the Project
Go to Jenkins Dashboard → New Item → Select Folder.

Name the folder: front-end.

This keeps the dashboard clean and organized.

2️⃣ Configure Pipeline Jobs
Inside the front-end folder, create three jobs for each stage:

🔨 Build Job
Fetches latest code from Git.

Installs dependencies with:

bash
Copy code
npm install
Triggers the Test Job.

Console output confirms successful install and downstream trigger.

✅ Test Job
Triggered after successful Build Job.

Fetches latest code and runs:

bash
Copy code
npm test
Triggers the Package Job.

Console output shows tests executed successfully.

📦 Package Job
Triggered after successful Test Job.

Creates a production-ready build with:

bash
Copy code
npm run package
(or your custom build script)

Generates final assets.

🔄 Automation & Flow
Each job is chained:
Build → Test → Package

Ensures:

Code is always validated before packaging.

Automated, reliable, and consistent workflow with every commit.

🚀 Benefits
Robust & scalable CI/CD setup.

Automated testing ensures code quality.

Production-ready packages generated with minimal manual intervention.

📂 Repository Structure
swift
Copy code
.
├── Dockerfile
├── docker-compose.yml
├── Jenkinsfile (optional - if scripted pipeline is used)
└── README.md
✅ Conclusion
This setup provides a robust, automated CI/CD pipeline for front-end Node.js applications using Jenkins, ensuring:

* Faster development cycles
* Improved code quality
* Seamless deployment readiness
