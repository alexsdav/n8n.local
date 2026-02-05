# n8n.local
docker run -d --rm \
  --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  -v /etc/letsencrypt:/etc/letsencrypt \
  -e N8N_SECURE_COOKIE=true \
  -e N8N_HTTPS_CERT=/etc/letsencrypt/live/MYSITE/fullchain.pem \
  -e N8N_HTTPS_KEY=/etc/letsencrypt/live/MYSITE/privkey.pem \
  docker.n8n.io/n8nio/n8n:1.97.1
