# n8n.local
```bash
sudo docker run -d --restart unless-stopped -it \
--name n8n \
-p 5678:5678 \
-e N8N_HOST="hlan.space" \
-e WEBHOOK_TUNNEL_URL="https://hlan.space/" \
-e WEBHOOK_URL="https://hlan.space/" \
-v ~/.n8n:/root/.n8n \
n8nio/n8n
```
