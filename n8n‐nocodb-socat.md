# Ollama + n8n Docker on Linux (Functional & Persistent Setup)

## 1. Overview

- Ollama runs locally on Linux and listens by default on `127.0.0.1:11434`.
- Docker (n8n) cannot reach the host's `127.0.0.1` directly.
- Solution: expose Ollama to Docker via **socat**.

---

## 2. Exposing Ollama to Docker

1. Install socat if not already installed:

```bash
sudo apt install socat -y
```

2. Expose the port 11434 to an external port 11435:

```bash
sudo socat TCP-LISTEN:11435,fork,bind=0.0.0.0 TCP:127.0.0.1:11434 &
```

- 11434 → internal Ollama port
- 11435 → accessible from Docker

3. Verify access from the host:

```bash
curl http://127.0.0.1:11435/v1/models
```

- You should see your models (e.g., `deepseek-coder-v2`, `llama3:latest`).

4. Verify access from Docker:

```bash
docker run --rm --network container:n8n curlimages/curl http://172.17.0.1:11435/v1/models
```

- Models should appear here too.

---

## 3. Making the Setup Persistent (systemd)

1. Create the systemd service file:

```bash
sudo nano /etc/systemd/system/ollama-proxy.service
```

2. Paste the following:

```ini
[Unit]
Description=Ollama port forward
After=network.target

[Service]
ExecStart=/usr/bin/socat TCP-LISTEN:11435,fork,bind=0.0.0.0 TCP:127.0.0.1:11434
Restart=always

[Install]
WantedBy=multi-user.target
```

3. Save and exit (`Ctrl+O`, `Enter`, `Ctrl+X`).

4. Reload systemd and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable ollama-proxy
sudo systemctl start ollama-proxy
sudo systemctl status ollama-proxy
```

- Status should show **active (running)**.

---

## 4. Configuring n8n

1. Create a new Ollama credential in n8n:

- **Base URL** → `http://172.17.0.1:11435`
- **API Key** → leave empty
- Save the credential.

2. In the Ollama node, the **Model dropdown** should now show all downloaded models.

3. Test a prompt to confirm proper communication.

---

## 5. Notes & Best Practices

- Ensure the external port (11435) is free before launching socat.
- To change the port, update the systemd service and restart it.
- This setup is durable: Ollama stays local, n8n Docker can access the models, and the service restarts automatically on boot.

---

**Optional:** create a small network diagram to visualize `n8n Docker → Ollama local → socat → models` for clarity.
