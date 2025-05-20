pt8 cmd
Bien sûr ! Voici un récapitulatif complet des commandes que tu as utilisées (ou devrais utiliser) pour ton TP8 Docker Swarm sur tes deux VPS (VPS1 = manager, VPS2 = worker).

Sur VPS1 (Manager)
1. Initialiser le Swarm
bash
Copier
Modifier
docker swarm init --advertise-addr <IP_VPS1>
2. Récupérer le token pour joindre les workers
bash
Copier
Modifier
docker swarm join-token worker
Cette commande affiche la commande complète à copier/coller sur les autres VPS.

3. Créer le service Docker Swarm (image + port)
bash
Copier
Modifier
docker service create --name web -p 8080:80 theoephec/tp8-web:v1
4. Vérifier que le service tourne
bash
Copier
Modifier
docker service ls
docker service ps web
5. Vérifier les nœuds dans le Swarm
bash
Copier
Modifier
docker node ls
6. Tester la réponse du service localement
bash
Copier
Modifier
curl http://localhost:8080
7. Mettre à jour le service (exemple mise à jour image)
bash
Copier
Modifier
docker service update --image theoephec/tp8-web:v2 web
Sur VPS2 (Worker)
1. Joindre le Swarm avec la commande reçue depuis VPS1
bash
Copier
Modifier
docker swarm join --token <TOKEN_WORKER> <IP_VPS1>:2377
2. Vérifier le service ne peut pas être géré (normal)
bash
Copier
Modifier
docker service ps web
# Erreur : commande à faire sur manager seulement
3. Tester l’accès au service via l’IP du manager
bash
Copier
Modifier
curl http://<IP_VPS1>:8080
Commandes utiles supplémentaires
Quitter un swarm (si besoin)

bash
Copier
Modifier
docker swarm leave
# Avec --force sur le manager pour quitter complètement
docker swarm leave --force
Voir les logs d’un service (manager)

bash
Copier
Modifier
docker service logs web
Supprimer un service (manager)

bash
Copier
Modifier
docker service rm web
Si tu veux, je peux te faire un petit script ou un document markdown avec tout ça bien rangé.
Tu souhaites ?








