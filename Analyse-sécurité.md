# Analyse de Sécurité Informatique TP3 à TP7

- Theo Mertens
- Barish
- Akbar

Utilisation de l'IA pour la mise en forme git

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
- Pas d’anti-spam : Vulnérabilité aux mails malveillants.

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
| 10  | Transfert de zone DNS non sécurisé  | Moyen       | Moyen  | Moyen  | Restriction des transferts aux serveurs autorisés uniquement                  |


## 4. Choisir et mettre en oeuvre des contre-mesures pour contrer les risques :

### VPS : 
#### Panne matérielle, accès physique non disponible, catastrophe naturelle :
- Contre-mesure : Mise en place d'un système de sauvegarde externalisé et automatisé
- Description : Configuration de sauvegardes quotidiennes chiffrées du système et des données vers un service cloud distinct du fournisseur VPS principal.
- Validation : Tests de restauration mensuels à partir des sauvegardes pour vérifier l'intégrité et la complétude des données. Documenter le temps nécessaire à la restauration pour assurer le respect du RTO.

#### Exposition aux attaques DDoS :
- Contre-mesure : Activation de la protection anti-DDoS d'OVH et configuration d'un reverse proxy
- Description : Utilisation des services de mitigation DDoS fournis par OVH, couplés à un reverse proxy Nginx configuré avec des règles de limitation de débit et de connections.
- Validation : Simulations de charge périodiques pour vérifier la résistance de l'infrastructure et ajuster les seuils de déclenchement des protections.

#### Manque de mises à jour : 
- Contre-mesure : Automatisation des mises à jour de sécurité
- Description : Configuration de mises à jour automatiques pour les correctifs de sécurité, et création d'une procédure de vérification régulière des mises à jour majeures.
- Validation : Vérification hebdomadaire des logs de mise à jour et maintenance d'un registre des versions actuelles de tous les logiciels critiques.

#### Attaques par force brute :
- Contre-mesure : Sécurisation de l'accès SSH et déploiement de Fail2ban
- Description : Désactivation de l'accès root direct, changement du port SSH standard, mise en place d'une authentification par clé uniquement et configuration de Fail2ban pour bloquer les adresses IP après plusieurs échecs d'authentification.
- Validation : Tests périodiques de tentatives de connexion avec des outils comme Hydra pour vérifier le bon fonctionnement des blocages.

(
- Accès root désactivé, port SSH changé  
- Authentification par clé uniquement  
- UFW configuré + Fail2ban actif
)

### Web :
#### Mauvais contrôle d'accès
- Contre-mesure : Implémentation d'un système d'authentification robuste
- Description : Mise en place d'un système d'authentification à plusieurs facteurs pour les accès administratifs et définition précise des rôles et permissions utilisateurs.
- Validation : Tests d'élévation de privilèges et vérification des contrôles d'accès pour confirmer l'efficacité des restrictions.

#### Configuration négligée
- Contre-mesure : Durcissement de la configuration du serveur web
- Description : Configuration optimisée de Nginx avec désactivation des fonctionnalités non essentielles, ajout d'en-têtes de sécurité (HSTS, CSP, X-Content-Type-Options) et restriction des méthodes HTTP autorisées.
- Validation : Audits de configuration avec des outils comme Mozilla Observatory et correction des faiblesses identifiées.



#### Logs et alertes absents
- Contre-mesure : Mise en place d'un système de journalisation et de surveillance
- Description : Configuration de logs détaillés pour le serveur web avec centralisation via ELK Stack (Elasticsearch, Logstash, Kibana) et définition d'alertes sur les événements suspects.
- Validation : Vérification régulière de la collecte des logs et tests de déclenchement des alertes pour confirmer le bon fonctionnement du système de surveillance.

(
- HTTPS : Configuration Nginx en reverse proxy avec certificats Let's Encrypt.
- Limitation de débit : Configuration pour prévenir les attaques par saturation.
)

### Mail :
#### Volumes non sécurisés
- Contre-mesure : Chiffrement des données mail stockées
- Description : Implémentation du chiffrement des volumes contenant les boîtes mail et définition de politiques de rétention des données.
- Validation : Vérification de l'état du chiffrement par des tests de récupération de données depuis les volumes bruts.
#### Configuration open relay :
- Contre-mesure : Configuration restrictive du relais SMTP
- Description : Configuration du serveur mail pour refuser le relais de messages provenant de sources non authentifiées et mise en place de listes d'expéditeurs autorisés.
- Validation : Tests réguliers avec des outils de vérification d'open relay comme mxtoolbox.com pour confirmer le bon fonctionnement des restrictions.



#### Mots de passe faibles :
- Contre-mesure : Politique de mots de passe renforcée
- Description : Mise en place d'une politique exigeant des mots de passe d'au moins 12 caractères avec complexité (majuscules, minuscules, chiffres, symboles) et expiration tous les 90 jours.
- Validation : Audits périodiques des mots de passe avec des outils comme John the Ripper pour identifier les mots de passe faibles et forcer leur renouvellement.

(
- SPF, DKIM, DMARC doit etre correctement configurés  
- pas d’open relay  
- mots de passe forts
)

### DNS :
#### DNS tunneling :
- Contre-mesure : Surveillance du trafic DNS et filtrage des requêtes anormales
- Description : Mise en place d'un système de détection d'anomalies dans les requêtes DNS (taille, fréquence, entropie des noms de domaine) et blocage des modèles suspects.
- Validation : Tests périodiques de tentatives de tunneling DNS pour vérifier la détection et le blocage effectif.



#### Absence de DNSSEC :
- Contre-mesure : Implémentation progressive de DNSSEC
- Description : Configuration de la signature DNSSEC pour le domaine principal et validation des entrées DNS signées.
- Validation : Vérification de la chaîne de confiance DNSSEC avec des outils comme DNSViz et tests de résolution pour confirmer le fonctionnement correct.

#### Transfert de zone non sécurisé : 
- Contre-mesure : Restriction et authentification des transferts de zone
- Description : Configuration pour limiter les transferts de zone aux serveurs secondaires légitimes avec authentification TSIG (Transaction SIGnature).
- Validation : Tentatives de transfert de zone non autorisées pour vérifier les refus et confirmation des transferts légitimes avec les clés TSIG configurées.

(
- Accès BIND restreint en lecture 
- Transfert de zone limité aux IP autorisées 
)

### Base de données :
#### Ports exposés à l'extérieur :
- Contre-mesure : Isolation réseau et restriction d'accès
- Description : Configuration du pare-feu UFW pour bloquer tout accès externe au port MariaDB (3306) et limitation des connexions uniquement aux conteneurs Docker autorisés via des réseaux Docker isolés.
- Validation : Scans de ports réguliers depuis l'extérieur pour confirmer l'invisibilité du service et tests d'accès depuis différents conteneurs pour vérifier les restrictions.

#### Mauvaise isolation Docker :
- Contre-mesure : Durcissement de la configuration des conteneurs
- Description : Application du principe de moindre privilège avec drop des capabilities non nécessaires, limitation des ressources (CPU, RAM), et utilisation du mode read-only pour les systèmes de fichiers quand c'est possible.
- Validation : Audits de sécurité Docker avec des outils comme Docker Bench Security et tests de tentatives d'évasion de conteneur.

#### Volumes non sécurisés :
- Contre-mesure : Chiffrement des données et gestion sécurisée des volumes
- Description : Mise en place du chiffrement des volumes Docker contenant les données MariaDB et configuration de permissions restrictives sur les fichiers de données.
- Validation : Vérification périodique des permissions sur les volumes et test de récupération des données en cas de compromission du conteneur.

(
- Port MariaDB pas exposé : Configuration pour que le port MariaDB ne soit accessible qu'en interne. 
- Utilisateur qui n'est pas du root a utilisé : Utilisation de comptes utilisateurs dédiés avec permissions minimales.
- les volumes à sécurisés : Chiffrement des données au repos, sauvegarde régulière et sécurisée.
)

## 5. Prévoir les risques résiduels et organiser la réaction en cas d’incident :

il faut donc prévoir des procédures de détection, réaction et récupération. Les indicateurs RPO et RTO sont la pour ca. Une détection rapide avec des outils adéquats. La réaction permet de limiter la grandeur des dégâts, et la récupération permet un retour à la normale.

## 6. Evaluer et maintenir les contre-mesures :

- Mises à jour régulières des images Docker et patchs
- Surveillance continue des logs et des comportements réseau
- Tests périodiques des mécanismes de récupération
- Audit des configurations (Mail, Web, DNS) tous les trimestres