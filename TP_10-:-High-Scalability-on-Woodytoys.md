# TP10 : High Scalability on Woodytoys

**Noms des auteurs :**
- Nicolas Hoedenaeken
- Charles Robert
- P-A Hausman

**Date de réalisation :** 18/05

## 1. Micro-services

### Division de l'infrastructure

Nous sommes passés d'une infrastructure monolithe à une infrastructure en micro-services. Pour ce faire, nous avons divisé notre API en 3 APIs spécialisées.

### Adaptations des containers

**Structure des fichiers pour les 3 APIs :**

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

Nous avons ensuite créé des Dockerfiles pour chaque service :

- [[Dockerfile api_misc](https://github.com/NicoHoed/AdminII-TP/blob/main/tp09-10/services/api_misc/Dockerfile)](https://github.com/NicoHoed/AdminII-TP/blob/main/tp09-10/services/api_misc/Dockerfile)
- [[Dockerfile api_orders](https://github.com/NicoHoed/AdminII-TP/blob/main/tp09-10/services/api_orders/Dockerfile)](https://github.com/NicoHoed/AdminII-TP/blob/main/tp09-10/services/api_orders/Dockerfile)
- [[Dockerfile api_products](https://github.com/NicoHoed/AdminII-TP/blob/main/tp09-10/services/api_products/Dockerfile)](https://github.com/NicoHoed/AdminII-TP/blob/main/tp09-10/services/api_products/Dockerfile)

**Mise à jour du [[docker-compose.yml](https://github.com/NicoHoed/AdminII-TP/blob/main/tp09-10/services/docker-compose.yml)](https://github.com/NicoHoed/AdminII-TP/blob/main/tp09-10/services/docker-compose.yml) :**

```yaml
api_misc:
  image: chali12/woody_api_misc
  restart: always
  networks:
    woody_net:
      aliases:
        - api_misc
  deploy:
    replicas: 1

api_orders:
  image: chali12/woody_api_orders
  restart: always
  networks:
    woody_net:
      aliases:
        - api_orders
  deploy:
    replicas: 1

api_products:
  image: chali12/woody_api_products
  restart: always
  networks:
    woody_net:
      aliases:
        - api_products
  deploy:
    replicas: 1
```

### Configuration Nginx

Nous avons ajouté plusieurs blocs location afin de router les requêtes de l'API vers leurs micro-services respectifs selon leur URL :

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

    # This limit has to stay because it's used to simulate a high traffic situation
    limit_rate 300k;
  }
}
```

## 2. Communication Asynchrone

### Mise en place de la messagerie

Pour gérer le traitement long des commandes sans bloquer l'API, nous avons mis en place Redis en mode Pub/Sub.

**Émetteur des messages :** Le service `api_orders` émet les messages dès qu'une commande est créée.

**Contenu des messages :** Il publie sur le canal `orders` un JSON contenant l'`order_id` et le nom du produit.

**Récepteur des messages :** `api_products` lance un thread au démarrage qui s'abonne en continu à `orders`, désérialise chaque message, exécute la validation coûteuse (`woody.make_heavy_validation`) puis sauvegarde le résultat (`woody.save_order`).

**Service redis ajouté au docker-compose.yml :**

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

### Configuration et modifications

Nous n'avons pas utilisé RabbitMQ : l'ajout de Redis au docker-compose.yml et deux changements de code ont suffi :

**api_orders :** remplacement de l'appel synchrone

```python
# Avant
- process_order(order_id, product)

# Après
+ r.publish("orders", json.dumps({
+   "order_id": order_id,
+   "order":    product
+ }))
```

**api_products :** ajout d'un thread d'écoute

```python
def listen_for_orders():
    pubsub = redis_client.pubsub()
    pubsub.subscribe('orders')
    for msg in pubsub.listen():
        if msg['type']=='message':
            data = json.loads(msg['data'])
            process_order(data["order_id"], data["order"])
```

## 3. API Gateway

### Protection contre l'utilisation abusive

Pour protéger notre API contre une utilisation abusive, nous avons mis en place une limitation au niveau de Nginx. Chaque adresse IP est autorisée à envoyer au maximum cinq requêtes par seconde. Si ce seuil est dépassé, Nginx renvoie un code 429 Too Many Requests, ce qui permet de préserver la disponibilité et la réactivité du service en cas de pic de trafic ou d'attaques par saturation.

```nginx
limit_req_zone $binary_remote_addr zone=gateway:1m rate=5r/s;

limit_req zone=gateway;
limit_req_status 429;
```

### Procédure de validation

**Test avec intervalle de 0.2s (sous la limite) :**

```bash
shared@vps-f1293670:~/tp09-10/services/reverse-proxy$ for i in {1..10}; do   curl -s -o /dev/null -w "%{http_code}\n" -L http://localhost:8080/api/ping;  sleep 0.2;  done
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

**Test avec intervalle de 0.1s (au-dessus de la limite) :**

```bash
shared@vps-f1293670:~/tp09-10/services/reverse-proxy$ for i in {1..10}; do   curl -s -o /dev/null -w "%{http_code}\n" -L http://localhost:8080/api/ping;  sleep 0.1;  done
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