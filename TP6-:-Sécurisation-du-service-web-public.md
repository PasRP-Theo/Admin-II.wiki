TP6 : Sécurisation du service web public
2. Sécurisation serveur


3. Sécurisation des données
3.1. Isolation de la base de données
Modifications effectuées
Séparation par réseaux Docker :

Le conteneur mariadb (DB) est uniquement rattaché au réseau db_net (IPv4 : 172.21.0.3).

Le conteneur php est connecté aux deux réseaux (dmz et db_net) afin de servir l’application web et d’accéder à la DB.

Le conteneur nginx est uniquement sur le réseau dmz, empêchant tout accès direct à la base de données.

docker-compose.yml (web) :
docker-compose.yml

Procédure de validation
Depuis le conteneur nginx, un ping vers mariadb échoue :

Ping échoué

Depuis le conteneur php, le ping vers mariadb réussit :

Ping réussi

3.2. Configuration d'un utilisateur non privilégié
Modifications effectuées :

Création de l’utilisateur non privilégié via le fichier user.sql :
user.sql

Utilisation du fichier my-resolve.cnf pour désactiver la résolution des noms :
my-resolve.cnf

Montage du volume my-resolve.cnf dans le docker-compose :
Volume my-resolve.cnf

Utilisation d’un fichier .env pour éviter d’afficher les mots de passe en clair.

Procédure de validation :
Vérification des privilèges : l'utilisateur peut exécuter SELECT mais l'opération INSERT est refusée :
Privilèges SELECT vs INSERT

3.3. Backup de la DB
Documentez la procédure de backup de votre base de données.

Si vous avez réalisé le bonus proposé, documentez-le et prouvez son fonctionnement.

Dans notre fichier docker-compose.yml, nous déclarons un volume externe qu'on monte sur /var/lib/mysql, où est stockée la base de données. La directive external: true indique que ce volume est géré en dehors de Docker Compose, ce qui signifie qu'il existe déjà sur l'hôte. Par conséquent, même si nous supprimons et reconstruisons le conteneur, les données contenues dans ce volume seront conservées.

image

3.4. Logs de la DB
Documentez brièvement comment accéder aux logs de la DB.
Faire un docker logs [id du docker mariadb] comme ci dessous :

image

4. Sécurisation des communications avec HTTPS
4.1. HTTPS via un certificat auto-signé
4.1.1. Génération du certificat auto-signé avec OpenSSL
Certificat :

image

{: .question }

Que pense votre navigateur du certificat utilisé ? Pourquoi ? Expliquez la problématique qui est ici mise en évidence.

Le certificat auto-signé n'étant pas validé par une autorité de certification reconnue, le navigateur affiche une alerte indiquant que la connexion n'est pas sécurisée. Cela signifie que le certificat n'est pas digne de confiance et que l'authenticité du site ne peut pas être garantie.

4.1.2. Configuration de Nginx en HTTPS pour le virtualhost www
Documentez la configuration en HTTPS de nginx. Montrez via des screenshots bien choisi qu'elle est fonctionnelle.
La configuration HTTPS le fichier ngninx.conf utilise un certificat et une clé fournis par Let's Encrypt, garantissant ainsi l’authenticité du site. Les directives ssl_certificate et ssl_certificate_key pointent vers ces fichiers, ce qui permet aux navigateurs de reconnaître la validité du certificat. De plus, les serveurs configurés sur le port 80 redirigent automatiquement les requêtes HTTP vers HTTPS, assurant que toutes les connexions se font de manière sécurisée.

image

4.2. Obtention d'un certificat Let's Encrypt pour le site www
Certificat :

image

{: .question}

Examinez les logs dans le fichier /var/log/letsencrypt/letsencrypt.log - Trouvez les trois challenges ACME proposés par let's encrypt, et le token utilisé - Trouvez la configuration nginx temporaire utilisée par certbot pour répondre au challenge - Quelle est l'URL où se trouve le token sur votre serveur nginx? - Voyez-vous le certificat reçu? De combien de parties se compose-t-il? - Où sont stockés les fichiers du certificat et de la clé privée générées par certbot?
On n'a temporairement plus de log car on a redémarrer y a pas longtemps.

Vérifiez votre configuration nginx: qu'est ce qui a changé?
Les clefs ssl on été ajouté et ouvert le port 443.

Vérifiez si votre site web possède à présent un certificat signé par Let's Encrypt et s'il est accepté par votre navigateur
image

Examinez le certificat reçu avec l'outil OpenSSL, et identifiez les champs indiquant la signature du CA.
Dans les les signature Algorithm

image

Vérifiez également le statut HTTPS du second Virtual Host : blog.lx-y.ephec-ti.be. Que se passe-t-il? Comment pouvez-vous corriger ça ?
Avec un certificat ne couvrant que www, blog n'est pas compris dedans, nous ne pouvons donc pas vérifier l’authenticité de blog. Avec un certifcat wildcard pour comprendre à la fois [www.l1-1.ephec-ti.ephec.be](http://www.l1-1.ephec-ti.ephec.be/) et blog.l1-1.ephec-ti.ephec.be.

4.3. Obtention manuelle d'un certificat pour le domaine
Si vous avez réalisé l'obtention d'un certificat wildcard, documentez la procédure et prouvez qu'elle fonctionne sur votre domaine (par ex. via des screenshots).

On peut voir sur le certifcat " * " devant .l1-1.ephec-ti.be ce qui montre bien l'utilisation de wildcard.