# Local Host Your AI Agents for Free With Docker, Ollama, and Cloudflare (n8n tutorial)

**Tutorial URL:** [https://www.youtube.com/watch?v=dVsu45cnKrs](https://www.youtube.com/watch?v=dVsu45cnKrs)

## Overview
In this tutorial, you will learn how to:
- Locally host AI agents on n8n using Docker.
- Run AI models locally via Ollama.
- Set up a Cloudflare tunnel to use webhooks and triggers with n8n.

### Hosting Types
- **Cloud Hosting:** Native n8n cloud; simple, but costly and limited.
- **Self-Hosting:** Using third-party servers; more freedom and flexibility.
- **Local Hosting:** Running n8n on your own PC/server; offers security and free usage apart from electricity and hardware costs.

## Tools Needed
- [Docker](https://www.docker.com/)
- [Ollama](https://ollama.com/)
- [Cloudflare](https://www.cloudflare.com/)

## Step 1: Set Up Ollama
1. Go to [Ollama.com](https://ollama.com/) and download Ollama.
2. Browse the **Models** tab to select a model.
   - Recommended: Start with **DeepSeek R1 1.5B**.
   - Guidelines: Choose a model that uses roughly half of your system RAM.
3. Open terminal/PowerShell and run:
```bash
ollama pull DeepSeek R1 1.5B
```
4. To run the model:
```bash
ollama run DeepSeek R1 1.5B
```
5. Interact with the model directly in the terminal.
6. To exit, use `Ctrl + D`.

**Reference for models:** [Hugging Face Open LLM Leaderboard](https://huggingface.co/spaces/HuggingFaceH4/open_llm_leaderboard)

## Step 2: Set Up Cloudflare Tunnel
1. Create a free account at [Cloudflare](https://www.cloudflare.com/).
2. Go to **Domain Registration** -> Register a domain (e.g., `chase.local.uk`).
3. Set up **Zero Trust Tunnel**:
   - Navigate to Zero Trust -> Networks -> Tunnels -> Add Tunnel.
   - Name your tunnel (e.g., `n8n_local_test`) and download the connector for your OS.
4. Run the Cloudflare connector.
5. Add your public hostname (subdomain + domain) and point it to `localhost:5678` using HTTP.
6. Update DNS CNAME record with tunnel ID as target: `tunnelID.cargo-tunnel.com`.

## Step 3: Set Up Docker and n8n
1. Download [Docker Desktop](https://www.docker.com/products/docker-desktop).
2. Create a local folder for n8n, e.g., `Local_n8n`.
3. Inside this folder, create a `docker-compose.yml` file with the following structure:
```yaml
version: '3'
services:
  n8n:
    image: n8nio/n8n:latest
    ports:
      - '5678:5678'
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=<username>
      - N8N_BASIC_AUTH_PASSWORD=<password>
      - N8N_HOST=<your-public-domain>
      - N8N_PORT=5678
      - WEBHOOK_URL=https://<your-public-domain>/
    restart: always
```
4. Open terminal/PowerShell in the folder and run:
```bash
docker compose up -d
```
5. Verify in Docker Desktop that the n8n container is running.

## Step 4: Access n8n
- **Local URL:** [http://localhost:5678](http://localhost:5678)
- **Public URL via Cloudflare:** `https://n8nlocal.chase.local.uk`

## Step 5: Connect Ollama Model in n8n
1. In n8n, go to AI Agent -> Chat Model -> Add New Credential.
2. Base URL: `http://host.docker.internal:11434`
3. Save and test connection.
4. Select your downloaded model (e.g., DeepSeek R1 1.5B).
5. Interact with it as you would in the cloud.

## Step 6: Webhook Test
1. Create two webhook nodes in n8n.
2. Connect them using a **Respond to Webhook** node.
3. Set response text to `Success`.
4. Activate workflow and test using production URL.
5. Verify execution in n8n.

## Summary
- n8n is running locally on your PC for free.
- AI models run locally with Ollama.
- Cloudflare tunnel enables webhooks and external triggers.
- Secure, cost-effective, and independent setup.