<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Documentation WoodyToys - Architecture Distribuée avec Docker Swarm</h1>
<h2>1. Implémentation du Service Web avec Docker Stack</h2>
<h3>1.1 Architecture du système et découverte technique</h3>
<h4>Incompatibilité de la directive <code>build</code> avec Docker Swarm</h4>
<p>La directive <code>build</code> permet de construire des images à partir du code source local. Bien que cette approche soit parfaitement adaptée au développement, elle présente des contraintes critiques dans un environnement Docker Swarm :</p>
<ul>
<li><strong>Distribution du contexte de build</strong> : Les nœuds du cluster Swarm n'ont pas accès au contexte de build local, empêchant la construction d'images distribuée</li>
<li><strong>Prérequis d'images préparées</strong> : Swarm requiert des images déjà compilées et accessibles via un registre distant (Docker Hub, registre privé)</li>
<li><strong>Stratégie de résolution</strong> : Substitution de <code>build</code> par <code>image</code> et publication préalable des images sur un registre</li>
</ul>
<h4>Architecture des flux de données</h4>
<pre><code>┌─────────────┐    HTTP     ┌──────────────┐    REST API ┌─────────────┐
│   Client    │────────────▶│   Frontend   │────────────▶│   Backend   │
│ Navigateur  │◀────────────│   (Nginx)    │◀────────────│     API     │
└─────────────┘    HTML/JS  └──────────────┘    JSON     └─────────────┘
                                                                 │
                                                                 ▼
                            ┌──────────────┐             ┌─────────────┐
                            │    Cache     │◀────────────│  Base de    │
                            │   (Redis)    │   Requêtes  │  données    │
                            └──────────────┘     SQL     │ (PostgreSQL)│
                                                         └─────────────┘
</code></pre>
<p><strong>Détail des interactions :</strong></p>
<ol>
<li><strong>Client → Frontend</strong> : Le navigateur effectue des requêtes HTTP vers Nginx qui sert l'interface utilisateur et proxy les appels API</li>
<li><strong>Frontend → Backend API</strong> : Les requêtes sont transmises vers l'API qui traite la logique métier et retourne des réponses JSON structurées</li>
<li><strong>API → Base de données</strong> : L'API interroge PostgreSQL pour les opérations CRUD via des requêtes SQL optimisées</li>
<li><strong>API → Cache Redis</strong> : Implementation d'une couche de mise en cache pour améliorer les temps de réponse et réduire la charge sur la base de données</li>
</ol>
<h3>1.2 Stratégie de déploiement sur Swarm</h3>
<h4>Refactorisation de la configuration</h4>
<p><strong>Principales modifications du docker-compose.yml :</strong></p>
<ul>
<li>Substitution systématique des directives <code>build</code> par des références <code>image</code> pointant vers Docker Hub</li>
<li>Intégration de sections <code>deploy</code> configurant les stratégies de réplication pour chaque service</li>
<li>Définition des réseaux internes pour l'orchestration des communications inter-services</li>
</ul>
<p><em>${service}:"$version"
docker push pasrptheoo/woody</em>${service}:latest
done</p>
<p>echo "Déploiement terminé avec succès pour la version $version"</p>
<pre><code>
#### Commande de déploiement

```bash
docker stack deploy -c docker-compose.yml woodytoys
</code></pre>
<h3>1.3 Analyse des performances et diagnostic</h3>
<h4>Identification des goulots d'étranglement</h4>
<p><strong>Problématique détectée :</strong> Temps de chargement élevé causé par une ressource statique de 5.0 MB identifiée via les DevTools du navigateur.</p>
<p><strong>Méthodologie de mesure :</strong> Utilisation de <code>time wget -r</code> pour obtenir des métriques reproductibles et objectives.</p>
<p><strong>Baseline des performances :</strong></p>
<ul>
<li>Durée totale : 16s</li>
<li>Volume téléchargé : 2 fichiers représentant 4.8 MB</li>
<li>Débit moyen : 307 KB/s</li>
</ul>
<h4>Protocole d'évaluation comparative</h4>
<p><strong>Approche méthodologique :</strong></p>
<ul>
<li>Standardisation des mesures via <code>time wget -r</code> pour la reproductibilité</li>
<li>Tests comparatifs avant/après modification du facteur de réplication</li>
<li>Configurations évaluées : 1, 2, et 3 répliques pour les services API et Frontend</li>
<li>Collecte de métriques : temps d'exécution, volume de données, et débit réseau</li>
</ul>
<h4>Résultats de l'analyse comparative</h4>

Configuration | Temps réel | Temps utilisateur | Temps système | Débit réseau
-- | -- | -- | -- | --
1 réplique | 19.141s | 0.032s | 0.068s | 307 KB/s
2 répliques | 19.115s | 0.026s | 0.066s | 307 KB/s
3 répliques | 19.127s | 0.029s | 0.067s | 307 KB/s


<h4>Interprétation critique des résultats</h4>
<p><strong>L'augmentation du nombre de répliques n'apporte pas d'amélioration significative des performances.</strong> Les écarts observés restent dans la marge d'erreur statistique.</p>
<p><strong>Limites de l'approche testée :</strong></p>
<ul>
<li>Le facteur limitant principal reste la taille du fichier statique (4.8 MB)</li>
<li>La réplication n'optimise pas le débit de téléchargement d'une ressource unique</li>
<li>L'environnement de test ne reproduit pas les conditions de charge réelle multi-utilisateurs</li>
</ul>
<h3>1.4 Optimisations avancées de l'écosystème Docker Swarm</h3>
<p><strong>Au-delà de la simple réplication, plusieurs améliorations architecturales sont envisageables :</strong></p>
<h4>Monitoring proactif avec Health Checks</h4>
<pre><code class="language-yaml">healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:5000/api/ping"]
  interval: 30s
  timeout: 10s
  retries: 3
  start_period: 40s
</code></pre>
<ul>
<li>Surveillance automatique de l'état des services API</li>
<li>Récupération automatique en cas de défaillance détectée</li>
<li>Amélioration de la résilience globale du système</li>
</ul>
<h4>Contraintes de placement intelligentes</h4>
<pre><code class="language-yaml">deploy:
  placement:
    constraints:
      - node.labels.storage == ssd
      - node.role == manager
  update_config:
    parallelism: 1
    delay: 10s
</code></pre>
<ul>
<li>Garantie de déploiement de la base de données sur des nœuds performants</li>
<li>Optimisation des performances I/O grâce aux contraintes matérielles</li>
<li>Stratégie de mise à jour progressive pour maintenir la disponibilité</li>
</ul>
<h2>2. Mise en place d'un cache Redis</h2>
<h3>2.1 Configuration du service Redis</h3>
<h4>Ajout dans docker-compose.yml</h4>
<pre><code class="language-yaml">redis:
  image: redis:latest
  networks:
    woody_net:
      aliases:
        - redis
  deploy:
    replicas: 3
</code></pre>
<h3>2.2 Adaptation du code backend Flask</h3>
<pre><code class="language-python">from flask import Flask, request
from flask_cors import CORS
import redis
import woody

app = Flask('my_api')
cors = CORS(app)

r = redis.Redis(host='redis', port=6379, db=0)

@app.get('/api/ping')
def ping():
    return 'ping'
</code></pre>
<h3>2.3 Mesures de performances avec cache</h3>
<h4>Résultats comparatifs</h4>
<p><strong>Sans cache (première requête) :</strong></p>
<pre><code>real    0m18.151s
user    0m0.001s
sys     0m0.010s
</code></pre>
<p><strong>Avec cache (requête suivante) :</strong></p>
<pre><code>real    0m3.090s
user    0m0.011s
sys     0m0.000s
</code></pre>
<h2>3. Content Delivery Network (CDN)</h2>
<h3>3.1 Contexte d'implémentation</h3>
<p><strong>Note :</strong> L'intégration d'un CDN n'a pas été concrétisée dans le cadre de ce projet en raison de contraintes budgétaires (politique de non-utilisation de moyens de paiement personnels pour les travaux académiques).</p>
<h3>3.2 Analyse théorique des bénéfices CDN</h3>
<h4>Avantages stratégiques</h4>
<ul>
<li><strong>Optimisation de la latence</strong> : Déploiement géographiquement distribué des ressources statiques</li>
<li><strong>Délestage du serveur principal</strong> : Transfert de la charge des assets statiques vers l'infrastructure CDN</li>
<li><strong>Amélioration de l'expérience utilisateur</strong> : Réduction significative des temps de chargement grâce à la proximité des serveurs edge</li>
<li><strong>Scalabilité élastique</strong> : Absorption automatique des pics de trafic sans impact sur l'infrastructure backend</li>
</ul>
<h4>Synthèse</h4>
<p>L'implémentation d'un CDN constitue une solution complémentaire aux optimisations déjà mises en œuvre (réplication de services et cache Redis), offrant une approche holistique pour l'amélioration des performances globales.</p>
<h2>4. Stratégies d'optimisation de base de données</h2>
<h3>4.1 Architecture recommandée : Réplication Master-Slave</h3>
<h4>Concept architectural</h4>
<p>Mise en place d'une topologie où une base de données principale (Master) centralise toutes les opérations d'écriture, tandis qu'une ou plusieurs instances secondaires (Slaves) maintiennent des copies synchronisées dédiées aux opérations de lecture.</p>
<h4>Bénéfices de l'approche</h4>
<ul>
<li><strong>Distribution intelligente de la charge</strong> : Ségrégation des opérations CRUD selon leur nature (lecture/écriture)</li>
<li><strong>Scalabilité horizontale des performances</strong> : Multiplication des ressources dédiées aux requêtes de consultation</li>
<li><strong>Résilience opérationnelle</strong> : Redondance active en cas de défaillance de l'instance principale</li>
<li><strong>Élasticité d'infrastructure</strong> : Capacité d'ajout de slaves selon l'évolution des besoins</li>
</ul>
<h4>Défis et considérations</h4>
<ul>
<li><strong>Complexité administrative</strong> : Configuration et maintenance d'architecture distribuée plus exigeantes</li>
<li><strong>Latence de cohérence</strong> : Délai inhérent à la propagation des modifications vers les instances slaves</li>
<li><strong>Impact budgétaire</strong> : Multiplication des ressources infrastructure nécessaires</li>
</ul>
<h4>Spécificités techniques</h4>
<ul>
<li><strong>Cohérence éventuelle</strong> : Acceptation d'une désynchronisation temporaire entre Master et Slaves</li>
<li><strong>Stratégie de failover</strong> : Nécessité d'un mécanisme de basculement automatique en cas de panne du nœud principal</li>
<li><strong>Monitoring avancé</strong> : Surveillance de la latence de réplication et de l'état de santé des instances</li>
</ul></body></html><!--EndFragment-->
</body>
</html>