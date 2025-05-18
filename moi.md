### 1. Préparation de l'environnement

#### 1.1. Organisation du VPS

On crée d'abord un utilisateur et une structure propre :

```bash
# Créer un utilisateur dédié
sudo adduser dnsadmin
# Ajouter cet utilisateur au groupe docker
sudo usermod -aG docker dnsadmin

# Créer la structure de répertoires
sudo mkdir -p /srv/dns/{config,zones,backups}
sudo chown -R dnsadmin:dnsadmin /srv/dns

# Se connecter avec l'utilisateur
su - dnsadmin
```

#### 1.2. Préparation des fichiers de configuration

Créer le fichier `named.conf` :

```bash
mkdir -p /srv/dns/config /srv/dns/zones

cat > /srv/dns/config/named.conf << 'EOF'
options {
  directory "/var/cache/bind";
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "l2-2.ephec-ti.be." {
  type master;
  file "/etc/bind/l2-2.zone";
  allow-transfer { none; };
};
EOF
```

Et le fichier de zone :

```bash
cat > /srv/dns/zones/l2-2.zone << 'EOF'
$TTL 86400
@       IN      SOA     ns.l2-2.ephec-ti.be. admin.l2-2.ephec-ti.be. (
                        2024050401
                        43200
                        3600
                        1209600
                        86400 )
@       IN      NS      ns.l2-2.ephec-ti.be.
ns      IN      A       54.36.183.49
@       IN      A       54.36.183.49
www     IN      A       54.36.183.49
EOF
```

#### 1.3. Installer les dépendances et se connecter à Docker Hub

```bash
# Installer dig
sudo apt update
sudo apt install dnsutils -y

# Se connecter à Docker Hub pour éviter les limitations
docker login
```

#### 1.4. Test du container avec image officielle

```bash
docker run -d \
    --name=dns-test \
    -p 53:53/udp \
    -p 53:53/tcp \
    internetsystemsconsortium/bind9:9.18

# Tester une requête DNS
 dig @localhost www.google.com
```

#### 1.5. Construction du serveur DNS personnalisé

Créer un Dockerfile :

```bash
cat > /srv/dns/Dockerfile << 'EOF'
FROM internetsystemsconsortium/bind9:9.18
COPY config/named.conf /etc/bind/named.conf
COPY zones/l2-2.zone /etc/bind/l2-2.zone
RUN chown -R bind:bind /etc/bind/
CMD ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]
EOF
```

Build et run :

```bash
cd /srv/dns
docker build -t dns-auth .
docker run -d \
    --name=dns-auth \
    -p 53:53/udp \
    -p 53:53/tcp \
    dns-auth
```

#### 1.6. Validation

```bash
dig @localhost www.google.com # Doit échouer
dig @localhost www.l2-2.ephec-ti.be # Doit répondre
```

#### 1.7. Délégation

Envoyer à votre prof :

```
l2-2    IN    NS    ns.l2-2.ephec-ti.be.
ns.l2-2 IN    A     54.36.183.49
```

---

### 2. Sécurisation avec DNSSEC

#### 2.1. Activer DNSSEC

Remplacez le fichier `named.conf` :

```bash
cat > /srv/dns/config/named.conf << 'EOF'
options {
  directory "/var/cache/bind";
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "l2-2.ephec-ti.be." {
  type master;
  file "/etc/bind/l2-2.zone";
  allow-transfer { none; };
  inline-signing yes;
  dnssec-policy default;
};
EOF
```

#### 2.2. Redémarrer le serveur

```bash
cd /srv/dns
docker build -t dns-auth-dnssec .
docker stop dns-auth
docker rm dns-auth
docker run -d \
    --name=dns-auth-dnssec \
    -p 53:53/udp \
    -p 53:53/tcp \
    -v /srv/dns/zones:/var/cache/bind/zones \
    dns-auth-dnssec
```

#### 2.3. Extraire le DS record

```bash
docker exec -it dns-auth-dnssec bash
cd /var/cache/bind/zones
ls -la K*
dnssec-dsfromkey Kl2-2.ephec-ti.be*.key
```

Envoyez l'enregistrement DS à votre professeur.

---

### 3. Validation

Utilisez :

* [https://zonemaster.net/](https://zonemaster.net)
* [https://dnsviz.net/](https://dnsviz.net)
* [https://dnssec-analyzer.verisignlabs.com/](https://dnssec-analyzer.verisignlabs.com)

Ou en ligne de commande :

```bash
dig @localhost www.l2-2.ephec-ti.be +dnssec
dig @localhost l2-2.ephec-ti.be DNSKEY
delv www.l2-2.ephec-ti.be
```


#5 
# Guide complet d'installation du serveur web WoodyToys

Ce guide vous présente toutes les commandes nécessaires pour configurer un serveur web avec nginx, PHP et MariaDB pour WoodyToys.

## 1. Préparation de l'environnement

### 1.1 Création de la structure de répertoires

```bash
# Connectez-vous à votre VPS
ssh votre_utilisateur@votre_ip_vps

# Créez une structure de répertoires pour le projet web
mkdir -p ~/woodytoys/web
cd ~/woodytoys/web

# Créez les sous-répertoires nécessaires
mkdir -p html/www html/blog config php
mkdir -p db
```

### 1.2 Initialisation du dépôt Git (optionnel mais recommandé)

```bash
cd ~/woodytoys
git init
echo "# WoodyToys Infrastructure" > README.md
git add README.md
git commit -m "Initial commit"

# Créez un fichier .gitignore
echo "*.env" > .gitignore
git add .gitignore
git commit -m "Add gitignore file"

# Liez le dépôt à votre GitHub (remplacez l'URL par celle de votre dépôt)
git remote add origin https://github.com/votre-username/woodytoys.git
git push -u origin master
```

## 2. Configuration du serveur web nginx

### 2.1 Création des fichiers HTML de base

```bash
# Créez un fichier index pour www
cat > ~/woodytoys/web/html/www/index.html << 'EOL'
<!DOCTYPE html>
<html>
<head>
    <title>WoodyToys - Accueil</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; line-height: 1.6; }
        h1 { color: #4b7bec; }
    </style>
</head>
<body>
    <h1>Bienvenue sur le site de WoodyToys</h1>
    <p>Nous sommes le groupe [votre-numéro-de-groupe].</p>
    <p>WoodyToys est spécialisé dans la fabrication de jouets en bois de qualité.</p>
    <p><a href="products.php">Consulter notre catalogue</a></p>
</body>
</html>
EOL

# Créez un fichier index pour blog
cat > ~/woodytoys/web/html/blog/index.html << 'EOL'
<!DOCTYPE html>
<html>
<head>
    <title>WoodyToys - Blog</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; line-height: 1.6; }
        h1 { color: #4b7bec; }
    </style>
</head>
<body>
    <h1>Blog WoodyToys</h1>
    <p>Bienvenue sur notre blog. Ici vous trouverez les dernières nouvelles de WoodyToys.</p>
    <article>
        <h2>Nouveaux produits pour l'été</h2>
        <p>Publié le 18 mai 2025</p>
        <p>Nous sommes heureux de vous annoncer l'arrivée de notre nouvelle gamme de jouets d'été...</p>
    </article>
</body>
</html>
EOL
```

### 2.2 Configuration de nginx

```bash
# Créez le fichier de configuration nginx
cat > ~/woodytoys/web/config/nginx.conf << 'EOL'
events {
    worker_connections 1024;
}

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    # Format de log personnalisé
    log_format log_per_virtualhost '[$host] $remote_addr [$time_local] $status '
               '"$request" $body_bytes_sent';

    # Configuration des logs
    access_log /dev/stdout log_per_virtualhost;
    error_log /dev/stderr;

    # Virtual Host pour www
    server {
        listen 80;
        server_name www.lx-y.ephec-ti.be;
        index index.html;
        root /var/www/html/www/;
        
        location ~* \.php$ {
            fastcgi_pass php:9000;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }
    }

    # Virtual Host pour blog
    server {
        listen 80;
        server_name blog.lx-y.ephec-ti.be;
        index index.html;
        root /var/www/html/blog/;
    }
}
EOL

# N'oubliez pas de remplacer "lx-y" par votre identifiant de groupe
sed -i 's/lx-y/votre-identifiant-groupe/g' ~/woodytoys/web/config/nginx.conf
```

### 2.3 Création du Dockerfile pour nginx

```bash
cat > ~/woodytoys/web/Dockerfile.nginx << 'EOL'
FROM nginx:latest

COPY config/nginx.conf /etc/nginx/nginx.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
EOL
```

## 3. Configuration de PHP

### 3.1 Création du script PHP pour afficher les produits

```bash
cat > ~/woodytoys/web/html/www/products.php << 'EOL'
<html>
<style>
   table,
   th,
  td {
     padding: 10px;
     border: 1px solid black;
     border-collapse: collapse;
  }
</style>

<head>
<title>Catalogue WoodyToys</title>
</head>

<body>
<h1>Catalogue WoodyToys</h1>

<?php
$dbname = 'woodytoys';
$dbuser = 'root';
$dbpass = 'mypass';
$dbhost = 'mariadb';
$connect = mysqli_connect($dbhost, $dbuser, $dbpass) or die("Unable to connect to '$dbhost'");
mysqli_select_db($connect,$dbname) or die("Could not open the database '$dbname'");
$result = mysqli_query($connect,"SELECT id, product_name, product_price FROM products");
?>

<table>
<tr>
 <th>Numéro de produit</th>
 <th>Descriptif</th>
 <th>Prix</th>
</tr>

<?php
while ($row = mysqli_fetch_array($result)) {
  printf("<tr><th>%s</th> <th>%s</th> <th>%s</th></tr>", $row[0], $row[1],$row[2]);
}
?>

</table>
</body>
</html>
EOL
```

### 3.2 Création du Dockerfile pour PHP

```bash
cat > ~/woodytoys/web/Dockerfile.php << 'EOL'
FROM php:8.3-fpm

RUN docker-php-ext-install mysqli

EXPOSE 9000

CMD ["php-fpm"]
EOL
```

## 4. Configuration de la base de données MariaDB

### 4.1 Création du script SQL d'initialisation

```bash
cat > ~/woodytoys/web/db/init.sql << 'EOL'
CREATE DATABASE IF NOT EXISTS woodytoys;
USE woodytoys;

CREATE TABLE IF NOT EXISTS products (
  id mediumint(8) unsigned NOT NULL auto_increment,
  product_name varchar(255) default NULL,
  product_price varchar(255) default NULL,
  PRIMARY KEY (id)
) AUTO_INCREMENT=1;

INSERT INTO products (product_name, product_price) VALUES 
  ("Set de 100 cubes multicolores", "50"),
  ("Yoyo", "10"),
  ("Circuit de billes", "75"),
  ("Arc à flèches", "20"),
  ("Maison de poupées", "150");
EOL
```

## 5. Création du fichier Docker Compose

```bash
cat > ~/woodytoys/web/docker-compose.yml << 'EOL'
version: '3'

services:
  nginx:
    build:
      context: .
      dockerfile: Dockerfile.nginx
    ports:
      - "80:80"
    volumes:
      - ./html:/var/www/html
    depends_on:
      - php
    restart: always

  php:
    build:
      context: .
      dockerfile: Dockerfile.php
    volumes:
      - ./html:/var/www/html
    depends_on:
      - mariadb
    restart: always

  mariadb:
    image: mariadb:latest
    environment:
      MYSQL_ROOT_PASSWORD: mypass
      MYSQL_DATABASE: woodytoys
    volumes:
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql
      - mariadb_data:/var/lib/mysql
    restart: always

volumes:
  mariadb_data:
EOL
```

## 6. Construction et démarrage des containers

```bash
cd ~/woodytoys/web

# Construire et démarrer les containers
docker-compose up -d

# Vérifier que tout fonctionne
docker-compose ps
```

## 7. Mise à jour de la zone DNS

Maintenant que votre serveur web est configuré, vous devez mettre à jour votre zone DNS pour pointer vers votre serveur web.

```bash
# Éditez votre fichier de zone DNS
cd ~/woodytoys/dns/zones/
nano lx-y.zone
```

Ajoutez les entrées suivantes à votre fichier de zone (remplacez YOUR_VPS_IP par l'adresse IP de votre VPS) :

```
; Enregistrements A pour les services web
www     IN      A       YOUR_VPS_IP
blog    IN      CNAME   www
```

N'oubliez pas d'incrémenter le numéro de série dans le SOA !

Puis reconstruisez et redémarrez le container DNS :

```bash
cd ~/woodytoys/dns
./update.sh
```

## 8. Tests et validation

### 8.1 Test des sites web

```bash
# Test du DNS
dig @localhost www.lx-y.ephec-ti.be
dig @localhost blog.lx-y.ephec-ti.be

# Test d'accès HTTP (depuis une autre machine)
curl -H "Host: www.lx-y.ephec-ti.be" http://YOUR_VPS_IP
curl -H "Host: blog.lx-y.ephec-ti.be" http://YOUR_VPS_IP
```

### 8.2 Vérification des logs

```bash
# Afficher les logs nginx
docker-compose logs nginx

# Afficher les logs PHP
docker-compose logs php

# Afficher les logs MariaDB
docker-compose logs mariadb
```

### 8.3 Test de la connexion à la base de données

```bash
# Se connecter à la base de données directement
docker-compose exec mariadb mysql -uroot -pmypass -e "USE woodytoys; SELECT * FROM products;"

# Vérifier que la page products.php fonctionne
curl -H "Host: www.lx-y.ephec-ti.be" http://YOUR_VPS_IP/products.php
```

## 9. Dépannage

### 9.1 Si nginx ne démarre pas

```bash
# Vérifier la configuration
docker-compose exec nginx nginx -t

# Redémarrer nginx
docker-compose restart nginx
```

### 9.2 Si la connexion à la base de données échoue

```bash
# Vérifier que MariaDB fonctionne
docker-compose exec mariadb mysqladmin -uroot -pmypass ping

# Vérifier que la base de données a été créée
docker-compose exec mariadb mysql -uroot -pmypass -e "SHOW DATABASES;"

# Si nécessaire, initialiser manuellement la base de données
docker-compose exec mariadb mysql -uroot -pmypass < db/init.sql
```

### 9.3 Si PHP ne fonctionne pas avec nginx

```bash
# Vérifier que PHP-FPM est en cours d'exécution
docker-compose exec php ps aux | grep php-fpm

# Tester directement un script PHP
docker-compose exec php php -r "phpinfo();"
```

N'oubliez pas de remplacer "lx-y" par votre identifiant de groupe et "YOUR_VPS_IP" par l'adresse IP réelle de votre VPS dans toutes les commandes et fichiers.
