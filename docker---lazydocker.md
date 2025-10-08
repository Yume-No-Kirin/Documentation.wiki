# 📝 Documentation : Installation Docker CE + GPU NVIDIA sur Pop!_OS

## 1️⃣ Suppression de Docker Desktop et anciennes installations
On nettoie l'ancien Docker et Docker Desktop pour repartir sur une installation propre.

```bash
# Arrêter et désactiver Docker Desktop (ignore les erreurs si non présent)
systemctl --user stop docker-desktop || true
systemctl --user disable docker-desktop || true

# Supprimer les fichiers Docker Desktop
rm -rf ~/.docker/desktop ~/.docker-desktop

# Supprimer le paquet Docker Desktop
sudo apt remove -y docker-desktop || true

# Supprimer Docker et anciens composants
sudo apt remove -y docker docker-engine docker.io containerd runc || true

# Supprimer les données Docker restantes
sudo rm -rf /var/lib/docker /var/lib/containerd /etc/docker || true
```

## 2️⃣ Installation de Docker CE
On installe Docker CE officiel (dernier stable) avec tous les plugins utiles.

```bash
# Prérequis
sudo apt update
sudo apt install -y ca-certificates curl gnupg lsb-release

# Clé Docker
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Ajouter le repo Docker
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Installer Docker CE + plugins
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## 3️⃣ Installation du NVIDIA Container Toolkit
Permet à Docker d'utiliser le GPU NVIDIA.

```bash
# Installer le toolkit
sudo apt install -y nvidia-container-toolkit

# Configurer le runtime NVIDIA pour Docker
sudo nvidia-ctk runtime configure --runtime=docker

# Reload systemd et redémarrer Docker
sudo systemctl daemon-reload
sudo systemctl restart docker
```

## 4️⃣ Configuration du daemon.json pour le runtime NVIDIA
On crée le fichier `/etc/docker/daemon.json` minimal pour activer NVIDIA comme runtime par défaut.

```bash
sudo mkdir -p /etc/docker

sudo tee /etc/docker/daemon.json > /dev/null <<EOF
{
    "runtimes": {
        "nvidia": {
            "path": "nvidia-container-runtime",
            "runtimeArgs": []
        }
    },
    "default-runtime": "nvidia"
}
EOF

# Reload systemd et redémarrage Docker
sudo systemctl daemon-reload
sudo systemctl restart docker
```

## 5️⃣ Vérification de Docker et GPU
On teste que Docker est installé et que le GPU est détecté.

```bash
# Version Docker
docker --version

# Test GPU
docker run --rm --gpus all nvidia/cuda:12.2.2-base-ubuntu22.04 nvidia-smi
```
✅ Résultat attendu : le GPU NVIDIA apparaît dans le conteneur avec son nom, utilisation mémoire, et version du driver.

## 6️⃣ Résultat final
- Docker CE fonctionne.
- NVIDIA Container Toolkit est actif.
- Les conteneurs Docker peuvent utiliser le GPU.
- Les tests avec `nvidia-smi` passent correctement.

## Lazydocker
- GUI terminal pour docker
- Démarrer avec commande lazydocker
- https://github.com/jesseduffield/lazydocker/tree/master/docs/keybindings
