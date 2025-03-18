TP3 : Sécurisation des VPS
Noms des auteurs :

Hoedenaeken Nicolas
Hausman Pierre-Alexandre
Robert Charles

Date de réalisation : 17/02/2025

1. Mise en oeuvre de la procédure de sécurisation proposée par OVH
Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.

Indiquez également soigneusement, pour chaque point, comment vous avez validé son implémentation.

 Mettre à jour le système d'exploitation -> sudo apt update && sudo apt -y upgrade
 Modifier le port d'écoute SSH par défaut. -> fichier /etc/ssh/sshd_conf modifier le Port (par défaut 22)
 Créer un utilisateur avec des droits restreints -> sudo adduser <newuser>
 Désactiver l'accès SSH de l'utilisateur root -> /etc/ssh/sshd_config PermitRootLogin no
 Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre) -> sudo apt install ufw, sudo ufw allow <ssh_port>, sudo ufw enable, sudo ufw status pour confirmer
 Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH. Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre) -> éditer les règles du jail sshd avec elle préconniser dans le tuto OVH:
[sshd]
enabled = true
port = <ssh_port>
filter = sshd
maxretry = 3
findtime = 5m
bantime  = 30
puis sudo touch /var/log/auth.log

2. Mise en place de l'authentification SSH par clé
génération d'une clé ssh ssh-keygen
Copie de la clé sur le VPS ssh-copy-id <host>@<ip> ou si ça ne marche pas copier le contenue de id_ed25519.pub/id_rsa.pub dans ~/.ssh/authorized_keys
Desactiver l'authentification par mot de passe -> sudo nano /etc/ssh/sshd_config.d/50-cloud-init.conf
3. Ajout d'un utilisateur externe
a mettre dans un fichier .sh, puis sh file.sh <newuser>
#!/bin/bash

# Check if an argument is provided
if [ -z "$1" ]; then
    echo "Usage: $0 <username>"
    exit 1
fi

# Use the first argument as the username
name=$1

# Add user
sudo adduser --gecos "" $name

# Add user to the docker group
sudo usermod -aG docker $name

# Setup SSH directory securely
sudo -u $name mkdir -p /home/$name/.ssh
sudo -u $name touch /home/$name/.ssh/authorized_keys

# Expire password to force change on first login (optional)
sudo passwd -e $name

echo "User $name has been created and configured."

Attention de ne pas oublier de mettre la clé publique dans le fichier authorized_keys
4. Prise en main du VPS
Indiquez sur quel VPS un site web a été déployé.