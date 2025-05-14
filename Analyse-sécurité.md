# Analyse de Sécurité Informatique TP3 à TP7

- Theo Mertens (PasRP-Théo)
- Barish (baris-ux)
- Akbar (akbarNz)

Utilisation de l'IA pour la mise en forme git et quelques corrections de fautes d'orthographes

## Introduction : 

Elle est divisée en 6 points :  
- Identifier les biens à protéger  
- Lister les vulnérabilités et menaces pesant sur ces biens  
- Évaluer les risques  
- Choisir et mettre en œuvre des contre-mesures  
- Prévoir les risques résiduels et organiser la réponse aux incidents  
- Évaluer et maintenir les contre-mesures

## Schéma reseau:
![image](https://github.com/user-attachments/assets/79868ad5-b4ca-4814-ad1a-dd570d78ce80)

---

## 1. Biens à protéger : 
### Physique :
- VPS (serveur virtuel privé) hébergé chez OVH
### Logique :
- La bdd (MariaDB)
- Les mailBox users
### Services :
- Service DNS gérant la résolution de noms de domaine.
- Service Mail.
- Service Web hébergeant l'application principale.

## 2. Vulnérabilités et menaces pesant sur ces biens :

### VPS : 
- les risques : panne matérielle, accès physique pas disponible ou catastrophe naturelle 
- Pas a l'abris de DDoS et au manque de mises à jour
- vulnérable aux attaques par brute force si fail2ban mal configuré

### Base de données :
- Les ports sont exposés : Ports de base de données accessibles depuis l'extérieur ce qui facilite les tentatives d'intrusion.
- Mauvaise Isolation Docker : Conteneurs mal configurés permettant une élévation de privilèges.
- Volumes non sécurisés : Données stockées sans protection adéquate, ce qui peut donner un accès non autorisé.

### Mailbox :
- Volumes non sécurisés : Données mail stockées sans chiffrement.
- Open relay : Serveur mail qui peut-être utilisé pour relayer du spam.
- Mots de passe faible : Mots de passe pas assez robustes ce qui ca facilite les fuites de comptes.

### Service mail :
- Pas de chiffrement : Communications exposant les données à l'interception.
- Mauvaise Configuration : SPF, DKIM et DMARC mal configurés => usurpation d'identité.
- courriers indésirables : liens/pièces jointes malveillants, saturation boîte mail.

### DNS :
- DNS tunneling : Technique permettant de contourner les contrôles réseau via des requêtes DNS.
- Pas de DNSSEC : Vulnérabilité aux attaques d'empoisonnement de cache DNS.
- Transfert de zone n'est pas sécurisé : Possibilité d'obtenir des informations complètes sur la structure DNS.

### Web :
- Mauvais contrôle d’accès : Permissions mal définies pouvant permettre des accès non autorisés.
- Configuration négligée : Paramètres par défaut ou mal optimisés créant des failles de sécurité.
- Logs et alertes absents : Logs insuffisants empêchant la détection et l'analyse des incidents.


## 3. Évaluer des risques : 

| #   | Menace                              | Probabilité | Impact | Risque | Contre-mesure                                                                 |
|-----|-------------------------------------|-------------|--------|--------|--------------------------------------------------------------------------------|
| 1   | Attaque DDoS                        | Faible      | Fort   | Moyen  | Reverse proxy, protection OVH        |
| 2   | Logiciels obsolètes                 | Fort        | Fort   | Fort   | Mises à jour régulières     |
| 3   | Panne matérielle                    | Moyen       | Fort   | Fort   | Sauvegardes                 |
| 4   | Port MariaDB exposé                 | Moyen       | Fort   | Fort   | Configuration du pare-feu, restriction d’accès par IP, isolation réseau       |
| 5   | Comptes mail peu sécurisés          | Fort        | Fort   | Fort   | Politique de mots de passe renforcée, authentification à deux facteurs        |
| 6   | Attaque DoS sur site web            | Moyen       | Moyen  | Moyen  | Limitation du nombre de connexions, cache distribué                           |
| 7   | DNS tunneling                       | Faible      | Moyen  | Faible | Surveillance du trafic DNS, filtrage des requêtes anormales                   |
| 8   | Open relay mail                     | Moyen       | Fort   | Fort   | Configuration restrictive du relais SMTP, authentification obligatoire        |
| 9   | Absence de chiffrement mail         | Fort        | Moyen  | Fort   | Implémentation de TLS pour les communications SMTP                            |
| 10  | Transfert de zone DNS non sécurisé  | Moyen       | Moyen  | Moyen  | Restriction des transferts aux serveurs autorisés uniquement                  
| 11  | Mots de passe faible                | Fort        | Fort   | Fort   | Ajout d'une double authentification, utilisation de mots de passe forts
| 12  | Courriers indésirable               | Fort        | Fort   | Moyen  | Filtre anti-spam
| 13  | absence de dnssec                   | moyen       | Fort   | Fort   | Configuration de DNSSEC
| 14  | fail2ban mal configuré              | Fort        | Fort   | Fort   | Configuration correct des jails
| 15  | SPF, DKIM et DMARC mal configurés   | moyen       | Fort   | Fort   | Configuration correct de SPF, DKIM et DMARC
| 16  | Volumes non sécurisés               | moyen       | Fort   | Fort   | Chiffrement correct des volumes
| 17  | Mauvais contrôle d’accès            | moyen       | Fort   | Fort   | 
| 18  | Absence de logs et alertes          | Fort        | Fort   | Fort   | ajout de logs détaillés + alerte des évenements suspects.

## 4. Choisir et mettre en oeuvre des contre-mesures pour contrer les risques :

### VPS : 
Tout d'abord, nous avons les pannes matérielles, accès physique non disponible, catastrophe naturelle qui peut etre contrer avec la mise en place d'un système de sauvegarde externe, qui sauvegarderait de manière quotidienne les données sur un service cloud, On peut valider ceci en faisant un test de restauration sur base des données sauvegarder sur le cloud.

Ensuite, on a l'exposition aux attaques DDoS qui peut être contrer en activant la protection anti-DDoS d'ovh et en configurant un reverse proxy Nginx en limitant le débit de connections. On peut valider ceci en simulant plusieurs connections pour voir si la protection est efficace.

Pour finir, les attaques par force brute qui peut se contrer en configurant un UFW et un Fail2ban actif, il consiste en la désactivation de l'accès root direct, changement du port SSH standard, mise en place d'une authentification par clé uniquement et configuration de Fail2ban pour bloquer les adresses IP après plusieurs échecs d'authentification et peut-être valider avec des tests de connections pour voir que cela se bloque bien

### Web :
Tout d'abord, nous avons les mauvais contrôle d'accès qui se contre a l'aide d'un système d'authentification robuste, en ajoutant des roles et permissions aux utilisateurs et il peut-être valider en testant les différents roles mis

Ensuite, on a la configuration négligée, dans lequel il faudrait durcir la configuration du serveur web en configurant de manière optimisée  un Nginx avec la désactivation de fonctionnalités non essentielles et la restriction de methodes HTTP autorisées

Pour finir, on a les logs et alertes absents qui se contre en ajoutant un système de logs détaillés du serveur web et un système d'alerte des évenements suspects. On peut valider ceci en vérifiant régulierement le contenu des logs et en testant les alertes installées

### Mail :
Tout d'abord, on a les volumes non sécurisés qui peuvent etre contrer par le chiffrement de données mail stockées, et on peut vérifier cela grâce a l'état du chiffrement a l'aide de tests de récupération de données depuis un volumes bruts

Ensuite, la configuration open relay, qui peut-etre contrer a l'aide de restrictive du relais SMTP, cela consiste a la configuration du serveur mail pour refuser le relais de messages provenant de sources non authentifiées et mise en place de listes d'expéditeurs autorisés, et cela peut-etre valider grace a des outils de vérification d'open relay.

Pour finir, les mots de passe faibles, il suffit juste de renforcée les mots de passe en utilisant au moins 12 caractères avec complexité (majuscules, minuscules, chiffres, symboles). On peut valider ca grâce a des sites qui test la fiabilité des mots de passe

### DNS :
Pour commencer, on va parler du DNS tunneling, qui se contre a l'aide de surveillance du trafic DNS et filtrage des requêtes anormales, ca consiste a la mise en place d'un système de détection d'anomalies dans les requêtes DNS (taille, fréquence, entropie des noms de domaine) et blocage des modèles suspects. Cela se valide grâce a des tests de tentatives de tunneling DNS pour vérifier la détection et le blocage effectif.

Ensuite, l'absence de DNSSEC qui se contre grâce a une implémentation progressive de DNSSEC, en configurant la signature DNSSEC pour le domaine principal et validation des entrées DNS signées et se valide avec différents outils du web et des tests de résolution pour confirmer le fonctionnement correct.

Pour finir, le transfert de zone non sécurisé qui se contre a l'aide de restriction et authentification des transferts de zone, cela constiste en la configuration pour limiter les transferts de zone aux serveurs secondaires légitimes avec authentification TSIG, et on peut le valider grace a des tentatives de transfert de zone non autorisées pour vérifier les refus et confirmation des transferts légitimes avec les clés TSIG configurées.

### Base de données :
Pour commencer, on va parler des ports exposés à l'extérieur, on doit contrer ca en rendant les ports de mariaDB non accessible. Pour ce faire nous allons faire la configuration du pare-feu UFW pour bloquer tout accès externe au port MariaDB (3306) et limitation des connexions uniquement aux conteneurs Docker autorisés via des réseaux Docker isolés. On peut verifier cela a l'aide de scans de ports réguliers depuis l'extérieur pour confirmer l'invisibilité du service et tests d'accès depuis différents conteneurs pour vérifier les restrictions.

Ensuite, la mauvaise isolation Docker, pour contrer cela nous allons utiliser des comptes utilisateurs avec des permissions minimales. Nous allons utiliser le mode read-only pour les systèmes de fichiers quand c'est possible. on peut tester la fiabliter avec des tests de tentatives d'évasion de conteneur.

Pour finir, on a les volumes non sécurisés, on va chiffrer des données au repos, faire des sauvegardes régulières et sécurisées. Pour ce faire nous allons mettre en place du chiffrement des volumes Docker contenant les données MariaDB et configuration de permissions restrictives sur les fichiers de données. Pour le valider il suffit de faire des tests de récupération des données en cas de compromission du conteneur.

## 5. Prévoir les risques résiduels et organiser la réaction en cas d’incident :

Tous les risques ne seront pas identifiés ou contrés, donc il est important de se prémunir contre ce qu'on appelle les risques résiduels. Ces derniers sont soit des risques identifiés mais non mitigés par des contre-mesures, soit des risques non connus (failles zero-day par ex.). Dans le premier cas, il importe de les documenter sérieusement, mais dans les deux cas, la seule solution est de travailler non pas à la prévention, mais plutôt à la réaction face à une attaque. L'objectif est alors de minimiser l'impact global de cette attaque, en mitigeant les dégâts et en rétablissant au plus vite le fonctionnement de l'organisation (business continuity). Idéalement, l'organisation devrait disposer d'un plan de reprise d'activité (Disaster Recovery Plan) pour définir les démarches à réaliser dans ce cas de figure.
Deux métriques sont souvent utilisées pour la planification de la gestion en cas d'attaque : le RPO et le RTO.

RPO : Recovery Point Objective : Durée maximum de données que l'organisation accepte de perdre lors d'une panne. La définition de cette métrique permettra notamment de définir une politique de backup adéquate.
RTO : Recovery Time Objective. Il s'agira de la durée maximum admissible d'indisponibilité d'un système informatique. Cette durée inclura la détection, l'analyse, la réaction et la mise en œuvre des plans de secours, jusqu'au rétablissement du fonctionnement de la ressource considérée.

Pour notre infrastructure, nous avons du définir:

Détection
Pour pouvoir réagir à une attaque, la première étape est de pouvoir la détecter. Nous avons mis en place les outils de détection suivants :

Centralisation des logs via ELK Stack (Elasticsearch, Logstash, Kibana)
Système de détection d'intrusion (IDS) Suricata pour surveiller le trafic réseau
Surveillance de l'intégrité des fichiers avec OSSEC
Alertes automatiques en cas d'événements suspects (connexions multiples échouées, requêtes anormales)
Monitoring des performances système pour détecter les anomalies (charge CPU, utilisation mémoire)

Réaction
Une fois l'attaque détectée, il faut y réagir, c'est-à-dire l'analyser et arriver à l'arrêter, en y apportant une réponse. Notre procédure de réaction comprend :

Chaîne d'escalade précise avec contacts d'urgence disponibles 24/7
Procédure d'isolation des systèmes compromis du reste du réseau
Protocole d'analyse forensique pour identifier l'origine et l'étendue de la compromission
Documentation des actions entreprises pour faciliter l'analyse post-incident
Communication aux parties prenantes selon la gravité de l'incident

Récupération
Enfin, en parallèle ou après l'étape de réaction, vient l'étape de récupération, visant à rétablir le bon fonctionnement de l'organisation. Notre plan de récupération inclut :

Restauration des données à partir des sauvegardes chiffrées stockées hors-site
Procédure de validation de l'intégrité des systèmes restaurés
Mise en place temporaire de systèmes alternatifs pour les services critiques
Plan de tests post-restauration pour vérifier le bon fonctionnement
Analyse post-mortem pour améliorer nos défenses et procédures futures

La documentation complète de notre plan de gestion des incidents est régulièrement mise à jour et des exercices de simulation sont organisés trimestriellement pour familiariser l'équipe avec les procédures.


## 6. Evaluer et maintenir les contre-mesures :

Le maintien d’un niveau de sécurité élevé passe par différentes actions comme la mise à jour des images Docker et des correctifs, la surveillance continue des logs et du réseau, les tests périodiques des mécanismes de sauvegarde et restauration, et les audits trimestriels des services critiques tels que Mail, Web et DNS.