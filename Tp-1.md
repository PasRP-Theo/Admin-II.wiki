= Docker : Gestion des Containers =

== Auteurs ==
* Théo Mertens
* Barish


== Date de réalisation ==
03/02/2025

== 1. Premier Container ==

=== 1.1. Hello World ===

=== 1.2. Observer un container ===

* **Identifiant** : 5c1dbd498a20
* **Nom** : gifted_chaum
* **État** : Exited
* **Image** : hello-world
* **Commande exécutée** : /hello

=== 1.3. Les images ===

* **Informations observées** :
  * REPOSITORY
  * TAG
  * IMAGE ID
  * CREATED
  * SIZE

* **Lien avec ce que nous avons observé auparavant** :
  * Le REPOSITORY a le même nom que l'IMAGE.

* **Comparaison avec l'interface graphique** :
  * Commande pour supprimer une image : `docker rmi 'nomImage'`

== 2. Utiliser un Container ==

=== 2.1. Interagir avec un Container ===

* **Options de la commande** :
  * `-i` : mode interactif
  * `-t` : tty -> ouvre une console tty

* **Commande unique exécutée dans le container** : `/hello`
* **Processus présents et PIDs** :
  * Processus `bash` avec PID 1
* **Utilisateur connecté** :
  * root
* **Accès Internet** :
  * Oui
  * Résolveur : 1.1.1.1

=== 2.2. Inspecter un Container ===

* **Adresse IP du container** :
  * Commande : `docker inspect 03f29bcb300a | grep -i "IPAddress"`
  * Résultat : `172.17.0.2`

* **Ports ouverts** :
  * Commande : `docker inspect 03f29bcb300a | grep -i "ports"`
  * Résultat : Aucun port ouvert

=== 2.3. Faire tourner un service dans un container ===

* **Observation des ports** :
  * Commande : `docker inspect 8246e3682af4 | grep -i "port"`
  * Résultat :
    * Port 80 du container associé au port 80 de l'hôte
    * Section ExposedPorts confirme que le port 80 est ouvert en TCP
  * Capture d'écran montrant l'association des ports

== 3. Construire des Images ==

=== 3.1. Figer un container ===

* Commande : `docker container commit <nom-du-container> <nom-image>`

=== 3.2. Créer une image à partir d'un Dockerfile ===

* Documentation : [[Dockerfile Reference](https://docs.docker.com/reference/dockerfile/)](https://docs.docker.com/reference/dockerfile/)
* Commande : `docker build -t <nom-image> .`

== 4. Exercices récapitulatifs ==

=== 4.1. Démarrer un serveur Web Apache ===

* **Dockerfile** :
  * Contient l'image Apache configurée
* **Configuration des VirtualHosts** :
  * Ajout de `Listen 8080` dans `httpd.conf`
* **Résultat** :
  * Accès au serveur via `localhost:80` et `localhost:8080`

=== 4.2. Lancer un résolveur Bind dans un container Docker ===

* **Configuration des ports** :
  * Port 53 déjà utilisé, redirection vers `1053`
  * Commande : `docker run -d --name my-bind9 -p 1053:53/udp -p 1053:53/tcp ubuntu/bind9`
* **Analyse Wireshark** :
  * Le container `172.17.0.2` relaie les requêtes vers `8.8.8.8`
  * Capture d'écran montrant la transmission correcte

=== 4.3. Container avec script Python ===

* **Dockerfile** :
  ```dockerfile
  FROM python:latest
  ADD script.py .
  CMD python3 script.py
  ```
* **Script Python** :
  ```python
  from datetime import datetime
  now = datetime.now()
  print(f"Nous sommes le {now.date()} à {now.time()}")
  ```
* **Exécution et résultat** :
  ```sh
  alex@ThinkpadT14:~/Documents/Ephec/AdminII/TP1/4.3$ docker run --name horloge horloge
  Nous sommes le 2025-02-03 à 18:54:14.018834
  ```