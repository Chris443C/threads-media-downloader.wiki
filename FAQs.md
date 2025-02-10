# ❓ FAQs

### ❓ How do I enable NSFW detection?
- The system **marks** but does not block NSFW downloads.
- You can configure the **AI model threshold** in `ai_nsfw_detection.py`.

### ❓ How do I enable automatic captioning?
- AI-based **image captioning** is enabled by default.
- If captions are incorrect, try retraining the AI model.

### ❓ Can I deploy this on my own server?
- Yes! Use **Docker**:
```bash
docker-compose up --build