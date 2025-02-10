### 3️⃣ Deployment Options (`Deployment-Options.md`)

# 🚀 Deployment Options

## 🏢 Kubernetes Deployment
```bash
kubectl apply -f k8s/deployment.yaml
kubectl get pods

## ☁️ Serverless Deployment (AWS Lambda)
serverless deploy

## ☁️ Serverless Deployment (Google Cloud Functions)
gcloud functions deploy threads-downloader --runtime python39 --trigger-http