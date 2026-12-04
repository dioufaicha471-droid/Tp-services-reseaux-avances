# Rapport de TP : Mise en place du protocole SSH

*DGI-ESP / UCAD · Licence 3 GLSI A · Services Réseaux Avancés · Enseignant : Dr. GUEYE*

Réalisé par Ndeye Anta Faye et Aicha Diouf

## I. SSH

## 1. Introduction

SSH (Secure Shell) est un protocole qui permet d'ouvrir une session à distance sur une machine, de transférer des fichiers et de faire passer d'autres protocoles dans un canal chiffré. Il utilise par défaut le port TCP 22. Ce TP comporte quatre étapes : installer un serveur SSH, s'y connecter depuis un client, configurer l'authentification par clés et créer des tunnels SSH.

## 2. Environnement de travail

- Serveur : machine virtuelle Ubuntu 26.10 sous VirtualBox (nom d’hôte aicha-diouf-VirtualBox), adresse 10.163.36.228.

- Client : PC Windows (adresse 10.163.36.133), qui utilise le client OpenSSH intégré à PowerShell.

Les deux machines sont sur le même réseau local. Un ping dans chaque sens confirme qu’elles communiquent.

![Ping de la machine virtuelle vers le poste Windows (10.163.36.133)](images/image1.png)

*Figure 1 : Ping de la machine virtuelle vers le poste Windows (10.163.36.133)*

![Ping du poste Windows vers la machine virtuelle (4 paquets reçus, 0 % de perte)](images/image2.jpg)

*Figure 2 : Ping du poste Windows vers la machine virtuelle (4 paquets reçus, 0 % de perte)*

## 3. Étape 1 : Installation du serveur SSH

Sur la machine virtuelle, nous avons installé le paquet openssh-server (déjà présent dans sa dernière version), puis activé le service au démarrage et vérifié son état.

```bash
sudo apt update
sudo apt install openssh-server
sudo systemctl enable ssh
sudo systemctl start ssh
sudo systemctl status ssh
sudo ss -tlnp | grep :22
```

Le service est « enabled » et « active (running) ». La commande ss montre que sshd écoute sur le port 22 en IPv4 (0.0.0.0:22) et en IPv6 (\[::\]:22) : le serveur est opérationnel.

![Installation, état du service ssh et port 22 en écoute](images/image3.png)

*Figure 3 : Installation, état du service ssh et port 22 en écoute*

## 4. Étape 2 : Connexion SSH depuis le client

Depuis PowerShell sur le poste Windows, nous avons d’abord testé l’accès au port 22 avec Test-NetConnection (TcpTestSucceeded : True), puis ouvert une session avec la syntaxe ssh utilisateur@adresse_ip.

```bash
Test-NetConnection 10.163.36.228 -Port 22
ssh aicha-diouf@10.163.36.228
```

À la première connexion, le client indique que l’authenticité de l’hôte ne peut pas être établie car sa clé ED25519 est inconnue. Après confirmation par « yes », l’empreinte est enregistrée dans le fichier known_hosts : lors des connexions suivantes, le client la comparera à celle reçue pour détecter une usurpation du serveur. Le premier mot de passe saisi a été refusé (Permission denied), le second a été accepté et la session s’est ouverte.

![Test du port 22 et première connexion SSH depuis Windows](images/image4.jpg)

*Figure 4 : Test du port 22 et première connexion SSH depuis Windows*

## 5. Étape 3 : Configuration des clés SSH

L’authentification par clés remplace le mot de passe par une paire de clés : la clé privée reste secrète sur la machine de l’utilisateur, la clé publique est copiée sur la machine à laquelle on veut se connecter.

### 5.1 Génération de la paire de clés

Sur le poste Windows, nous avons généré une paire de clés ED25519, en acceptant l’emplacement par défaut. Les fichiers id_ed25519 (clé privée, à ne jamais partager) et id_ed25519.pub (clé publique) sont créés dans le dossier .ssh.

```bash
ssh-keygen -t ed25519
```

![Génération de la paire de clés ED25519 sur Windows](images/image5.jpg)

*Figure 5 : Génération de la paire de clés ED25519 sur Windows*

### 5.2 Copie de la clé publique avec scp

La commande scp copie un fichier à travers SSH. Ici, elle récupère le fichier id_ed25519.pub depuis le dossier .ssh de la machine virtuelle ; le fichier est bien présent sur le poste Windows (116 octets).

```bash
scp aicha-diouf@10.163.36.228:/home/aicha-diouf/.ssh/id_ed25519.pub .
```

![Transfert d’une clé publique avec scp et vérification avec dir](images/image6.jpg)

*Figure 6 : Transfert d’une clé publique avec scp et vérification avec dir*

### 5.3 Autorisation de la clé sur le serveur

Pour que le serveur accepte une clé, son contenu doit être ajouté au fichier ~/.ssh/authorized_keys du compte visé. Sur la machine virtuelle, nous avons listé le dossier .ssh puis ajouté la clé publique à ce fichier.

```bash
ls
cat ~/id_ed25519.pub >> ~/.ssh/authorized_keys
```

![Ajout de la clé publique au fichier authorized_keys](images/image7.png)

*Figure 7 : Ajout de la clé publique au fichier authorized_keys*

### 5.4 Test de la connexion par clé

De retour sur le poste Windows, la commande ssh ouvre la session directement, sans demande de mot de passe. L’affichage du fichier authorized_keys sur le serveur montre la clé du client (fayen@DESKTOP-GIHEQUD) parmi les clés autorisées.

```bash
ssh aicha-diouf@10.163.36.228
cat ~/.ssh/authorized_keys
```

![Connexion sans mot de passe et contenu de authorized_keys](images/image8.jpg)

*Figure 8 : Connexion sans mot de passe et contenu de authorized_keys*

## 6. Étape 4 : Tunnels SSH

Un tunnel SSH fait passer le trafic d’un autre protocole (HTTP, MySQL…) à l’intérieur d’une connexion SSH chiffrée. Nous utilisons la redirection de port locale :

```bash
ssh -L port_local:hôte_distant:port_distant utilisateur@serveur
```

### 6.1 Tunnel vers le serveur web (Apache)

Le serveur web Apache écoute sur le port 80 de la machine virtuelle. Le tunnel redirige le port 1024 du client vers ce port 80 :

```bash
ssh -L 1024:127.0.0.1:80 aicha-diouf@10.163.36.228
```

Tant que la session SSH reste ouverte, l’adresse http://localhost:1024 affiche dans le navigateur la page par défaut d’Apache2 du serveur distant (« It works! »).

![Page Apache2 du serveur affichée à travers le tunnel (http://localhost:1024)](images/image9.jpg)

*Figure 9 : Page Apache2 du serveur affichée à travers le tunnel (http://localhost:1024)*

### 6.2 Tunnel vers la base de données

De la même façon, le port local 3307 est redirigé vers le port 3306 du serveur, où écoute la base de données. Le port 3307 est choisi car le 3306 peut déjà être occupé en local.

```bash
ssh -L 3307:127.0.0.1:3306 aicha-diouf@10.163.36.228
```

Sur le client Windows, Test-NetConnection 127.0.0.1 -Port 3307 renvoie TcpTestSucceeded : True : le port local est bien ouvert et relié au serveur par le tunnel.

![Tunnel vers le port 3306 du serveur et test du port local 3307](images/image10.jpg)

*Figure 10 : Tunnel vers le port 3306 du serveur et test du port local 3307*

## 7. Remarques de sécurité

- Une clé privée ne doit jamais être partagée ; seule la clé publique circule.

- Protéger la clé privée par une phrase secrète est recommandé en pratique.

- Une fois l’authentification par clé validée, on peut désactiver les mots de passe dans /etc/ssh/sshd_config (PasswordAuthentication no).

## 8. Conclusion

Ce TP nous a permis d’installer et de vérifier un serveur OpenSSH, de nous y connecter depuis un client Windows, de mettre en place l’authentification par clé publique et d’utiliser des tunnels SSH pour atteindre un serveur web et une base de données à travers un canal chiffré.

---

# Rapport de TP : Mise en place du protocole RDP/VNC/NoVNC

*DGI-ESP / UCAD · Licence 3 GLSI A · Services Réseaux Avancés · Enseignant : Dr. GUEYE*

Réalisé par Aïcha Diouf

## I. RDP

### Partie 1 : Activer le Bureau a Distance sur le Serveur Windows

1. Vérification de la Version de Windows :

   ![Capture 11](images/image11.png)

2. Activer le Bureau à Distance :

   ![Capture 12](images/image12.png)

   ![Capture 13](images/image13.png)

3. Configurer l'Accès des Utilisateurs :

   ![Capture 14](images/image14.png)

4. Vérifier les Paramètres du Pare-feu :

   ![Capture 15](images/image15.png)

### Partie 2 : Connexion au Serveur RDP depuis un Client Windows

1. Ouvrir l’Outil de Connexion Bureau à Distance :

   ![Capture 16](images/image16.jpeg)

   ![Capture 17](images/image17.jpeg)

2. Saisir les Informations de Connexion :

   ![Capture 18](images/image18.jpeg)

   ![Capture 19](images/image19.jpeg)

   ![Capture 20](images/image20.jpeg)

3. Gérer les Options de Connexion :

   ![Capture 21](images/image21.jpeg)

   ![Capture 22](images/image22.jpeg)

4. Prendre le Contrôle à Distance :

   ![Capture 23](images/image23.jpeg)

   ![Capture 24](images/image24.jpeg)

   ![Capture 25](images/image25.jpeg)

   ![Capture 26](images/image26.jpeg)

### Partie 3 : Connexion au Serveur RDP depuis un Client Linux

1. Installer un Client RDP (Remmina) :

   ![Capture 27](images/image27.png)

2. Lancer Remmina et Configurer la Connexion :

   ![Capture 28](images/image28.png)

3. Tester la Connexion :

   ![Capture 29](images/image29.png)

   ![Capture 30](images/image30.png)

### Partie 4 : Activation du service RDP sous virtualbox pour accès à une machine

![Capture 31](images/image31.png)

L’adresse IP de la machine physique c’est 192.168.1.169. On se connecte avec sur la machine cliente RDP pour accéder à la VM Ubuntu.

![Capture 32](images/image32.png)

![Capture 33](images/image33.png)

![Capture 34](images/image34.png)

![Capture 35](images/image35.png)

![Capture 36](images/image36.png)

## II. VNC

### Partie 1 : Installation et Configuration du Serveur VNC

1. Mise à jour de la machine : avec la commande **sudo apt update && sudo apt upgrade -y.**

2. Installation du Serveur VNC :

   ![Capture 37](images/image37.png)

3. Configuration de l’Environnement de Bureau :

   ![Capture 38](images/image38.png)

4. Initialisation du Serveur VNC :

   ![Capture 39](images/image39.png)

   ![Capture 40](images/image40.png)

5. Arrêter le Serveur pour Configuration Avancée :

   ![Capture 41](images/image41.png)

6. Personnaliser le Fichier de Configuration :

   ![Capture 42](images/image42.png)

   ![Capture 43](images/image43.png)

7. Relancer le Serveur VNC :

   ![Capture 44](images/image44.png)

   ![Capture 45](images/image45.png)

   ![Capture 46](images/image46.png)

### Partie 2 : Connexion depuis une Machine Cliente

1. Installation du Client VNC sur la Machine Cliente :

   ![Capture 47](images/image47.png)

2. Connexion au Serveur VNC :

   ![Capture 48](images/image48.png)

   ![Capture 49](images/image49.png)

3. Test de la Connexion :

   ![Capture 50](images/image50.png)

   ![Capture 51](images/image51.png)

### Partie 3 : Sécurisation de la Connexion VNC avec un Tunnel SSH

1. Configuration du Tunnel SSH :

   ![Capture 52](images/image52.png)

2. Connexion au Serveur VNC via le Tunnel :

   ![Capture 53](images/image53.png)

   ![Capture 54](images/image54.png)

   ![Capture 55](images/image55.png)

3. Vérification du Chiffrement :

   ![Capture 56](images/image56.png)

## III. NoVNC

### Étape 1 : Installation du Serveur VNC et de noVNC

1. Mise à jour du système

Pour faire la mise à jour on fait : **sudo apt update && sudo apt upgrade -y**

2. Installation du Serveur VNC

   ![Capture 57](images/image57.png)

3. Installation de noVNC

   ![Capture 58](images/image58.png)

   ![Capture 59](images/image59.png)

   ![Capture 60](images/image60.png)

4. Installation de Websockify

   ![Capture 61](images/image61.png)

### Étape 2 : Configuration du Serveur VNC

1. Lancer une session VNC

   ![Capture 62](images/image62.png)

2. Configurer le fichier xstartup

   ![Capture 63](images/image63.png)

3. Redémarrer la session VNC

   ![Capture 64](images/image64.png)

### Étape 3 : Lancer noVNC et Configurer le Service Web

1. Lancer Websockify pour le Tunneling

   ![Capture 65](images/image65.png)

2. Accéder à noVNC via le Navigateur

   ![Capture 66](images/image66.png)

### Étape 5 : Sécuriser la Connexion avec un Tunnel SSH (Optionnel)

Pour sécuriser la connexion, créez un tunnel SSH entre le client et le serveur.

1. Sur la machine cliente, exécutez la commande suivante :

   ![Capture 67](images/image67.png)

2. Accédez à noVNC via un navigateur en utilisant l’adresse suivante :

   ![Capture 68](images/image68.png)

### Étape 6 : Tests et Vérification

1. Connexion VNC : Connectez-vous au serveur noVNC à partir d'un navigateur et testez les fonctionnalités.

   ![Capture 69](images/image69.png)

   ![Capture 70](images/image70.png)

2. Stabilité du Service : Redémarrez la machine pour vérifier si les services VNC et noVNC démarrent automatiquement.

   ![Capture 71](images/image71.png)

La commande systemctl status vnc novnc indique que les unités vnc.service et novnc.service sont introuvables. VNC et noVNC, lancés manuellement, ne sont donc pas configurés pour démarrer automatiquement après un redémarrage.

3. Questions de Réflexion :

- **Quelle est l’utilité de Websockify dans l’architecture de noVNC ?**

Avant la création de services systemd, la commande systemctl status vnc novnc indique que les unités vnc.service et novnc.service sont introuvables. VNC et noVNC, lancés manuellement, ne sont donc pas configurés pour démarrer automatiquement après un redémarrage

- **Quelles sont les différences entre noVNC et les autres clients VNC standards ?**

- NoVNC fonctionne dans un navigateur web alors que le client VNC standard est une application à installer

- NoVNC passe par Websockify alors que le client VNC standard se connecte directement au serveur VNC

- **Quels sont les avantages et inconvénients de l’utilisation de noVNC par rapport à une application VNC native ?**

**Avantages :**

- Aucun client VNC à installer ;

- Fonctionne sur Windows, Linux, macOS et même sur téléphone ;

- Accès facile, avec une simple adresse web.

**Inconvénients :**

- Souvent moins rapide et moins fluide ;

- Certains raccourcis clavier sont interceptés par le navigateur ;

- Nécessite un composant en plus, Websockify ;

---

# Rapport de TP : DHCP

*DGI-ESP / UCAD · Licence 3 GLSI A · Services Réseaux Avancés · Enseignant : Dr. GUEYE*

Réalisé par Aicha Diouf

## IV. DHCP

### Etape 1 : Création et configuration réseau des trois machines virtuelles

#### 1. Architecture de la plateforme de test

Pour l’environnement réseaux on dispose de 3 machines VM :

- Machine 1 (Serveur DHCP) : Système Ubuntu Server hébergeant le service **ISC Kea DHCPv4** ainsi que le SGBD **MariaDB**.

- Machine 2 (Client 1) : Poste client (Debian) configuré en adressage dynamique automatique

- Machine 3 (Client 2) : Second poste (Windows) client configuré en adressage dynamique automatique.

#### 2. Configuration du réseau privé (Host-Only / Réseau interne)

Mettre les 3 machines dans un même réseau : réseau host-only

Machine 1 :

![Capture 72](images/image72.png)

Machine 2 :

![Capture 73](images/image73.png)

Machine 3 :

![Capture 74](images/image74.png)

#### 3. Donner une IP fixe au serveur Ubuntu

![Capture 75](images/image75.png)

![Capture 76](images/image76.png)

### Etape 2 : Configurer le serveur DHCP afin qu'il puisse fournir les éléments TCP/IP aux 2 autres machines

1. Installation des paquets Kea DHCP

   ![Capture 77](images/image77.png)

2. Paramétrage de l’étendue DHCP et des options TCP/IP

Ouvrir le fichier /etc/kea/kea-dhcp4.conf pour la configuration

![Capture 78](images/image78.png)

![Capture 79](images/image79.png)

3. Validation syntaxique et démarrage du service

   ![Capture 80](images/image80.png)

4. Vérification de l’attribution des paramètres TCP/IP sur les 2 clients

Client 1 (Debian)

![Capture 81](images/image81.png)

Client 2 (Windows)

![Capture 82](images/image82.png)

### Etape 3 : Configurer la base de données afin qu'elle stock l'adresse IP, adresse MAC et bail.

1. Installation de MariaDB et création de la base et de l’utilisateur Kea

   ![Capture 83](images/image83.png)

   ![Capture 84](images/image84.png)

2. Importation du schéma SQL de Kea dans MariaDB

   ![Capture 85](images/image85.png)

   ![Capture 86](images/image86.png)

   ![Capture 87](images/image87.png)

   ![Capture 88](images/image88.png)

   ![Capture 89](images/image89.png)

3. Liaison avec Kea et vérification de l’enregistrement des baux (IP, MAC et durée)
