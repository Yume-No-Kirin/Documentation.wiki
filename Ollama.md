# 🧠 Ollama Command Cheat Sheet (Linux)

A quick reference guide for using **Ollama** efficiently on Linux.

---

## 🚀 Getting Started

### Install Ollama
Updadte or if not installed yet:
```
curl -fsSL https://ollama.ai/install.sh | sh
```

### Verify Installation
```
which ollama
ollama --version
```

### First Run Example
Pull a model and start chatting:
```
ollama pull llama3
ollama chat llama3
```

---

## 📦 Model Management

### List Installed Models
```
ollama list
```
Displays all models currently downloaded and ready to use.

### Search for Models
```
ollama search <model_name>
```
Example:
```
ollama search llama2
```
Shows available models matching the search term.

### Download (Pull) a Model
```
ollama pull <model_name>
```
Example:
```
ollama pull llama2
```
Downloads the model and stores it locally.

### Remove (Delete) a Model
```
ollama rm <model_name>
```

---

## 💬 Using Models

### Start an Interactive Chat
```
ollama chat <model_name>
```
Example:
```
ollama chat llama3
```
Starts an interactive session directly in the terminal.

### Run a One-Off Prompt
```
ollama run <model_name> --prompt "Your text here"
```
Example:
```
ollama run mistral --prompt "Summarize the key ideas of stoicism."
```
Outputs the model’s response instantly without entering chat mode.

---

## ⚙️ System & Server Commands

### Check Ollama Status
```
ollama ps
```
Lists running models or background processes.

### Stop All Running Models
```
ollama stop all
```

### View Logs (Optional)
```
journalctl -u ollama.service
```
Useful for debugging if Ollama is running as a service.

---

## 🧩 Advanced Usage

### Run Ollama as a Background API Server
```
ollama serve
```
Launches the Ollama REST API on `http://localhost:11434` by default.

### Example API Request
```
curl http://localhost:11434/api/generate -d '{
  "model": "llama2",
  "prompt": "Write a short poem about open-source AI."
}'
```

---

## 🆘 Help & Documentation

Show all available commands and options:
```
ollama --help
```

Official documentation:  
👉 [https://ollama.ai/docs](https://ollama.ai/docs)
