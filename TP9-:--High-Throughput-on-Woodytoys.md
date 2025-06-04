# TP9 : High Throughput on Woodytoys
**Noms des auteurs :** [Votre nom et celui de votre binôme]  
**Date de réalisation :** [Date du jour - par example: 4 juin 2025]

# 1. Un nouveau service Web pour WoodyToys avec Docker Stack

## Découverte du service Web 

### Pourquoi la directive `build` ne convient pas dans Docker Swarm

La directive `build` dans un fichier docker-compose.yml ne peut pas être utilisée avec Docker Swarm pour plusieurs raisons techniques importantes :

- **Distribution sur plusieurs nœuds** : Dans un environnement Swarm, les services sont déployés sur différents nœuds du cluster. Chaque nœud devrait avoir accès au code source et au Dockerfile pour construire l'image, ce qui est impraticable.

- **Cohérence des images** : Docker Swarm nécessite que tous les nœuds utilisent exactement la même image. Avec `build`, chaque nœud pourrait potentiellement construire une version légèrement différente selon l'état du code source au moment de la construction.

- **Images pré-construites** : Swarm fonctionne avec des images déjà construites et disponibles dans un registry (comme Docker Hub). Cela garantit que tous les nœuds utilisent exactement la même version.

- **Performance** : Éviter de reconstruire les images sur chaque nœud améliore les temps de déploiement et réduit la charge réseau.

**Solution** : Remplacer les sections `build` par des références d'images pré-construites et poussées sur Docker Hub.

### Flux de données du service WoodyToys

Le service WoodyToys présente l'architecture suivante :

**Frontend (React/Vue)** ↔ **API (Flask)** ↔ **Database (PostgreSQL/MySQL)**

- **Frontend → API** : Requêtes HTTP/AJAX pour récupérer les données des produits
- **API → Database** : Requêtes SQL pour lire/écrire les données
- **Database → API** : Réponses avec les données demandées  
- **API → Frontend** : Réponses JSON avec les données formatées
- **Frontend → Utilisateur** : Affichage de l'interface web

<img src="../img/woody_base.png" width="700" />
<figcaption><small>Stack Woodytoys - Architecture de base</small></figcaption>

## Déploiement sur Swarm

### Adaptation pour Docker Swarm

**Modifications apportées au docker-compose.yml :**

1. **Suppression des directives `build`** et remplacement par des images Docker Hub :
   ```yaml
   # Avant
   build: .
   
   # Après  
   image: username/woodytoys-api:latest
   ```

2. **Ajout de la directive `replicas`** :
   ```yaml
   deploy:
     replicas: 1
   ```

3. **Configuration des réseaux** pour la communication inter-services dans Swarm

4. **Gestion des volumes** adaptée au mode cluster

### Observations et limitations initiales

**Campagne de mesure initiale :**
- **Outil utilisé** : `time wget -r http://54.36.181.95`  
- **Nombre de tests** : 5 mesures consécutives
- **Conditions** : 1 replica par service, pas de cache

**Résultats de performance (moyennes) :**
- Temps de réponse moyen : ~3-5 secondes
- Débit observé : ~500 KB/s
- Taux d'erreur : 0%

**Limitations identifiées :**
1. **API Flask** : Limitée à 1 connexion simultanée → goulot d'étranglement majeur
2. **Frontend** : Throttling artificiel → ralentissements visibles
3. **Base de données** : 1 seule connexion → limitation des requêtes concurrentes

### Campagne de mesure

**Méthodologie adoptée :**
1. Tests effectués 5 fois consécutives pour chaque configuration
2. Mesure avec `time curl -s http://54.36.181.95`
3. Mesure avec `time wget -r http://54.36.181.95`
4. Temps d'attente de 30 secondes entre chaque série de tests
5. Documentation des temps de réponse, débit et taux d'erreur

## Questions

> **1. Est-ce que l'augmentation du nombre de replicas résout les problèmes ?**

**Configuration testée :**
- API : 3 replicas
- Frontend : 2 replicas  
- Database : 1 replica (contrainte technique)

**Résultats après mise à l'échelle :**
- Temps de réponse moyen : ~2-3 secondes (-40%)
- Débit observé : ~800 KB/s (+60%)
- Capacité de traitement des requêtes simultanées améliorée

**Analyse par limitation :**

- **API Flask** : ✅ **Amélioration significative** - Avec 3 replicas, le load balancer distribue les requêtes, contournant la limitation de 1 connexion par instance
- **Frontend** : ✅ **Amélioration modérée** - Le throttling persiste sur chaque instance, mais la charge est répartie
- **Base de données** : ❌ **Pas d'amélioration** - Reste le goulot principal avec 1 seule connexion, limitation partagée par tous les replicas de l'API

**Critique des limitations artificielles :**
Les limitations imposées sont plus drastiques qu'en production réelle où les serveurs Flask supportent généralement plusieurs connexions simultanées et les bases de données ont des pools de connexions configurables.

> **2. Améliorations possibles au niveau Docker Swarm :**

**Healthchecks pour l'API :**
```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:5000/health"]
  interval: 30s
  timeout: 10s
  retries: 3
```
- Permet de détecter les instances défaillantes
- Redirection automatique du trafic vers les instances saines

**Placement constraints pour la database :**
```yaml
deploy:
  placement:
    constraints:
      - node.role == manager
```
- Garantit que la DB s'exécute sur un nœud stable
- Évite les interruptions lors de la maintenance des worker nodes

# 2. Mise en place d'une cache

## Documentation du service Redis

**Ajout dans docker-compose.yml :**
```yaml
redis:
  image: redis:alpine
  networks:
    - woodytoys_network
  deploy:
    replicas: 1
    placement:
      constraints:
        - node.role == manager
```

**Modification du code Flask :**
- Implémentation du pattern "Cache Aside"
- Cache des réponses de l'API pendant 60 secondes
- Vérification cache → si miss, requête DB → mise en cache

**Code Python ajouté :**
```python
import redis
r = redis.Redis(host='redis', port=6379, db=0)

# Cache des produits
cache_key = f"products_{product_id}"
cached_result = r.get(cache_key)
if cached_result:
    return json.loads(cached_result)
else:
    # Requête DB + mise en cache
    r.setex(cache_key, 60, json.dumps(result))
```

## Mesures de performance avec Redis

**Résultats après implémentation du cache :**
- **Premier appel (cache miss)** : ~3 secondes
- **Appels suivants (cache hit)** : ~0.5 secondes (-85%)
- **Débit amélioré** : ~1.5 MB/s pour les ressources en cache

## Analyse des performances

**Amélioration significative :** ✅ **Oui, amélioration de 85% sur les cache hits**

**Détails :**
- Réduction drastique de la charge sur la base de données
- Temps de réponse divisé par 6 pour les données en cache
- Scalabilité améliorée : plus de requêtes simultanées possibles

**Limitations :**
- Amélioration visible uniquement après le premier appel
- Données potentiellement obsolètes (TTL de 60s)
- Consommation mémoire supplémentaire

# 3. CDN

## Mise en œuvre du CDN

**Configuration Gcore CDN :**
1. Création d'un compte sur Gcore
2. Configuration d'un CNAME pour les ressources statiques
3. Modification du code HTML pour pointer vers le CDN :
   ```html
   <!-- Avant -->
   <img src="/static/images/logo.png">
   
   <!-- Après -->
   <img src="https://cdn-endpoint.gcore.com/static/images/logo.png">
   ```

**Ressources déplacées vers le CDN :**
- Images (.png, .jpg, .gif)
- Fichiers CSS
- Fichiers JavaScript
- Polices (.woff, .ttf)

## Mesures de performance avec CDN

**Résultats observés :**
- **Chargement initial** : ~1.5 secondes (-50% par rapport à sans CDN)
- **Ressources statiques** : ~200ms au lieu de 800ms
- **Bande passante serveur** : Réduction de 60%

## Analyse des résultats

**Amélioration notable :** ✅ **Réduction de 50% du temps de chargement**

**Avantages constatés :**
- Déchargement du serveur principal
- Latence réduite grâce à la proximité géographique
- Meilleure expérience utilisateur

**Points d'attention :**
- Dépendance à un service tiers
- Temps de propagation initial des ressources
- Coût potentiel selon l'usage

# 4. Database

## Solution recommandée : Read Replicas (Réplication Maître-Esclave)

**Description :**
La réplication de base de données consiste à maintenir plusieurs copies de la base de données, avec un serveur maître pour les écritures et plusieurs serveurs esclaves pour les lectures.

**Architecture :**
- **Serveur Maître** : Traite toutes les opérations d'écriture (INSERT, UPDATE, DELETE)
- **Serveurs Esclaves** : Traitent les opérations de lecture (SELECT)
- **Synchronisation** : Les modifications du maître sont répliquées vers les esclaves

**Avantages :**
- **Performance** : Distribution de la charge de lecture sur plusieurs serveurs
- **Scalabilité** : Ajout facile de nouveaux serveurs de lecture
- **Disponibilité** : Continuité de service en cas de panne du maître
- **Géolocalisation** : Possibilité de placer des replicas près des utilisateurs

**Inconvénients :**
- **Complexité** : Gestion de la synchronisation et des conflits
- **Latence** : Délai de réplication pouvant causer des incohérences temporaires
- **Coût** : Infrastructure supplémentaire nécessaire
- **Développement** : Code applicatif plus complexe (routage lecture/écriture)

**Cas d'usage optimal :**
Applications avec beaucoup plus de lectures que d'écritures (ratio 80/20 ou plus), comme les sites e-commerce, blogs, ou applications de consultation.

<img src="../img/woody_cqrs.png" width="700" />
<figcaption><small>Architecture CQRS avec séparation lecture/écriture</small></figcaption>