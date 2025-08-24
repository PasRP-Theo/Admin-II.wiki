# TP10 : High Scalability on Woodytoys

## 1. Architecture Micro-services

### Transformation de l'infrastructure

L'architecture monolithique a été restructurée en une approche micro-services. Cette refactorisation a conduit à la séparation de notre API principale en trois APIs spécialisées et indépendantes.

### Réorganisation des containers

**Architecture des fichiers pour les 3 APIs :**

```
TP09-10/
│
├── services/
│   ├── api_misc/
│   ├── api_orders/
│   ├── api_products/
│   ├── database/
│   ├── front/
│   ├── reverse-proxy/
│   ├── build_push.sh
│   └── docker-compose.yml
└── libs/
    └── ...
```

```yaml
api_misc:
  image: pasrptheoo/woody_api_misc
  restart: always
  networks:
    woody_net:
      aliases:
        - api_misc
  deploy:
    replicas: 1

api_orders:
  image: pasrptheoo/woody_api_orders
  restart: always
  networks:
    woody_net:
      aliases:
        - api_orders
  deploy:
    replicas: 1

api_products:
  image: pasrptheoo/woody_api_products
  restart: always
  networks:
    woody_net:
      aliases:
        - api_products
  deploy:
    replicas: 1
```

### Routage avec Nginx

Le reverse-proxy Nginx a été configuré avec plusieurs blocs `location` permettant d'acheminer les requêtes API vers les micro-services appropriés selon leur endpoint :

```nginx
server {
  listen 8080;

  location  /api/misc {
    proxy_pass http://api_misc:5000/;
  }
  location  /api/orders {
    proxy_pass http://api_orders:5000/;
  }
  location  /api/products {
    proxy_pass http://api_products:5000/;
  }

  location  /api/ {
    proxy_pass http://api_misc:5000/;
  }

  location / {
    proxy_pass http://front:80;

    # Cette limitation simule une situation de trafic élevé
    limit_rate 300k;
  }
}
```

## 2. Système de Communication Asynchrone

### Implémentation de la messagerie

Afin d'éviter le blocage de l'API lors du traitement des commandes complexes, un système de messagerie asynchrone basé sur Redis en mode Pub/Sub a été déployé.

**Émission des messages :** Le service `api_orders` publie automatiquement un message à chaque création de commande.

**Format des messages :** Les données sont publiées sur le canal `orders` sous forme de JSON incluant l'`order_id` et le nom du produit.

**Traitement des messages :** Au démarrage, `api_products` lance un thread dédié qui s'abonne au canal `orders`. Ce processus désérialise chaque message reçu, exécute la validation intensive (`woody.make_heavy_validation`), puis persiste le résultat via `woody.save_order`.

**Ajout du service Redis au docker-compose.yml :**

```yaml
redis:
  image: redis:latest
  networks:
    woody_net:
      aliases:
        - redis
  deploy:
    replicas: 3
```

### Implémentation technique

L'utilisation de Redis a permis d'éviter l'ajout de RabbitMQ. Seuls deux modifications de code ont été nécessaires :

**Dans api_orders :** transition du traitement synchrone vers asynchrone

```python
# Configuration précédente
- process_order(order_id, product)

# Nouvelle implémentation
+ r.publish("orders", json.dumps({
+   "order_id": order_id,
+   "order":    product
+ }))
```

**Dans api_products :** création d'un listener en arrière-plan

```python
def listen_for_orders():
    pubsub = redis_client.pubsub()
    pubsub.subscribe('orders')
    for msg in pubsub.listen():
        if msg['type']=='message':
            data = json.loads(msg['data'])
            process_order(data["order_id"], data["order"])
```

## 3. API Gateway et Sécurisation

### Protection anti-DDoS

Une stratégie de limitation du taux de requêtes a été implémentée au niveau de Nginx pour protéger l'infrastructure contre les abus. Chaque adresse IP est limitée à un maximum de cinq requêtes par seconde. Lorsque cette limite est dépassée, le serveur retourne une erreur HTTP 429 (Too Many Requests), garantissant ainsi la stabilité du service en cas de surcharge ou d'attaques par déni de service.

```nginx
limit_req_zone $binary_remote_addr zone=gateway:1m rate=5r/s;

limit_req zone=gateway;
limit_req_status 429;
```

### Tests de validation

**Scénario 1 : Requêtes respectant la limite (intervalle de 0.2s) :**

```bash
theocle@anzeyimavps:~/TP9_10/services/reverse-proxy$ for i in {1..10}; do   curl -s -o /dev/null -w "%{http_code}\n" -L http://localhost:8080/api/ping;  sleep 0.2;  done
200
200
200
200
200
200
200
200
200
200
```

**Scénario 2 : Requêtes dépassant la limite (intervalle de 0.1s) :**

```bash
theocle@anzeyimavps:~/TP9_10/services/reverse-proxy$ for i in {1..10}; do   curl -s -o /dev/null -w "%{http_code}\n" -L http://localhost:8080/api/ping;  sleep 0.1;  done
200
429
200
429
200
429
200
429
200
429
```