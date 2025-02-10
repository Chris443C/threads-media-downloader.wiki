### **6️⃣ Troubleshooting (`Troubleshooting.md`)**
```md
# ⚠️ Troubleshooting

### ❌ Deployment Fails
- Check `kubectl get pods -A` for logs.
- Ensure Docker is running (`docker ps`).

### ❌ AWS Lambda Deployment Fails
- Ensure you have set `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` in GitHub Secrets.

### ❌ Google Cloud Functions Deployment Fails
- Run `gcloud auth login` and retry.

---
Still have issues? **[Open a GitHub Issue](https://github.com/your-username/threads-media-downloader/issues)**!