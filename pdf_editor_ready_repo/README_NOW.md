# PDF Text Editor GPT (Final Ready Repo)

## 🚀 Deploy on Render (Docker)
1. Create a new **GitHub repo**.
2. Upload all files from this ZIP **at the root** (no folder nesting).
3. Go to [Render](https://render.com) → **New → Web Service → connect repo**.
4. Render auto-detects Dockerfile → click **Create Web Service**.
5. Wait for *Deploy succeeded*.
6. Visit: https://<your-app>.onrender.com/healthz → should show {"status":"ok"}.

## 🧠 Connect to ChatGPT Actions
- Import `openapi.yaml` in GPT Builder → Actions → Import.
- Server URL = your Render app URL.
- Save → Publish.

## 🧪 Local Test (optional)
```bash
docker build -t pdf-editor .
docker run -p 8000:8000 pdf-editor
curl http://localhost:8000/healthz
```
