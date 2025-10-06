# Local Host Your AI Agents for Free With Docker, Ollama, and Cloudflare (n8n Tutorial)

## Overview
This guide covers how to locally host your AI agents using n8n (NADN), Docker, Ollama, and Cloudflare. By the end of this tutorial, you will have a local setup with AI models running on your computer and a Cloudflare tunnel for external triggers.

### Prerequisites
- A computer (Windows or Mac)
- Basic familiarity with downloading software
- Internet connection for downloading tools

## 1. Understanding Hosting Options

### Cloud Hosting
- Using the native n8n cloud service.
- Pros: Simple, no technical setup required.
- Cons: Limited workflows, monthly cost.

### Self-Hosting
- Running n8n on third-party servers (e.g., DigitalOcean).
- Pros: More community nodes, no workflow/execution limits.
- Cons: Still dependent on third-party infrastructure.

### Local Hosting
- Running n8n on your own PC or server.
- Pros: Free, secure (data stays local).
- Cons: Limited by local machine power.
- Recommended for businesses requiring security and cost-efficiency.

## 2. Setting Up n8n Locally Using Docker

### What is Docker?
- Docker is a containerization system that ensures software runs consistently across different systems.
- Benefits:
  - Simplifies installation and updates.
  - Keeps everything organized.

### Steps
1. Install [Docker Desktop](https://www.docker.com/get-started) for your platform.
2. Create a local folder for n8n (e.g., `Local_N8N`).
3. Inside the folder, create a `docker-compose.yaml` file with your n8n configuration:

```yaml
version: '3'
services:
  n8n:
    image: n8nio/n8n:latest
    ports:
      - "5678:5678"
    restart: always
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=<your_user>
      - N8N_BASIC_AUTH_PASSWORD=<your_password>
      - WEBHOOK_URL=https://<your-public-url>
```

4. Open PowerShell (Windows) or Terminal (Mac) and navigate to your folder.
5. Run the command:

```bash
docker compose up -d
```
6. Access n8n locally at `http://localhost:5678`.
7. Optional: Access n8n via your public URL from Cloudflare.

## 3. Setting Up Local AI Models with Ollama

### What is Ollama?
- Tool to download and run open-source large language models locally.
- Supports models like DeepSeek.

### Steps
1. Download and install Ollama from [Ollama.com](https://ollama.com).
2. Browse available models:
   - Sort by popularity or newest.
   - Popular model: DeepSeek R1.
3. Select a model appropriate for your system:
   - Rule of thumb: Use half your RAM for model selection.
   - Recommended: Start with 1.5B parameters.

### Download and Run Model
1. Open Terminal or PowerShell.
2. Run the command to download:

```bash
ollama pull DeepSeek R1 1.5B
```

3. Run the model:

```bash
ollama run DeepSeek 1.5B
```

4. Interact with the model via terminal:
```text
> Hello, how are you?
```
5. Stop the model with `Ctrl+D` or `/bye`.

### Finding More Models
- Visit [Hugging Face Open LLM Leaderboard](https://huggingface.co/).
- Filter by parameters and use case to find suitable local models.

## 4. Setting Up Cloudflare Tunnel

### Steps
1. Create a free Cloudflare account at [Cloudflare.com](https://www.cloudflare.com).
2. Register a domain (costs ~$5-$6/year).
3. Set up a Cloudflare Tunnel:
   - Go to `Zero Trust > Networks > Tunnels > Add Tunnel`.
   - Name your tunnel (e.g., `n8n_local_test`).
   - Download the Cloudflare connector for your OS.
   - Run the connector following Cloudflare instructions.
4. Add public hostname for your tunnel:
   - Subdomain: e.g., `n8nlocal`
   - Domain: your purchased domain
   - Service type: HTTP
   - URL: `localhost:5678`
5. Configure DNS:
   - Add CNAME record:
     - Name: your subdomain (e.g., `n8nlocal`)
     - Target: `<tunnel-id>.cfargotunnel.com`
6. Verify tunnel status is `connected`.

## 5. Connecting n8n to Ollama Models

1. Inside n8n, go to AI Agents > Add.
2. Select Ollama chat model.
3. Set credentials:
   - Base URL: `http://host.docker.internal:11434`
4. Test the connection; your downloaded models should appear.
5. Use them like any cloud AI agent.

## 6. Testing Webhooks

1. Create two webhook nodes in n8n.
2. Connect one to the other using "Respond to Webhook" node.
3. Configure to respond with text `success`.
4. Activate the workflow.
5. Open the production URL in a browser to verify.
6. Check executions; response should show `success`.

## 7. Notes and Recommendations
- Access n8n primarily via `localhost` for speed.
- Use Cloudflare tunnel for external triggers and webhooks.
- Start with smaller AI models to test performance.
- Gradually scale models according to your system's resources.

## 8. Conclusion
You now have a fully functional local n8n setup:
- n8n running locally in Docker
- Local AI models via Ollama
- Cloudflare tunnel for external triggers

Enjoy building and deploying your AI agents securely and for free.