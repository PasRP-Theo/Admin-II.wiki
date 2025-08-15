TP10 : High Scalability on Woodytoys
Noms des auteurs :

Nicolas Hoedenaeken
Charles Robert
P-A Hausman

Date de réalisation : 18/05

1. Micro-services
+ Expliquez comment vous avez divisé votre infrastructure en différents
+ micro-services, en illustrant par un schéma.
On est passe d'une infrastructure monolithe a une infrastructure en micro-sevices. Pour ce faire, nous avons divise notre API en 3 API specialises.

1

+ Qu'avez-vous dû adapter dans vos containers pour implémenter ces changements ?
Structure des fichiers pour les 3 API :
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
On a ensuite cree des Dockerfiles pour chaques services.

Voir :

[Dockerfile api_misc](https://github.com/NicoHoed/AdminII-TP/blob/main/tp09-10/services/api_misc/Dockerfile)
[Dockerfile api_orders](https://github.com/NicoHoed/AdminII-TP/blob/main/tp09-10/services/api_orders/Dockerfile)
[Dockerfile api_products](https://github.com/NicoHoed/AdminII-TP/blob/main/tp09-10/services/api_products/Dockerfile)

Mise à jour du [docker-compose.yml](https://github.com/NicoHoed/AdminII-TP/blob/main/tp09-10/services/docker-compose.yml)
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
+ Qu'avez-vous changé dans votre configuration nginx? 
Modifications de la config Nginx
On a ajouté plusieurs blocs location afin de router les requêtes de l’API vers leurs micro-services respectifs selon leur URL.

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
2. Communication Asynchrone
+ Expliquez comment vous avez mis en place votre messagerie RabbitMQ.
+ Qui émet les messages?
+ Que contiennent-ils?
+ Qui les reçoit?
+ N'hésitez pas à illustrer vos explications par un schéma. 
Pour gérer le traitement long des commandes sans bloquer l’API, nous avons mis en place Redis en mode Pub/Sub. Le service api_orders émet les messages dès qu’une commande est créée : il publie sur le canal orders un JSON contenant l’order_id et le nom du produit. De l’autre côté, api_products lance un thread au démarrage qui s’abonne en continu à orders, désérialise chaque message, exécute la validation coûteuse (woody.make_heavy_validation) puis sauvegarde le résultat (woody.save_order).

Service redis ajouté au docker-compose.yml
  redis:
    image: redis:latest
    networks:
      woody_net:
        aliases:
          - redis
    deploy:
      replicas: 3
+ Documentez votre configuration RabbitMQ et indiquez ce que vous avez du
+ changer au niveau du code ou de la configuration des éléments pré-existants de
+ votre infrastructure. 
Nous n’avons pas utilisé RabbitMQ : l’ajout de Redis au docker-compose.yml et deux changements de code ont suffi :

api_orders : remplacement de l’appel synchrone

- process_order(order_id, product)
+ r.publish("orders", json.dumps({
+   "order_id": order_id,
+   "order":    product
+ }))
api_products : ajout d’un thread d’écoute

def listen_for_orders():
    pubsub = redis_client.pubsub()
    pubsub.subscribe('orders')
    for msg in pubsub.listen():
        if msg['type']=='message':
            data = json.loads(msg['data'])
            process_order(data["order_id"], data["order"])
3. API Gateway
+ Documentez comment vous avez protégé votre API contre une utilisation abusive. 
Pour protéger notre API contre une utilisation abusive, nous avons mis en place une limitation au niveau de Nginx. Chaque adresse IP est autorisée à envoyer au maximum cinq requêtes par seconde. Si ce seuil est dépassé, Nginx renvoie un code 429 Too Many Requests, ce qui permet de préserver la disponibilité et la réactivité du service en cas de pic de trafic ou d’attaques par saturation.

limit_req_zone $binary_remote_addr zone=gateway:1m rate=5r/s;

limit_req zone=gateway;
limit_req_status 429;

+ Expliquez votre procédure de validation de votre API Gateway. 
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