## 🚀 GitHub Actions Pipeline
Every push to `main` will:
✅ Build & Push Docker Image  
✅ Deploy to AWS Lambda  
✅ Deploy to Google Cloud Functions  
✅ Update Kubernetes Workloads  

## 🛠️ Required Secrets
- `DOCKER_USERNAME`
- `DOCKER_PASSWORD`
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`