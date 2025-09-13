# DevOps Task

## 📌 Objective
Set up a CI/CD pipeline for a sample Node.js app using GitHub, Jenkins, Docker, and AWS/GCP.

## ⚙️ Pipeline Flow
1. Developer pushes code → GitHub webhook triggers Jenkins.
2. Jenkins pipeline stages:
   - **Build**: Install dependencies, run tests.
   - **Dockerize**: Build Docker image.
   - **Push to Registry**: Push to DockerHub/ECR/Artifact Registry.
   - **Deploy**: Deploy container to ECS/EKS/Cloud Run.
3. Monitoring & logging via CloudWatch/Stackdriver.

## 📂 Repo Structure
- `index.js` → App entry
- `package.json` → Node.js config
- `Dockerfile` → Containerization
- `Jenkinsfile` → CI/CD pipeline
- `infra/` → Terraform (IaC)
- `deployment-proof/` → Screenshots/URL
- `README.md` → Documentation
- `WRITEUP.md` → Tools, challenges

## 🚀 Deployment Proof
Add screenshots or URL of running app in `deployment-proof/` folder.

---
