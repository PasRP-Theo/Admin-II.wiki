### Introduction
L’objectif de ce TP est de découvrir la notion de conteneur et son utilité à travers des exercices pratiques avec Docker.

À la fin de ce TP, vous devez être capable de :
- Comprendre les concepts d'image, container, publication de ports, registre d'images et Dockerfile.
- Démarrer un container avec les paramètres appropriés.
- Interagir avec un container via un shell.
- Récupérer des informations sur un container en cours d’exécution (adresse IP, ports à l’écoute, etc.).
- Envoyer des requêtes en exploitant la publication de ports.
- Utiliser une image depuis le système local ou un registre d'images.
- Créer une image personnalisée via un Dockerfile.

### 1. Premier container

#### 1.1. Hello World
Exécutez la commande suivante :
```bash
docker run hello-world
```
**Explication :** Cette commande télécharge une image test depuis Docker Hub (si elle n’est pas déjà présente localement), crée un container à partir de cette image et exécute un script affichant un message de succès.

#### 1.2. Observer un container
Exécutez :
```bash
docker container ls -a
```
**Questions :**
1. Identifiant du container : ....................................
2. Nom du container : ....................................
3. État du container : ....................................
4. Nom de l'image : .................................... (Provenance : Docker Hub)
5. Commande exécutée : ....................................
6. Informations sur Docker Desktop (si installé) : ....................................

#### 1.3. Les images
```bash
docker image ls
```
**Questions :**
1. Informations observées : ....................................
2. Comparaison avec l’interface graphique : ....................................
3. Suppression d’une image non utilisée :
```bash
docker rmi <image_id>
```

### 2. Utiliser un container

#### 2.1. Interagir avec un container
Lancez un container Ubuntu :
```bash
docker run -it ubuntu bash
```
**Questions :**
1. Options `i` (interactif) et `t` (terminal) : Permettent une interaction en direct avec le container.
2. Commande exécutée : `bash`
3. Processus présents et leurs PIDs : ....................................
4. Utilisateur connecté : ....................................
5. Accès à Internet et résolveur : ....................................

#### 2.2. Inspecter un container
Obtenez des infos avec :
```bash
docker inspect <container_id>
```
1. Adresse IP : ....................................
2. Ports ouverts : ....................................

#### 2.3. Faire tourner un service dans un container
Lancer un serveur nginx :
```bash
docker run --name=mon-serveur-web nginx
```
Redirection des ports :
```bash
docker run -p 80:80 --name mon-serveur-web nginx
```
**Observation des ports :** Screenshots à inclure.

### 3. Construire des images

#### 3.1. Figer un container
1. Exécutez :
```bash
docker exec -it mon-serveur-web /bin/bash
```
2. Modifiez `/usr/share/nginx/html/index.html`.
3. Créez une nouvelle image :
```bash
docker commit mon-serveur-web mon-image-web
```
4. Lancez un container depuis cette image :
```bash
docker run -p 80:80 mon-image-web
```

#### 3.2. Créer une image via un Dockerfile
Créez un fichier `Dockerfile` :
```dockerfile
FROM nginx:latest
RUN apt update && apt install -y nano net-tools
COPY index.html /usr/share/nginx/html
```
Construisez l'image :
```bash
docker build -t mon-nginx-personnalise .
```

### 4. Exercices récapitulatifs

#### 4.1. Démarrer un serveur Web Apache
1. Trouvez une image Apache :
```bash
docker search httpd
```
2. Lancez un container :
```bash
docker run -p 80:80 httpd
```
3. Configurez un virtualhost sur le port 8080.
4. Personnalisez les pages d'accueil.
5. Créez un `Dockerfile` adapté.

#### 4.2. Lancer un résolveur Bind
1. Téléchargez une image Bind.
2. Configurez le port 53 :
```bash
docker run -p 53:53/udp bind
```
3. Testez avec `dig` ou `nslookup`.
4. Transformez le résolveur en forwarder DNS vers `8.8.8.8`.
5. Capture Wireshark et preuve de la configuration correcte.

#### 4.3. Container avec script Python
1. Créez un fichier `Dockerfile` :
```dockerfile
FROM python:3.12
COPY time_script.py /usr/src/app/
CMD ["python", "/usr/src/app/time_script.py"]
```
2. Script Python `time_script.py` :
```python
from datetime import datetime
now = datetime.now()
print(f"Nous sommes le {now.date()} à {now.time()}")
```
3. Construisez et exécutez :
```bash
docker build -t time-printer .
docker run time-printer
```

**Fin du TP Docker**

