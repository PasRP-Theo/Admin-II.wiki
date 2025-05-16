# Analyse de Sécurité Informatique TP3 à TP7

- Theo Mertens (PasRP-Théo)
- Barish (baris-ux)
- Akbar (akbarNz)

---

- Utilisation de l'IA pour la mise en forme git et quelques corrections de fautes d'orthographes
- Utilisation de Wikipedia pour RPO et RTO
- OVH
- Ubuntu. UFW - Uncomplicated Firewall. Disponible sur : [https://help.ubuntu.com/community/UFW](https://help.ubuntu.com/community/UFW)
- Fail2Ban [https://www.fail2ban.org/wiki/](https://www.fail2ban.org/wiki/)
- Mozilla [https://observatory.mozilla.org](https://observatory.mozilla.org)
- OWASP [https://owasp.org/www-project-top-ten/](https://owasp.org/www-project-top-ten/)
- MXToolbox [https://mxtoolbox.com](https://mxtoolbox.com)
- DNSViz [https://dnsviz.net](https://dnsviz.net)
- Docker [https://docs.docker.com/security/](https://docs.docker.com/security/)
- MariaDB [https://mariadb.com/kb/en/security/](https://mariadb.com/kb/en/security/)


## Introduction : 

Elle est divisée en 6 points :  
- Identifier les biens à protéger  
- Lister les vulnérabilités et menaces pesant sur ces biens  
- Évaluer les risques  
- Choisir et mettre en œuvre des contre-mesures  
- Prévoir les risques résiduels et organiser la réponse aux incidents  
- Évaluer et maintenir les contre-mesures

## Schéma reseau:
![image](https://github.com/user-attachments/assets/39de4488-026a-45cd-ba6d-847b4ed8469f)

## Explication schema

### Accès depuis Internet

Les clients externes accèdent au VPS (IP publique `54.36.183.49`) à travers un pare-feu principal. Ce dernier filtre les connexions et ne permet que l’accès à certains ports nécessaires :

- **SSH (port 55777)** : pour l'administration distante
- **HTTP (port 80) / HTTPS (port 443)** : accès au site web
- **DNS (port 53)** : résolution de noms
- **Mail (ports 25, 143, 993, 587)** : envoi et réception de courriels

Le pare-feu principal bloque toute tentative de connexion non autorisée (trafic indésirable ou potentiellement malveillant).

### 2. Infrastructure du VPS

L’infrastructure repose sur des conteneurs Docker, chacun ayant un rôle bien défini et isolé dans des sous-réseaux dédiés.

#### Réseaux Docker utilisés

- `192.168.160.0/24` : réseau pour le serveur mail
- `192.168.96.0/24` : réseau pour le serveur DNS
- `172.21.0.0/16` : réseau pour les services web

### 3. Services internes

#### Serveurs mail et DNS

- `192.168.160.2` : conteneur mail (SMTP/IMAP)
- `192.168.96.2` : conteneur DNS pour la zone `l2-2.ephec-ti.be`

#### Zone Web (DMZ)

Les services web sont organisés selon une architecture classique :

- `172.21.0.2` : conteneur **nginx**
  - Sert d'interface HTTP/HTTPS externe
  - Fait office de reverse proxy vers PHP
- `172.21.0.3` : conteneur **php**
  - Traite les requêtes dynamiques
- `172.21.0.4` : conteneur **mariadb**
  - Contient la base de données
  - Accessible uniquement depuis le conteneur PHP

Deux réseaux Docker spécifiques sont utilisés ici :
- `dmz` : relie `nginx` à `php`
- `db_net` : relie `php` à `mariadb`

### 4. Pare-feux

Deux niveaux de pare-feu sont mis en place :

#### Pare-feu principal (niveau VPS)

- Gère l’ensemble du trafic entrant et sortant depuis/vers Internet
- Redirige les ports vers les bons conteneurs selon leur fonction

#### Pare-feu interne (zone Docker)

- Isole la zone Docker du reste du réseau interne
- Autorise uniquement les flux nécessaires :
  - HTTP/HTTPS vers `nginx`
  - Communication interne entre services via des sous-réseaux Docker

### 5. Administration

- L’accès SSH est disponible uniquement sur le port 55777
- Les services ne sont exposés à l’extérieur que s’ils sont nécessaires
- L'administration du système est cloisonnée et sécurisée via des règles strictes

### 6. Objectifs atteints

- Séparation claire des rôles entre services (mail, DNS, web)
- Filtrage précis et efficace du trafic
- Isolation des services sensibles grâce aux réseaux Docker privés
- Exposition minimale des ports pour réduire la surface d’attaque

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
Tout d'abord, nous avons les pannes matérielles, accès physique non disponible, catastrophe naturelle. Pour y remedier, la mise en place d'un système de sauvegarde externe, qui sauvegarderait de manière quotidienne les données sur un service de stockage cloud, On peut valider ceci en faisant un test de restauration sur base des données sauvegarder sur le cloud.

Ensuite, on a l'exposition aux attaques DDoS qui peut être contrer en activant la protection anti-DDoS d'ovh et en configurant un reverse proxy Nginx en limitant le débit de connections. On peut valider ceci en simulant plusieurs connections pour voir si la protection est efficace.

Pour finir, les attaques par force brute qui peut se contrer en configurant un UFW et un Fail2ban actif, il consiste en la désactivation de l'accès root direct, changement du port SSH standard, mise en place d'une authentification par clé uniquement et configuration de Fail2ban pour bloquer les adresses IP après plusieurs échecs d'authentification et peut-être valider avec des tests de connections pour voir que cela se bloque bien.

### Web :
Tout d'abord, nous avons les mauvais contrôle d'accès qui se contre a l'aide d'un système d'authentification robuste, en ajoutant des roles et permissions aux utilisateurs et il peut-être valider en testant les différents roles définis.

Ensuite, on a la configuration négligée, dans lequel il faudrait durcir la configuration du serveur web en configurant de manière optimisée un Nginx avec la désactivation de fonctionnalités non essentielles et la restriction de méthodes HTTP autorisées.

Pour finir, l'absence de logs et alertes peut etre un risque important, cela peut se contrer en ajoutant un système de logs détaillés du serveur web et un système d'alerte des évenements suspects. On peut valider ceci en vérifiant régulierement le contenu des logs et en testant les alertes installées.

### Mail :
Tout d'abord, les volumes non sécurisés peuvent etre protegés par le chiffrement de données mail stockées, et on peut vérifier cela grâce a l'état du chiffrement a l'aide de tests de récupération de données depuis un volumes bruts.

Ensuite, la configuration open relay, qui peut-etre contrer a l'aide de restriction du relais SMTP, cela consiste a la configuration du serveur mail pour refuser le relais de messages provenant de sources non authentifiées et aussi grace a la mise en place de listes d'expéditeurs autorisés, et cela peut-être valider grace a des outils de vérification d'open relay.

Pour finir, les mots de passe faibles, il suffit juste de renforcée les mots de passe en utilisant au moins 12 caractères avec complexité (majuscules, minuscules, chiffres, etc). On peut valider ca grâce a des sites qui test la fiabilité des mots de passe.

### DNS :
Pour commencer, on va parler du DNS tunneling, qui se contre a l'aide de surveillance du trafic DNS et filtrage des requêtes anormales, cela consiste a la mise en place d'un système de détection d'anomalies dans les requêtes DNS (taille, fréquence, etc) ainsi qu'un blocage des modèles suspects. Cela se valide grâce a des tests de tentatives de tunneling DNS pour vérifier la détection et le blocage.

Ensuite, l'absence de DNSSEC qui peut etre attenuée grâce a une implémentation progressive de DNSSEC, en configurant la signature DNSSEC pour le domaine principal et validation des entrées DNS signées et se valide avec différents outils du web et des tests de résolution pour confirmer le fonctionnement correct.

Pour finir, le transfert de zone non sécurisé qui se contre a l'aide de restriction et authentification des transferts de zone, cela constiste en la configuration pour limiter les transferts de zone aux serveurs secondaires légitimes avec authentification TSIG, et on peut le valider grace a des tentatives de transfert de zone non autorisées pour vérifier les refus et confirmation des transferts légitimes avec les clés TSIG configurées.

### Base de données :
Pour commencer, on va parler des ports exposés à l'extérieur, on doit contrer ca en rendant les ports de mariaDB non accessible depuis l'exterieur. Pour ce faire nous allons faire la configuration du pare-feu UFW pour bloquer tout accès externe au port MariaDB (3306) et limitation des connexions uniquement aux conteneurs Docker autorisés via des réseaux Docker isolés. On peut verifier cela  à l’aide de scans de ports effectués depuis l’extérieur et de tests de connexion entre conteneurs pour confirmer les restrictions.

Ensuite, la mauvaise isolation Docker, pour contrer cela nous allons utiliser des comptes utilisateurs avec des permissions minimales. Nous allons utiliser le mode read-only pour les systèmes de fichiers quand c'est possible. on peut tester la fiabliter avec des tests de tentatives d'évasion de conteneur.

Pour finir, on a les volumes non sécurisés, on va chiffrer des données au repos, faire des sauvegardes régulières et sécurisées. Pour ce faire nous allons mettre en place du chiffrement des volumes Docker contenant les données MariaDB et configuration de permissions restrictives sur les fichiers de données. Pour le valider il suffit de faire des tests de récupération des données en cas de compromission du conteneur.

## 5. Prévoir les risques résiduels et organiser la réaction en cas d’incident :

Tous les risques ne seront pas identifiés ou contrés, donc il est important d'anticiper les risques résiduels. Ces derniers sont soit des risques identifiés mais non mitigés par des contre-mesures, soit des risques non connus (failles zero-day par ex.). Dans le premier cas, il est important de travailler sur base de reaction et non prévention. Le but est donc de rendre l'impact de cette attaque la moins importante possible.

Deux techniques sont souvent utilisées pour la gestion en cas d'attaque : le RPO et le RTO.

RPO : Recovery Point Objective : Durée maximum de données que l'organisation accepte de perdre lors d'une panne. La définition de cette métrique permettra notamment de définir une politique de backup adéquate.
RTO : Recovery Time Objective. Il s'agira de la durée maximum admissible d'indisponibilité d'un système informatique. Cette durée inclura la détection, l'analyse, la réaction et la mise en œuvre des plans de secours, jusqu'au rétablissement du fonctionnement de la ressource considérée.

Pour notre infrastructure, nous avons du définir 3 niveaux:

- Detection
- Reaction
- Recuperation

Détection
Pour pouvoir réagir à une attaque, la première étape est de savoir la détecter. Nous avons mis en place les outils de détection suivants : la centralisation des logs, le système de détection d'intrusion pour surveiller le trafic réseau, Monitoring des performances système pour détecter les anomalies et les alertes automatiques en cas d'événements suspects.

Réaction
Une fois l'attaque détectée, il faut y réagir, c'est-à-dire l'analyser et tenter et donc arriver à l'arrêter, en y apportant une réponse. Notre procédure de réaction comprend : la procédure d'isolation des systèmes compromis du reste du réseau, l'identification de l'origine et l'étendue de la menace et la communication entre les parties impactées

Récupération
Et pour finir la récupération inclut : la restauration des données à partir des sauvegardes chiffrées stockées hors-site, la procédure de validation de l'intégrité des systèmes restaurés et une mise en place temporaire de systèmes alternatifs pour les services importants.

## 6. Evaluer et maintenir les contre-mesures :

Le maintien d’un niveau de sécurité élevé passe par différentes actions comme la mise à jour des images Docker afin de corriger les vulnerabilités connus, la surveillance continue des logs et du réseau qui permet la detection d'activités malveillantes ou anormales, les tests périodiques des mécanismes de sauvegarde et restauration cela assure une restauration rapide des données critiques en cas de problemes, et les audits trimestriels des services critiques tels que Mail, Web et DNS, qui permet d'evaluer l'efficacité des controles en place, de detecter de nouvelles vulnérabilités.

Cette demarche permet de rendre la robustesse du service de plus en plus sur de jour en jour.