# TP7 : Sécurisation du service mail

## Introduction

Ce TP vise à mettre en place et sécuriser un service mail complet utilisant Docker Mailserver (DMS) avec authentification de domaine, chiffrement TLS et filtrage anti-spam.

## Environnement de travail et organisation

### Répartition des services
- **VPS Principal** : Hébergement du service mail (mail.l2-2.ephec-ti.be)
- **IP du serveur** : 54.36.181.95
- **Domaine utilisé** : ephec-ti.be
- **Container** : Docker Mailserver (DMS) avec Postfix/Dovecot

Le service mail est isolé dans un container Docker pour faciliter la maintenance et la sécurité.

## 1. Mise en place du service mail

### Configuration DNS initiale
```bash
# Records DNS ajoutés
ephec-ti.be.    IN MX 10 mail.l2-2.ephec-ti.be.
mail.l2-2.ephec-ti.be.    IN A    54.36.181.95
```

### Étapes principales de configuration

#### 1.1 Récupération des fichiers de configuration
```bash
DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master"
wget "${DMS_GITHUB_URL}/compose.yaml"
wget "${DMS_GITHUB_URL}/mailserver.env"
```

#### 1.2 Configuration des fichiers
- **compose.yaml** : Modification du hostname vers `mail.l2-2.ephec-ti.be`
- **mailserver.env** : Configuration `SSL_TYPE=letsencrypt`

#### 1.3 Génération des certificats TLS
```bash
sudo certbot certonly --standalone -d mail.l2-2.ephec-ti.be
```

#### 1.4 Démarrage et création des utilisateurs
```bash
docker compose up -d

# Création des utilisateurs (dans les 2 minutes suivant le démarrage)
docker exec -ti mailserver setup email add user1@ephec-ti.be
docker exec -ti mailserver setup email add user2@ephec-ti.be
docker exec -ti mailserver setup alias add postmaster@ephec-ti.be user1@ephec-ti.be
```

### Procédure de validation

#### Tests de connectivité
```bash
# Vérification des ports
docker ps
netstat -tlnp | grep docker

# Tests SMTP
telnet mail.l2-2.ephec-ti.be 25    # SMTP standard
telnet mail.l2-2.ephec-ti.be 587   # SMTP avec STARTTLS
telnet mail.l2-2.ephec-ti.be 465   # SMTPS (TLS implicite)

# Tests IMAP
telnet mail.l2-2.ephec-ti.be 143   # IMAP standard
telnet mail.l2-2.ephec-ti.be 993   # IMAPS (TLS implicite)
```

#### Test avec client mail
- Configuration d'un client mail (Thunderbird/Outlook)
- Envoi et réception d'emails de test
- Vérification des logs : `docker logs mailserver`

### Première évaluation MXToolbox
**Résultats attendus avant sécurisation :**
- SPF Record : Absent
- DKIM : Non configuré
- DMARC : Absent
- PTR Record : Non aligné
- MX Record : Configuré
- Ports ouverts : 25, 587, 465, 143, 993

### Réponses aux questions

#### 1. Gestion des utilisateurs
Les utilisateurs sont gérés via **un fichier plat** dans Docker Mailserver :
- Stockage dans `/var/mail/`
- Commande : `docker exec -ti mailserver setup email add`
- Pas d'intégration Unix directe ni de base de données

#### 2. Format de mailbox
Le format utilisé est **Maildir** :
- Un répertoire par utilisateur
- Emails stockés individuellement
- Structure : `/var/mail/domaine.com/utilisateur/`

## 2. Sécurisation du service mail

### 2.1. Analyse du chiffrement TLS

#### Ports ouverts et analyse
```bash
docker exec -ti mailserver netstat -tlnp
```

**Ports identifiés :**
- **Port 25** : SMTP standard (non chiffré, STARTTLS disponible)
- **Port 587** : SMTP soumission avec STARTTLS (TLS explicite)
- **Port 465** : SMTPS (TLS implicite)
- **Port 143** : IMAP standard (STARTTLS disponible)
- **Port 993** : IMAPS (TLS implicite)

#### Analyse Wireshark

**Configuration de capture :**
```bash
# Capture sur l'interface réseau du client
# Filtres : tcp.port == 587 or tcp.port == 993
```

**Résultats attendus :**

**Pour l'envoi (SMTP) :**
- **Port utilisé** : 587
- **Type TLS** : Explicite (STARTTLS)
- **Séquence** : Connexion claire → EHLO → STARTTLS → Négociation TLS → Authentication

**Pour la réception (IMAP) :**
- **Port utilisé** : 993
- **Type TLS** : Implicite
- **Séquence** : Connexion TLS directe → Authentication

### 2.2. Authentification du domaine

#### 2.2.1. Alignement des records MX-PTR-A

**Configuration PTR :**
```bash
# Contact M. Van den Schrieck avec :
# - IP : 54.36.181.95
# - PTR souhaité : mail.l2-2.ephec-ti.be
# - Nom actuel : vps-xxx.vps.ovh.net
```

**Vérification :**
```bash
dig -x 54.36.181.95
nslookup 54.36.181.95
```

**Résultat MXToolbox attendu :**
- MX Record pointe vers mail.l2-2.ephec-ti.be
- A Record résout vers 54.36.181.95
- PTR Record inverse vers mail.l2-2.ephec-ti.be

#### 2.2.2. SPF

**Configuration DNS :**
```bash
# Record TXT ajouté
ephec-ti.be.    IN TXT    "v=spf1 mx -all"
```

**Vérification :**
```bash
dig TXT ephec-ti.be
nslookup -type=TXT ephec-ti.be
```

**Résultat MXToolbox :**
- SPF Record trouvé
- Syntaxe correcte
- Politique stricte (-all)

**Test d'envoi externe :**
- Email envoyé vers Gmail/Yahoo
- Headers reçus montrent : `Received-SPF: pass`

#### 2.2.3. DKIM

**Configuration :**
```bash
# Génération des clés
docker exec -it mailserver setup config dkim

# Vérification du fichier généré
cat config/dkim/mail.txt
```

**Ajout du record DNS :**
```bash
# Contenu du fichier mail.txt à ajouter en tant que record TXT
# Exemple :
mail._domainkey.ephec-ti.be. IN TXT "v=DKIM1; h=sha256; k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA..."
```

**Redémarrage :**
```bash
docker compose down
docker compose up -d
```

**Validation en-tête email :**
```
DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/simple; d=ephec-ti.be;
    s=mail; h=Date:From:To:Subject; bh=xxx; b=yyy
```

**Résultat DKIM Validator :**
- DKIM signature valid
- Public key found in DNS
- Signature verification successful

#### 2.2.4. DMARC

**Configuration DNS :**
```bash
# Record TXT ajouté
_dmarc.ephec-ti.be.    IN TXT    "v=DMARC1; p=quarantine; rua=mailto:postmaster@ephec-ti.be"
```

**Résultat MXToolbox :**
- DMARC Record trouvé
- Politique : quarantine
- Rapports activés vers postmaster

**Score SpamAssassin initial :**
```
Score: 2.5/5.0 (SPAM threshold)
Points perdus:
- Absence de DMARC strict (-0.5)
- IP non réputée (-1.0)
- Contenu suspect possible (-1.0)
```

**Optimisations suggérées :**
- Passer DMARC en politique `p=reject`
- Améliorer la réputation IP par usage régulier
- Optimiser le contenu des emails

### 2.3. Filtrage du spam

#### Activation de SpamAssassin

**Configuration :**
```bash
# Édition mailserver.env
nano mailserver.env
# Ajout de la ligne :
ENABLE_SPAMASSASSIN=1

# Redémarrage
docker compose down
docker compose up -d
```

**Vérification :**
```bash
docker logs mailserver | grep -i spam
```

#### Validation avec email valide

**Test :**
```bash
# Email normal envoyé
Subject: Test normal
Content: Bonjour, ceci est un test de mail normal.
```

**Résultat attendu :**
```
X-Spam-Status: No, score=-0.1 required=5.0
X-Spam-Score: -0.1
```

#### Validation avec email suspect

**Test GTUBE :**
```bash
cat > test_spam.txt << 'EOF'
Subject: Test SPAM

XJS*C4JDBQADN1.NSBN3*2IDNEN*GTUBE-STANDARD-ANTI-UBE-TEST-EMAIL*C.34X
FREE MONEY!!! CLICK HERE NOW!!!
This is a test email to trigger spam filters.
EOF
```

**Résultat attendu :**
```
X-Spam-Status: Yes, score=1000.0 required=5.0
X-Spam-Flag: YES
X-Spam-Level: **************************************************
```

**Action :** Email marqué comme spam et déplacé vers le dossier Junk.

## 3. Serveur mail secondaire (bonus)

### Configuration MX secondaire

**Si implémenté :**
```bash
# Records DNS supplémentaires
ephec-ti.be.    IN MX 10 mail.l2-2.ephec-ti.be.
ephec-ti.be.    IN MX 20 mail2.l2-2.ephec-ti.be.

# Configuration relay dans Postfix
# Synchronisation des utilisateurs
```

**Avantages :**
- Redondance en cas de panne
- Répartition de charge
- Amélioration de la délivrabilité

## Commandes de diagnostic utiles

### Vérification des logs
```bash
# Logs généraux
docker logs -f mailserver

# Logs spécifiques
docker exec -ti mailserver tail -f /var/log/mail/mail.log
```

### Tests de connectivité TLS
```bash
# Test SMTPS
openssl s_client -connect mail.l2-2.ephec-ti.be:465

# Test IMAPS  
openssl s_client -connect mail.l2-2.ephec-ti.be:993
```

### Sauvegarde
```bash
# Configuration
tar -czf mail-backup-$(date +%Y%m%d).tar.gz compose.yaml mailserver.env config/

# Données
docker exec mailserver tar -czf /tmp/maildata-backup.tar.gz /var/mail/
docker cp mailserver:/tmp/maildata-backup.tar.gz ./
```