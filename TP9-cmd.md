Parfait ! Avec votre IP 54.36.181.95, voici les commandes adaptées :

## 1. Préparation et découverte du service

```bash
# Cloner le repository GitHub du service
git clone [URL_DU_GITHUB_WOODYTOYS]
cd woodytoys

# Lancer en local pour tester (sans swarm)
docker compose up --build

# Stopper les services existants si nécessaire
docker compose down
```

## 2. Construction et push des images

```bash
# Construire l'image de l'API
docker build -t [VOTRE_USERNAME]/woodytoys-api:latest ./api

# Construire l'image du frontend
docker build -t [VOTRE_USERNAME]/woodytoys-frontend:latest ./frontend

# Push sur DockerHub
docker push [VOTRE_USERNAME]/woodytoys-api:latest
docker push [VOTRE_USERNAME]/woodytoys-frontend:latest
```

## 3. Déploiement sur Docker Swarm

```bash
# Déployer la stack sur le swarm
docker stack deploy -c docker-compose.yml woodytoys

# Vérifier le déploiement
docker stack services woodytoys
docker service ls
docker stack ps woodytoys
```

## 4. Tests de performance avec votre IP

```bash
# Test de performance avec wget
time wget -r http://54.36.181.95

# Alternative avec curl
time curl -s http://54.36.181.95

# Test plus précis d'une page spécifique
time curl -s http://54.36.181.95:80

# Télécharger tout le site de manière récursive
time wget -r --no-parent http://54.36.181.95
```

## 5. Mise à l'échelle (replicas)

```bash
# Augmenter le nombre de replicas pour l'API
docker service update --replicas 3 woodytoys_api

# Augmenter le nombre de replicas pour le frontend
docker service update --replicas 2 woodytoys_frontend

# Vérifier la mise à l'échelle
docker service ls
docker service ps woodytoys_api
```

## 6. Tests de performance après mise à l'échelle

```bash
# Test 1 après replicas
time curl -s http://54.36.181.95

# Test 2 après replicas
time curl -s http://54.36.181.95

# Test 3 après replicas
time curl -s http://54.36.181.95

# Test avec wget pour comparer
time wget -O /dev/null http://54.36.181.95
```

## 7. Ajout du cache Redis

```bash
# Après modification du docker-compose.yml pour Redis
docker stack deploy -c docker-compose.yml woodytoys

# Vérifier Redis
docker service logs woodytoys_redis
docker service ps woodytoys_redis
```

## 8. Tests après ajout du cache

```bash
# Tests après Redis
time curl -s http://54.36.181.95
time curl -s http://54.36.181.95
time curl -s http://54.36.181.95
```

## 9. Monitoring

```bash
# Voir les logs en temps réel
docker service logs -f woodytoys_api

# Voir l'état des services
docker service ls

# Voir les détails de la stack
docker stack ps woodytoys
```

## 10. Tests de charge simple

```bash
# Faire plusieurs requêtes rapidement
curl -s http://54.36.181.95 && curl -s http://54.36.181.95 && curl -s http://54.36.181.95

# Tester différents endpoints si disponibles
curl -s http://54.36.181.95/api
curl -s http://54.36.181.95/products
```

N'oubliez pas de :
- Vérifier que le port utilisé par votre service est ouvert dans le firewall
- Documenter les temps de réponse avant et après chaque modification
- Remplacer `[VOTRE_USERNAME]` par votre nom d'utilisateur DockerHub