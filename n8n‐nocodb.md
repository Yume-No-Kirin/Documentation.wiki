# NocoDB + n8n Docker Compose Setup (Linux)

This guide provides a ready-to-use Docker Compose configuration to run **NocoDB** and **n8n** on Linux, with an internal Docker network, persistent volumes, and direct container communication.

---

## Docker Compose File

```yaml
version: "3.8"

services:
  nocodb:
    image: nocodb/nocodb:latest
    container_name: nocodb
    ports:
      - "6789:8080"
    volumes:
      - ./nocodb-data:/usr/app/data
    environment:
      NC_AUTH_JWT_SECRET: "569a1821-0a93-45e8-87ab-eb857f20a010"
    networks:
      - n8n-network

  n8n:
    image: n8nio/n8n:latest
    container_name: n8n
    ports:
      - "5678:5678"
    volumes:
      - ./n8n-data:/home/node/.n8n
    networks:
      - n8n-network

networks:
  n8n-network:
    driver: bridge
```

---

## Instructions

1. **Create a project folder:**

```bash
mkdir ~/Dev/n8n-nocodb
cd ~/Dev/n8n-nocodb
```

2. **Save the Docker Compose file** above as `docker-compose.yml`.

3. **Launch containers in detached mode:**

```bash
docker-compose up -d
```

4. **Check services:**

- NocoDB: [http://localhost:6789](http://localhost:6789)  
- n8n: [http://localhost:5678](http://localhost:5678)

---

## n8n Configuration for NocoDB Node

- **Base URL:** `http://nocodb:8080` (container name + internal port)  
- **Authentication:** API Key → your NocoDB User Token  
- **Workspace:** automatically detected

---

## Advantages of this Setup

- **Internal Docker network:** n8n communicates directly with NocoDB, no need for `host.docker.internal`.  
- **Persistent volumes:** Data and workflows are preserved across container restarts.  
  - `./nocodb-data` → NocoDB data  
  - `./n8n-data` → n8n workflows & credentials  
- **Portable:** Copy the folder to move or back up everything.

---

## One-Liner Setup (Optional)

```bash
cd ~/Dev/n8n-nocodb && \
cat > docker-compose.yml << 'EOF'
version: "3.8"

services:
  nocodb:
    image: nocodb/nocodb:latest
    container_name: nocodb
    ports:
      - "6789:8080"
    volumes:
      - ./nocodb-data:/usr/app/data
    environment:
      NC_AUTH_JWT_SECRET: "569a1821-0a93-45e8-87ab-eb857f20a010"
    networks:
      - n8n-network

  n8n:
    image: n8nio/n8n:latest
    container_name: n8n
    ports:
      - "5678:5678"
    volumes:
      - ./n8n-data:/home/node/.n8n
    networks:
      - n8n-network

networks:
  n8n-network:
    driver: bridge
EOF

docker-compose up -d
```

This command will create the `docker-compose.yml` file and launch both containers in the background. All data and workflows remain centralized in `~/Dev/n8n-nocodb`.
