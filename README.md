# n8n on Coolify (Vultr Server)

Server IP: `155.138.224.92`

## Access URLs

- **n8n**: https://n8n-ssscscw4g4s8kskcw4ggowko.155.138.224.92.sslip.io
- **Coolify Dashboard**: http://155.138.224.92:8000

## SSH into Server

```bash
ssh root@155.138.224.92
```

## Updating n8n

### Option 1: Through Coolify (Recommended)

1. Open Coolify at http://155.138.224.92:8000
2. Find the n8n service
3. Click **Deploy** to pull the latest image and restart

### Option 2: Manual Update

If Coolify isn't working, SSH into the server and run:

```bash
# Pull latest n8n image
docker pull docker.n8n.io/n8nio/n8n

# Stop and remove current container
docker stop n8n-ssscscw4g4s8kskcw4ggowko
docker rm n8n-ssscscw4g4s8kskcw4ggowko

# Redeploy through Coolify UI
# OR run manually (not recommended - loses Traefik routing):
docker run -d \
  --name n8n-ssscscw4g4s8kskcw4ggowko \
  --restart unless-stopped \
  -p 5678:5678 \
  -e GENERIC_TIMEZONE="UTC" \
  -e TZ="UTC" \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

**Important**: If you run manually, you lose HTTPS/Traefik routing. Always redeploy through Coolify after stopping the container.

## Troubleshooting

### "No available server" on sslip.io URL

The container isn't connected to Coolify's network. Either:

1. **Redeploy through Coolify** (recommended) - this sets up all the Traefik labels automatically
2. Or manually connect to networks:
   ```bash
   docker network connect ssscscw4g4s8kskcw4ggowko n8n-ssscscw4g4s8kskcw4ggowko
   docker network connect coolify n8n-ssscscw4g4s8kskcw4ggowko
   ```

### Container name conflict on deploy

A container with the same name already exists. Remove it first:

```bash
docker stop n8n-ssscscw4g4s8kskcw4ggowko
docker rm n8n-ssscscw4g4s8kskcw4ggowko
```

Then deploy again through Coolify.

### Secure cookie error (when accessing via HTTP)

Either:
- Use the HTTPS URL: https://n8n-ssscscw4g4s8kskcw4ggowko.155.138.224.92.sslip.io
- Or add `-e N8N_SECURE_COOKIE=false` to the docker run command (not recommended for production)

### Check if n8n is running

```bash
docker ps | grep n8n
```

### View n8n logs

```bash
docker logs n8n-ssscscw4g4s8kskcw4ggowko
```

### Check which volume is being used

```bash
docker inspect n8n-ssscscw4g4s8kskcw4ggowko --format '{{range .Mounts}}{{.Name}} -> {{.Destination}}{{"\n"}}{{end}}'
```

### List all Docker volumes

```bash
docker volume ls | grep n8n
```

Current volumes:
- `n8n_data` - main data volume (workflows stored here)
- `ssscscw4g4s8kskcw4ggowko_n8n-data` - backup/old volume

## Architecture

- **Coolify**: Manages deployments and configuration
- **Traefik**: Reverse proxy handling SSL/HTTPS via sslip.io
- **n8n**: Workflow automation, data stored in `n8n_data` volume

## Webhook URL for biosignals-app

The company analysis webhook URL (set in `.env.local`):

```
N8N_COMPANY_ANALYSIS_WEBHOOK=https://n8n-ssscscw4g4s8kskcw4ggowko.155.138.224.92.sslip.io/webhook/company-analysis
```

Make sure the workflow is **activated** (toggle ON) in n8n for webhooks to work.
