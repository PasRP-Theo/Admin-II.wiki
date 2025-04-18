# Analyse de Sécurité Informatique TP3 à TP7

Utilisation de l'IA pour la mise en forme git et quelques corrections de fautes de grammaires et orthographiques

## Introduction : 

Cette analyse de sécurité vise à identifier, évaluer et traiter les risques liés aux services mis en place durant les TP3 à TP7 : DNS, Web, Mail, et Docker (hébergé sur VPS).  
Elle repose sur une démarche structurée inspirée du syllabus théorique et des méthodes **ISO 27005** et **NIST CSF**.  
L’objectif est de proposer une sécurité "by design".

Elle comporte six points :  
- Identifier les biens à protéger  
- Lister les vulnérabilités et menaces pesant sur ces biens  
- Évaluer les risques  
- Choisir et mettre en œuvre des contre-mesures  
- Prévoir les risques résiduels et organiser la réponse aux incidents  
- Évaluer et maintenir les contre-mesures

## Schéma reseau:
![image](https://github.com/user-attachments/assets/f1fccea8-245c-49bd-b8d4-c4e27e83ae09)

---

## 1. Biens à protéger : 

- **Physiques** : VPS
- **Logiques** :  
  - Base de données MariaDB  
  - Mailbox des utilisateurs  
- **Services** : DNS, Mail et Web



## 2. Vulnérabilités et menaces :

### 2.1 VPS
- Risques : panne matérielle, accès physique, catastrophe naturelle, incident réseau ou incendie  
- Tous les services sont vulnérables au DDoS et au manque de mises à jour

### 2.2 Base de données
- Ports exposés  
- Mauvais isolement Docker  
- Identifiants en clair  
- Volumes pas sécurisés  

### 2.3 Mailbox
- Volumes pas sécurisés  
- Open relay  
- Mots de passe faibles

### 2.4 Service mail
- Pas de chiffrement 
- Mauvaise configuration SPF, DKIM et DMARC  
- Pas d’anti-spam

### 2.5 DNS
- Falsification des réponses  
- DNS tunneling
- Pas de DNSSEC  
- Le transfert de zone n'est pas sécurisé

### 2.6 Web
- Mauvais contrôle d’accès   
- Configuration négligée  
- Logs et alertes absents



## 3. Évaluation des risques : 

| #   | Menace                         | Proba     | Impact             | Risque       | Contre-mesure                                  |
|-----|--------------------------------|-----------|--------------------|--------------|------------------------------------------------|
| 1   | DDoS                           | Faible    | Service KO         | Faible       | Reverse proxy, protection OVH                  |
| 2   | Logiciels obsolètes            | Élevée    | Utilisation des failles        | Élevé        | Mises à jour régulières                        |
| 3   | Panne matérielle               | Moyenne   | Perte données      | Élevé        | Sauvegardes, redondance                        |
| 4   | Port MariaDB exposé           | Moyenne   | Accès non autorisé | Élevé        | Firewall, ports restreints                     |
| 5   | Comptes mail peu sécurisés    | Élevée    | Vol d’accès        | Élevé        | MDP forts + MFA                                |
| 6   | SPF/DKIM/DMARC mal configurés | Élevée    | Spoofing           | Élevé        | Tests de config, outils de validation          |
| 7   | Faible isolation Docker       | Élevée    | Accès croisé       | Élevé        | Réseaux isolés, segmentation                   |
| 8   | Volumes non sécurisés         | Moyenne   | Vol de données     | Élevé        | Permissions, chiffrement                       |
| 9   | Pas de TLS pour les mails     | Moyenne   | Interception       | Élevé        | STARTTLS, configuration stricte                |
| 10  | DNS non sécurisé              | Moyenne   | Fausse redirection | Élevé        | DNSSEC, config à jour                          |



## 4. Contre-mesures mises en place :

### VPS : 
- Accès root désactivé, port SSH changé  
- Authentification par clé uniquement  
- UFW configuré + Fail2ban actif  
- Réseaux Docker isolés

### Web :
- HTTPS via Nginx reverse proxy  
- Aucune donnée sensible côté client  
- Vérification des autorisations côté backend

### Mail :
- SPF, DKIM, DMARC correctement configurés  
- SMTP non ouvert, pas d’open relay  
- Mots de passe forts, MFA possible

### DNS :
- Accès BIND restreint en lecture  
- Transfert de zone limité aux IP autorisées  
- DNSSEC prévu

### Base de données :
- Port MariaDB non exposé  
- Utilisateur non-root utilisé  
- Volumes sécurisés



## 5. Risques résiduels :

- Panne OVH : pas de haute dispo automatique  
- Mauvaise configuration Docker ou mise à jour critique = faille potentielle  
- Service mail encore vulnérable au phishing  
- DNSSEC pas encore déployé  
- Reverse proxy : attention à la fuite de headers