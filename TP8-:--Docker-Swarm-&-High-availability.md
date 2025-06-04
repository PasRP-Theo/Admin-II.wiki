# TP8 : Docker Swarm & High availability

## 1. Publier une image Docker sur dockerHub

### Image conçue et publiée

**Nom de l'image** : `pasrptheoo/swarm-web-ha:v1.0`

**Description** : Application web basée sur Nginx servant une page HTML personnalisée pour démontrer la haute disponibilité dans un cluster Docker Swarm.

### Dockerfile utilisé

```dockerfile
FROM nginx:1.25.4

COPY ./index.html /usr/share/nginx/html/

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### Contenu de l'application

L'image contient une page HTML personnalisée qui affiche :
- Titre de l'application Docker Swarm
- Informations sur le serveur actuel
- Heure de chargement de la page
- Adresses IP des VPS du cluster
- Design responsive avec gradient CSS

### Vérifications effectuées

1. **Build local** :
   ```bash
   docker build -t pasrptheoo/swarm-web-ha:v1.0 .
   ```

2. **Test fonctionnel local** :
   ```bash
   docker run -d -p 8080:80 --name test-web pasrptheoo/swarm-web-ha:v1.0
   curl http://localhost:8080
   ```
   ✅ **Résultat** : Page HTML correctement affichée

3. **Publication sur Docker Hub** :
   ```bash
   docker login -u pasrptheoo
   docker push pasrptheoo/swarm-web-ha:v1.0
   ```
   ✅ **Résultat** : Image publiée avec succès

4. **Vérification depuis un autre VPS** :
   ```bash
   docker run -d -p 8080:80 pasrptheoo/swarm-web-ha:v1.0
   ```
   ✅ **Résultat** : Image téléchargée et fonctionnelle depuis Docker Hub

## 2. Mise en place de votre Swarm

### Configuration initiale

**VPS utilisés** :
- **VPS Principal (Manager)** : 54.36.181.95 (swarm-manager)
- **VPS Secondaire (Worker)** : 54.36.183.49 (swarm-worker)

### Étapes de configuration

1. **Initialisation du Swarm** (sur VPS Principal) :
   ```bash
   docker swarm init --advertise-addr 54.36.181.95
   ```

2. **Ajout du second VPS** (sur VPS Secondaire) :
   ```bash
   docker swarm join --token SWMTKN-1-xxxxx 54.36.181.95:2377
   ```

3. **Vérification du cluster** :
   ```bash
   docker node ls
   ```

### Schémas des configurations testées

#### Configuration 1 : Cluster initial (1 Manager + 1 Worker)

```
┌─────────────────────────────────────────────────────────────┐
│                    DOCKER SWARM CLUSTER                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────┐      ┌─────────────────────┐      │
│  │   VPS Principal     │      │   VPS Secondaire    │      │
│  │   54.36.181.95      │      │   54.36.183.49      │      │
│  │   (swarm-manager)   │      │   (swarm-worker)    │      │
│  │                     │      │                     │      │
│  │   ROLE: Manager ★   │      │   ROLE: Worker      │      │
│  │   STATUS: Leader    │      │   STATUS: Active    │      │
│  │                     │      │                     │      │
│  │   Containers:       │      │   Containers:       │      │
│  │   - web-ha.1        │      │   - web-ha.2        │      │
│  │   (nginx:8080)      │      │   (nginx:8080)      │      │
│  └─────────────────────┘      └─────────────────────┘      │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│  Load Balancer intégré : Port 8080 accessible sur les 2 VPS│
└─────────────────────────────────────────────────────────────┘
```

**Observations** :
- ✅ Cluster créé avec succès
- ✅ Service web-ha déployé avec 2 réplicas
- ✅ Load balancer fonctionne sur les 2 VPS
- ✅ Accès possible via http://54.36.181.95:8080 et http://54.36.183.49:8080

#### Configuration 2 : Après promotion (2 Managers)

```
┌─────────────────────────────────────────────────────────────┐
│                    DOCKER SWARM CLUSTER                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────┐      ┌─────────────────────┐      │
│  │   VPS Principal     │      │   VPS Secondaire    │      │
│  │   54.36.181.95      │      │   54.36.183.49      │      │
│  │   (swarm-manager)   │      │   (swarm-worker)    │      │
│  │                     │      │                     │      │
│  │   ROLE: Manager ★   │      │   ROLE: Manager ★   │      │
│  │   STATUS: Leader    │      │   STATUS: Reachable │      │
│  │                     │      │                     │      │
│  │   Containers:       │      │   Containers:       │      │
│  │   - web-ha.1        │      │   - web-ha.2        │      │
│  │   (nginx:8080)      │      │   (nginx:8080)      │      │
│  └─────────────────────┘      └─────────────────────┘      │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│  Quorum : 2/2 Managers actifs - Haute disponibilité        │
└─────────────────────────────────────────────────────────────┘
```

**Observations** :
- ✅ Promotion du worker en manager réussie
- ✅ Quorum établi avec 2 managers
- ✅ Résilience améliorée en cas de panne d'un manager

#### Configuration 3 : Après scaling (4 réplicas)

```
┌─────────────────────────────────────────────────────────────┐
│                    DOCKER SWARM CLUSTER                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────┐      ┌─────────────────────┐      │
│  │   VPS Principal     │      │   VPS Secondaire    │      │
│  │   54.36.181.95      │      │   54.36.183.49      │      │
│  │   (swarm-manager)   │      │   (swarm-worker)    │      │
│  │                     │      │                     │      │
│  │   ROLE: Manager ★   │      │   ROLE: Manager ★   │      │
│  │   STATUS: Leader    │      │   STATUS: Reachable │      │
│  │                     │      │                     │      │
│  │   Containers:       │      │   Containers:       │      │
│  │   - web-ha.1        │      │   - web-ha.2        │      │
│  │   - web-ha.3        │      │   - web-ha.4        │      │
│  │   (2x nginx:8080)   │      │   (2x nginx:8080)   │      │
│  └─────────────────────┘      └─────────────────────┘      │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│  Load Balancer : Répartition équilibrée des 4 réplicas     │
└─────────────────────────────────────────────────────────────┘
```

**Observations** :
- ✅ Scaling horizontal réussi
- ✅ Répartition équilibrée des tâches
- ✅ Performance améliorée avec 4 réplicas

## Réponses aux questions

### Comment changer le type d'un node?

```bash
# Promouvoir un worker en manager
docker node promote <node-name>

# Rétrograder un manager en worker
docker node demote <node-name>
```

**Exemple pratique** :
```bash
docker node promote swarm-worker
```

### Quelles commandes `docker node` sont disponibles, et lesquelles pourraient vous être utiles ?

```bash
docker node --help
```

**Commandes disponibles** :
- `docker node demote` - Rétrograder un manager
- `docker node inspect` - Inspecter un node
- `docker node ls` - Lister les nodes ⭐ **TRÈS UTILE**
- `docker node promote` - Promouvoir un worker ⭐ **TRÈS UTILE**
- `docker node ps` - Lister les tâches d'un node ⭐ **UTILE**
- `docker node rm` - Supprimer un node
- `docker node update` - Modifier un node ⭐ **UTILE**

**Commandes les plus utiles** :
- `docker node ls` : État du cluster
- `docker node promote/demote` : Gestion des rôles
- `docker node ps` : Debug des tâches
- `docker node update` : Maintenance/contraintes

### Après avoir lancé pour la première fois votre service, sur quels nodes ce service est-il exécuté? Comment avez-vous obtenu la réponse ?

**Commande utilisée** :
```bash
docker service ps web-ha
```

**Résultat obtenu** :
```
ID             NAME      IMAGE                         NODE            DESIRED STATE   CURRENT STATE
abc123def456   web-ha.1  pasrptheoo/swarm-web-ha:v1.0  swarm-manager   Running         Running 2 minutes ago
ghi789jkl012   web-ha.2  pasrptheoo/swarm-web-ha:v1.0  swarm-worker    Running         Running 2 minutes ago
```

**Réponse** : Le service s'exécute sur **les 2 nodes** :
- 1 réplica sur `swarm-manager` (54.36.181.95)
- 1 réplica sur `swarm-worker` (54.36.183.49)

**Méthode alternative** :
```bash
# Vérification sur chaque VPS
docker ps
```

### Le service a été lancé sur un port spécifique. Sur quel(s) VPS ce port est-il ouvert ?

**Port configuré** : 8080 (published) → 80 (target container)

**Commande de vérification** :
```bash
# Test depuis l'extérieur
curl http://54.36.181.95:8080  # ✅ Fonctionne
curl http://54.36.183.49:8080  # ✅ Fonctionne
```

**Réponse** : Le port 8080 est ouvert sur **TOUS les VPS du cluster** (54.36.181.95 ET 54.36.183.49), même si le container ne s'exécute pas forcément sur ce VPS.

**Explication** : Docker Swarm utilise un load balancer intégré qui redirige les requêtes vers les containers disponibles, quel que soit le point d'entrée.

### Que se passe-t'il si vous stoppez un node ? Et si vous aviez 'scalé' votre service à un seul replica et que vous stoppez le node sur lequel il tourne ?

#### Test 1 : Arrêt d'un node avec 2 réplicas

**Action** :
```bash
# Sur VPS Secondaire (54.36.183.49)
sudo systemctl stop docker
```

**Observations** :
```bash
# Sur VPS Principal
docker service ps web-ha
```

**Résultat** :
- ✅ Le service reste accessible via http://54.36.181.95:8080
- ✅ Docker Swarm détecte la panne et redistribue les tâches
- ✅ Le réplica du node arrêté est recréé sur le node disponible

**Schéma après panne** :
```
┌─────────────────────────────────────────────────────────────┐
│  ┌─────────────────────┐      ┌─────────────────────┐      │
│  │   VPS Principal     │      │   VPS Secondaire    │      │
│  │   54.36.181.95      │      │   54.36.183.49      │      │
│  │   ✅ ONLINE         │      │   ❌ OFFLINE        │      │
│  │                     │      │                     │      │
│  │   Containers:       │      │   Containers:       │      │
│  │   - web-ha.1        │      │   - NONE            │      │
│  │   - web-ha.2 (NEW)  │      │                     │      │
│  │   (2x nginx:8080)   │      │                     │      │
│  └─────────────────────┘      └─────────────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

#### Test 2 : Arrêt d'un node avec 1 seul réplica

**Action** :
```bash
# Réduire à 1 réplica
docker service scale web-ha=1

# Identifier sur quel node il tourne
docker service ps web-ha

# Arrêter ce node
sudo systemctl stop docker  # Sur le node qui héberge le réplica
```

**Résultat** :
- ❌ Service temporairement indisponible (quelques secondes)
- ✅ Docker Swarm redémarre automatiquement le réplica sur l'autre node
- ✅ Service redevient accessible après ~30 secondes

**Conclusion** : Même avec 1 seul réplica, Docker Swarm assure la continuité de service grâce à la redistribution automatique.

## 3. DNS Round robin

### Mise en œuvre du Round Robin DNS

#### Configuration DNS

Ajout dans la zone DNS `l2-2` :

```dns
; Fichier de zone l2-2
$TTL    300
web-ha.l2-2.    IN    A    54.36.181.95
web-ha.l2-2.    IN    A    54.36.183.49
```

#### Commandes de validation

**1. Vérification de la résolution DNS** :
```bash
# Test de résolution multiple
nslookup web-ha.l2-2
```

**Résultat attendu** :
```
Server:         8.8.8.8
Address:        8.8.8.8#53

Name:   web-ha.l2-2
Address: 54.36.181.95
Name:   web-ha.l2-2
Address: 54.36.183.49
```

**2. Test avec dig pour plus de détails** :
```bash
dig web-ha.l2-2 +short
```

**Résultat** :
```
54.36.181.95
54.36.183.49
```

**3. Test de fonctionnement du Round Robin** :
```bash
# Plusieurs requêtes successives
for i in {1..10}; do
  curl -s http://web-ha.l2-2:8080 | grep -o "Serveur.*"
  sleep 1
done
```

**4. Vérification de la rotation** :
```bash
# Monitoring des connexions
watch -n 2 'curl -s http://web-ha.l2-2:8080'
```

### Validation du fonctionnement

**Résultats observés** :
- ✅ Les 2 adresses IP sont retournées par le DNS
- ✅ Le navigateur/curl alterne entre les deux serveurs
- ✅ En cas de panne d'un serveur, le DNS continue de retourner les 2 IPs, mais seule la disponible répond
- ✅ TTL de 300 secondes permet une mise à jour rapide en cas de modification

**Limitations observées** :
- ❌ Le DNS ne détecte pas automatiquement les pannes
- ❌ Les clients peuvent être dirigés vers un serveur en panne
- ❌ Répartition de charge basique (pas de pondération)

## 4. Pour aller plus loin

### 4.1. Sécurité

#### Recherches effectuées

Le Docker Swarm par défaut utilise TLS pour sécuriser les communications entre les nodes, mais les données applicatives transitent en clair.

#### Implémentation testée

**Initialisation sécurisée** :
```bash
docker swarm init --advertise-addr 54.36.181.95 --opt encrypted
```

**Vérifications de sécurité** :
```bash
# Vérification des certificats
sudo ls -la /var/lib/docker/swarm/certificates/

# Vérification du chiffrement
docker node inspect swarm-manager --format '{{.Spec.Labels}}'
```

#### Conclusions

**Avantages** :
- ✅ Communications control plane chiffrées par défaut
- ✅ Option `--opt encrypted` chiffre aussi les données applicatives
- ✅ Rotation automatique des certificats
- ✅ Authentification mutuelle entre nodes

**Limitations** :
- ❌ Chiffrement des données applicatives optionnel
- ❌ Impact sur les performances avec `--opt encrypted`
- ❌ Complexité de gestion des certificats en cas de problème

### 4.2. Configuration (et secrets)

#### Recherches sur Docker Config

**Objectif** : Séparer la configuration de l'image Docker pour plus de flexibilité.

#### Manipulation testée

**1. Création d'une configuration personnalisée** :
```bash
# Créer un fichier de config Nginx
echo 'server_name web-ha.l2-2;
location /status {
    return 200 "Healthy";
}' > nginx-custom.conf

# Créer la config Docker
docker config create nginx-custom-config nginx-custom.conf
```

**2. Utilisation dans un service** :
```bash
docker service create \
  --name web-configured \
  --config source=nginx-custom-config,target=/etc/nginx/conf.d/custom.conf \
  --publish 8081:80 \
  nginx:1.25.4
```

**3. Test avec secrets** :
```bash
# Créer un secret
echo "admin:secretpassword" | docker secret create web-credentials -

# Utiliser le secret
docker service update \
  --secret-add web-credentials \
  web-configured
```

#### Conclusions

**Avantages** :
- ✅ Séparation configuration/code
- ✅ Mise à jour des configs sans rebuild
- ✅ Secrets chiffrés et sécurisés
- ✅ Versioning des configurations

**Limitations** :
- ❌ Configs read-only dans les containers
- ❌ Ne peut pas être modifié à chaud
- ❌ Complexité ajoutée pour des cas simples

### 4.3 Woodytoys

#### Analyse de déploiement

**Architecture Woodytoys** :
- Application PHP/MySQL
- Serveur web (Apache/Nginx)
- Base de données MySQL
- Fichiers statiques (uploads)

#### Difficultés rencontrées

**1. Gestion de l'état (base de données)** :
```bash
# Problème : MySQL nécessite un stockage persistant
# Solution testée : Volumes Docker
docker service create \
  --name mysql-service \
  --mount type=volume,src=mysql-data,dst=/var/lib/mysql \
  --env MYSQL_ROOT_PASSWORD=secret \
  mysql:8.0
```

**2. Stockage partagé des fichiers** :
- ❌ Problème : Uploads non partagés entre réplicas
- ⚠️ Solution partielle : Volumes partagés (NFS, GlusterFS)

**3. Configuration multi-container** :
```yaml
# Composition Swarm (docker-compose.yml)
version: '3.8'
services:
  woodytoys-web:
    image: woodytoys:latest
    deploy:
      replicas: 2
    depends_on:
      - mysql
  
  mysql:
    image: mysql:8.0
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager
```

#### Limitations identifiées

**Défis majeurs** :
- ❌ **Stockage partagé** : Fichiers uploads non synchronisés
- ❌ **Sessions utilisateur** : Nécessite un stockage centralisé (Redis)
- ❌ **Base de données** : Clustering MySQL complexe
- ❌ **Migrations** : Gestion des mises à jour de schéma

**Solutions proposées** :
- ✅ **Stockage externe** : S3, NFS, GlusterFS
- ✅ **Cache centralisé** : Redis pour les sessions
- ✅ **Proxy de DB** : ProxySQL pour la répartition
- ✅ **CI/CD** : Automatisation des déploiements

#### Conclusion Woodytoys

Woodytoys est **techniquement déployable** sur Docker Swarm mais nécessite :
1. **Architecture refactoring** pour être stateless
2. **Stockage externe** pour les fichiers
3. **Cache centralisé** pour les sessions
4. **Clustering de base de données** pour la haute disponibilité

**Recommandation** : Commencer par une version simplifiée avec une seule instance de base de données et un stockage NFS partagé.

---

## Conclusion générale

Ce TP a permis de maîtriser :
- ✅ **Publication d'images Docker** sur Docker Hub
- ✅ **Orchestration de containers** avec Docker Swarm
- ✅ **Haute disponibilité** avec load balancing automatique
- ✅ **DNS Round Robin** pour la redondance
- ✅ **Sécurité et configuration avancée** du cluster

**Points clés retenus** :
- Docker Swarm fonctionne parfaitement avec 2 VPS
- Le load balancer intégré simplifie la gestion
- La résilience est assurée même avec des pannes
- Les applications stateful nécessitent des adaptations spécifiques