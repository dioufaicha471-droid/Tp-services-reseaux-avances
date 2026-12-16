# TP de Synthèse : Déploiement, Sécurisation et Automatisation d'une Infrastructure Réseau Multi-Systèmes (`glsi.lan`)

**École Supérieure Polytechnique (ESP) — UCAD Dakar**  
**Département Génie Informatique | Licence 3 GLSI**  
**Réalisé par :** Aïcha Diouf  

---

## 📋 Table des matières

1. [Architecture Générale, Plan d'Adressage et Versionnement Git](#1-architecture-générale-plan-dadressage-et-versionnement-git)
2. [Service d'Adressage Dynamique DHCPv4 (Kea DHCP)](#2-service-dadressage-dynamique-dhcpv4-kea-dhcp)
3. [Résolution de Noms DNS Interne (BIND9 — Zone `glsi.lan`)](#3-résolution-de-noms-dns-interne-bind9--zone-glsilan)
4. [Durcissement de l'Accès Distant SSH (Authentification par Clé ED25519)](#4-durcissement-de-laccès-distant-ssh-authentification-par-clé-ed25519)
5. [Serveur de Fichiers Samba (SMB3) et Matrice des Droits](#5-serveur-de-fichiers-samba-smb3-et-matrice-des-droits)
6. [Partage Sécurisé Windows (`Direction`) et Montage Permanent Linux](#6-partage-sécurisé-windows-direction-et-montage-permanent-linux)
7. [Preuves de Chiffrement Réseau (`tcpdump`) et Accès Bureau Distant](#7-preuves-de-chiffrement-réseau-tcpdump-et-accès-bureau-distant)

---

## 1. Architecture Générale, Plan d'Adressage et Versionnement Git

Ce travail pratique de synthèse consiste à concevoir, déployer et sécuriser une infrastructure réseau d'entreprise (**SMARTTECH** / domaine `glsi.lan`) articulée autour de trois machines virtuelles interconnectées sur un réseau privé hôte uniquement (`192.168.56.0/24`). Toutes les configurations, spécifications YAML et scripts d'automatisation sont centralisés dans un dépôt Git local (`~/tp-synthese`) protégé contre la fuite d'informations sensibles.

### Plan d'adressage et rôles des hôtes

| Hôte / FQDN | Système d'exploitation | Interface Réseau | Adresse IPv4 | Rôles & Services Principaux |
| :--- | :--- | :--- | :--- | :--- |
| `srv.glsi.lan` *(alias : `fichiers`, `bureau`)* | Ubuntu 26.10 (Server) | `enp0s3` (Host-Only)<br>`enp0s8` (NAT) | `192.168.56.10/24` *(Statique)* | Serveur DHCP (Kea), DNS maître (BIND9), SMB3 (Samba), SSH durci, Bureau distant noVNC |
| `pc-win.glsi.lan` | Windows 11 (Hôte / Client) | Carte Host-Only VirtualBox (`Ethernet 2`) | `192.168.56.1/24` *(Statique)* | Client d'administration (SSH, DNS), Serveur de partage SMB3 sécurisé (`C:\Direction`) |
| `cli-linux.glsi.lan` | Debian GNU/Linux (Client) | `enp0s3` (Host-Only)<br>MAC `08:00:27:c4:53:66` | `192.168.56.50/24` *(Réservation DHCP)* | Client DHCP/DNS, Administration SSH par clé, Montage CIFS permanent (`/mnt/direction`) |

### Vérification des interfaces réseau et initialisation Git

* **Sur `srv` (`192.168.56.10/24`) :**
```bash
aicha-diouf@aicha-diouf-VirtualBox:~/tp-synthese$ ip -br a
lo               UNKNOWN        127.0.0.1/8 ::1/128
enp0s3           UP             192.168.56.10/24 fe80::99cc:5ec4:3ff3:241c/64
enp0s8           UP             10.0.3.15/24 fd17:625c:f037:3:f6a2:1c0e:2bc0:b0aa/64 ...
docker0          DOWN           172.17.0.1/16
```

* **Sur `cli-linux` (`192.168.56.50/24`) :**
```bash
dioufaicha@cli-linux:~$ ip -br a
lo               UNKNOWN        127.0.0.1/8 ::1/128
enp0s3           UP             192.168.56.50/24 fe80::a00:27ff:fec4:5366/64
```

* **Sur `pc-win` (`192.168.56.1/24`) :**
```text
Carte Ethernet Ethernet 2 :
   Suffixe DNS propre à la connexion. . . :
   Adresse IPv6 de liaison locale. . . . .: fe80::5867:14da:7b12:aca4%12
   Adresse IPv4. . . . . . . . . . . . . .: 192.168.56.1
   Masque de sous-réseau. . . . . . . . . : 255.255.255.0
   Passerelle par défaut. . . . . . . . . :
```

* **Initialisation du dépôt Git et protection des secrets (`.gitignore`) :**
```bash
aicha-diouf@aicha-diouf-VirtualBox:~$ cd tp-synthese
aicha-diouf@aicha-diouf-VirtualBox:~/tp-synthese$ git init
Dépôt Git vide initialisé dans /home/aicha-diouf/tp-synthese/.git/
aicha-diouf@aicha-diouf-VirtualBox:~/tp-synthese$ printf '*.pass\n*.secret\n.env\ncredentials*\n*.key\n' > .gitignore
```

---

## 2. Service d'Adressage Dynamique DHCPv4 (Kea DHCP)

Le service **Kea DHCP4** est déployé sur `srv` (`192.168.56.10`) en écoute exclusive sur l'interface hôte uniquement `enp0s3`. Il distribue le sous-réseau `192.168.56.0/24`, annonce le serveur DNS `192.168.56.10` et le domaine de recherche `glsi.lan`, tout en garantissant une réservation d'adresse fixe (`192.168.56.50`) associée à l'adresse MAC de `cli-linux`.

### 2.1 Validation de la syntaxe et démarrage du service Kea

Avant toute mise en service, la configuration `/etc/kea/kea-dhcp4.conf` est auditée avec l'outil natif `kea-dhcp4 -t`, sauvegardée dans `config/kea/`, puis le démon systemd `kea-dhcp4-server` est redémarré.

```bash
aicha-diouf@aicha-diouf-VirtualBox:~/tp-synthese$ sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
... INFO [kea-dhcp4.dhcpsrv] DHCPSRV_CFGMGR_NEW_SUBNET4 a new subnet has been added to configuration: 192.168.56.0/24 with params: t1=900, t2=1800, valid-lifetime=3600
... INFO [kea-dhcp4.dhcpsrv] DHCPSRV_CFGMGR_ADD_IFACE listening on interface enp0s3
... INFO [kea-dhcp4.dhcpsrv] DHCPSRV_LEASE_MGR_BACKENDS_REGISTERED the following lease backend types are available: memfile

aicha-diouf@aicha-diouf-VirtualBox:~/tp-synthese$ sudo systemctl restart kea-dhcp4-server
aicha-diouf@aicha-diouf-VirtualBox:~/tp-synthese$ sudo systemctl status kea-dhcp4-server
● kea-dhcp4-server.service - Kea IPv4 DHCP daemon
     Loaded: loaded (/usr/lib/systemd/system/kea-dhcp4-server.service; enabled; preset: enabled)
     Active: active (running)
```

### 2.2 Vérification du bail et des options DNS sur le client Debian (`cli-linux`)

Sur la machine cliente Debian (`cli-linux`), l'interface `enp0s3` (MAC `08:00:27:c4:53:66`) obtient automatiquement l'adresse IP réservée `192.168.56.50/24` ainsi que les paramètres `IP4.DNS` (`192.168.56.10`) et `IP4.DOMAIN` (`glsi.lan`).

```bash
dioufaicha@debian:~$ ip -4 addr show enp0s3
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    altname enx080027c45366
    inet 192.168.56.50/24 brd 192.168.56.255 scope global dynamic noprefixroute enp0s3
       valid_lft 3246sec preferred_lft 3246sec

dioufaicha@debian:~$ nmcli -f IP4.DNS,IP4.DOMAIN device show enp0s3
IP4.DNS[1]:                             192.168.56.10
IP4.DOMAIN[1]:                          glsi.lan
```

---

## 3. Résolution de Noms DNS Interne (BIND9 — Zone `glsi.lan`)

Le serveur **BIND9** héberge en maître les zones directe (`glsi.lan`) et inverse (`56.168.192.in-addr.arpa`). Il assure la résolution des hôtes principaux (`srv`, `pc-win`, `cli-linux`) ainsi que des alias fonctionnels (`fichiers.glsi.lan` et `bureau.glsi.lan` pointant vers `srv.glsi.lan`).

### 3.1 Déclaration et contenu des fichiers de zones

* **Déclaration dans `/etc/bind/named.conf.local` :**
```text
zone "glsi.lan" {
    type master;
    file "/etc/bind/zones/db.glsi";
};

zone "56.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/zones/db.inv";
};
```

* **Fichier de zone directe (`/etc/bind/zones/db.glsi`) :**
```dns
$TTL 300
@   IN  SOA srv.glsi.lan. admin.glsi.lan. (
            2026121401 ; serial
            3600       ; refresh
            900        ; retry
            604800     ; expire
            300 )      ; negative TTL
@           IN  NS      srv.glsi.lan.
srv         IN  A       192.168.56.10
pc-win      IN  A       192.168.56.1
cli-linux   IN  A       192.168.56.50
fichiers    IN  CNAME   srv.glsi.lan.
bureau      IN  CNAME   srv.glsi.lan.
```

* **Fichier de zone inverse (`/etc/bind/zones/db.inv`) :**
```dns
$TTL 300
@   IN  SOA srv.glsi.lan. admin.glsi.lan. (
            2026121401
            3600
            900
            604800
            300 )
@   IN  NS  srv.glsi.lan.
10  IN  PTR srv.glsi.lan.
1   IN  PTR pc-win.glsi.lan.
50  IN  PTR cli-linux.glsi.lan.
```

### 3.2 Validation syntaxique et tests de résolution depuis Windows

Les outils `named-checkzone` et `named-checkconf` confirment le chargement sans erreur des deux zones (`status OK`). Depuis le poste Windows (`pc-win`), les requêtes `Resolve-DnsName` valident la résolution des enregistrements `A` et `CNAME`.

```bash
aicha-diouf@aicha-diouf-VirtualBox:/etc/bind$ sudo named-checkzone glsi.lan /etc/bind/zones/db.glsi.lan
zone glsi.lan/IN: loaded serial 2026121401
OK
aicha-diouf@aicha-diouf-VirtualBox:/etc/bind$ sudo named-checkzone 56.168.192.in-addr.arpa /etc/bind/zones/db.inv
zone 56.168.192.in-addr.arpa/IN: loaded serial 2026101501
OK
aicha-diouf@aicha-diouf-VirtualBox:/etc/bind$ sudo named-checkconf
aicha-diouf@aicha-diouf-VirtualBox:/etc/bind$ sudo systemctl reload bind9
```

* **Résolution DNS depuis PowerShell (`pc-win`) :**
```powershell
Name       : fichiers.glsi.lan
QueryType  : CNAME
TTL        : 300
Section    : Answer
NameHost   : srv.glsi.lan

Name       : srv.glsi.lan
QueryType  : A
TTL        : 300
Section    : Answer
IP4Address : 192.168.56.10
```

---

## 4. Durcissement de l'Accès Distant SSH (Authentification par Clé ED25519)

Afin d'éliminer tout risque d'attaque par force brute, le démon **OpenSSH** sur `srv` a été durci via un fichier dédié `/etc/ssh/sshd_config.d/10-cle-seulement.conf` : connexion `root` interdite, authentification par mot de passe et clavier-interactif désactivées, et méthode d'authentification restreinte exclusivement aux clés publiques.

### 4.1 Configuration et vérification effective de `sshd`

```bash
aicha-diouf@aicha-diouf-VirtualBox:~$ sudo tee /etc/ssh/sshd_config.d/10-cle-seulement.conf <<'EOF'
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
AuthenticationMethods publickey
EOF

aicha-diouf@aicha-diouf-VirtualBox:~$ sudo sshd -t && sudo systemctl reload ssh
aicha-diouf@aicha-diouf-VirtualBox:~$ sudo sshd -T | grep -iE "passwordauthentication|pubkeyauthentication|authenticationmethods|permitrootlogin"
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
AuthenticationMethods publickey
```

### 4.2 Déploiement des clés ED25519 et tests d'authentification (Linux & Windows)

Des paires de clés cryptographiques **ED25519** ont été générées sur `cli-linux` et `pc-win`, puis déployées sur `srv`. Les tests confirment le succès de la connexion par clé et le rejet systématique (`Permission denied (publickey)`) lorsqu'aucune clé valide n'est présentée ou que l'authentification par clé est désactivée.

* **Sur `cli-linux` (génération, copie et tests) :**
```bash
dioufaicha@debian:~$ ssh-keygen -t ed25519
dioufaicha@debian:~$ ssh-copy-id aicha-diouf@srv.glsi.lan

# Test de connexion par clé réussie
dioufaicha@debian:~$ ssh aicha-diouf@srv.glsi.lan "echo cle OK"
cle OK

# Test de rejet sans clé privée
dioufaicha@debian:~$ mv ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.bak
dioufaicha@debian:~$ SSH_AUTH_SOCK= ssh aicha-diouf@srv.glsi.lan
aicha-diouf@srv.glsi.lan: Permission denied (publickey).
```

* **Sur `pc-win` (validation et preuve de rejet) :**
```powershell
C:\Users\diouf> ssh aicha-diouf@srv.glsi.lan "echo cle OK depuis Windows"
cle OK depuis Windows

PS C:\Users\diouf> ssh -o PubkeyAuthentication=no aicha-diouf@srv.glsi.lan
aicha-diouf@srv.glsi.lan: Permission denied (publickey).
```

---

## 5. Serveur de Fichiers Samba (SMB3) et Matrice des Droits

Le serveur **Samba** sur `srv` est configuré en mode autonome sécurisé : écoute restreinte à l'interface `192.168.56.10/24`, protocole minimal **SMB3** imposé, signature obligatoire (`server signing = mandatory`) et accès anonyme/invité interdit. Les droits d'accès sont pilotés de manière déclarative par le fichier `spec/matrice-droits.yaml`.

### 5.1 Configuration globale sécurisée et spécification YAML

* **Configuration globale (`/etc/samba/smb.conf`) :**
```ini
[global]
   workgroup = GLSI
   server string = SMARTTECH srv
   server role = standalone server
   interfaces = lo 192.168.56.10/24
   bind interfaces only = yes
   server min protocol = SMB3
   client min protocol = SMB3
   server signing = mandatory
   map to guest = never
   restrict anonymous = 2
   include = /etc/samba/glsi-shares.conf
```

* **Spécification déclarative (`spec/matrice-droits.yaml`) :**
```yaml
groupes:
  - glsi
  - direction

utilisateurs:
  bouki: { groupes: [glsi] }
  toto:  { groupes: [glsi] }
  dg:    { groupes: [glsi, direction] }

partages:
  projets:
    chemin: /srv/samba/projets
    acces:
      glsi: rw
  direction:
    chemin: /srv/samba/direction
    chiffrement: required
    acces:
      direction: rw
  homes:
    type: homes
```

* **Vérification de la configuration et blocage des connexions anonymes :**
```bash
aicha-diouf@aicha-diouf-VirtualBox:~/tp-synthese$ sudo testparm -s 2>/dev/null | grep -E "server min protocol|server signing|bind interfaces|map to guest"
        bind interfaces only = Yes
        server min protocol = SMB3
        server signing = required

aicha-diouf@aicha-diouf-VirtualBox:~/tp-synthese$ smbclient -N -L //srv.glsi.lan
Anonymous login successful
tree connect failed: NT_STATUS_ACCESS_DENIED
```

### 5.2 Contrôle d'accès par rôle et vérification du chiffrement AES-128-GCM

Les essais avec `smbclient` démontrent le strict respect de la matrice : l'utilisateur `bouki` (groupe `glsi`) accède au partage `projets` mais se voit refuser l'accès à `direction` (`NT_STATUS_ACCESS_DENIED`), tandis que `dg` (membre de `direction`) y accède. La commande `smbstatus` confirme que la session sur `direction` utilise le protocole `SMB3_11` avec chiffrement **AES-128-GCM**.

```bash
# Accès autorisé pour bouki sur projets
$ smbclient //srv.glsi.lan/projets -U bouki -c "ls"
  .                                   D        0  Tue Dec 15 03:24:57 2026
  ..                                  D        0  Tue Dec 15 03:24:57 2026

# Refus légitime pour bouki sur direction
$ smbclient //srv.glsi.lan/direction -U bouki -c "ls"
tree connect failed: NT_STATUS_ACCESS_DENIED

# Accès autorisé pour dg sur direction
$ smbclient //srv.glsi.lan/direction -U dg -c "ls"
  .                                   D        0  Tue Dec 15 03:24:57 2026
  ..                                  D        0  Tue Dec 15 03:24:57 2026

# Audit de chiffrement avec smbstatus
$ sudo smbstatus
Samba version 4.24.7-Ubuntu-4.24.7+dfsg-1ubuntu1
PID     Username     Group        Machine                                   Protocol Version  Encryption           Signing
----------------------------------------------------------------------------------------------------------------------------------------
21136   dg           dg           192.168.56.50 (ipv4:192.168.56.50:37022)  SMB3_11           -                    AES-128-CMAC

Service      pid     Machine       Connected at                     Encryption   Signing
---------------------------------------------------------------------------------------------
direction    21136   192.168.56.50 mar. déc. 15 12:50:21 2026 GMT   AES-128-GCM  -
```

---

## 6. Partage Sécurisé Windows (`Direction`) et Montage Permanent Linux

Côté Windows (`pc-win`), le dossier `C:\Direction` est partagé sous le nom `Direction` avec des permissions NTFS strictes accordées au groupe local `Direction` (utilisateur `dirsmb`). Le protocole SMBv1 est désactivé et la signature de sécurité est exigée. Sur `cli-linux`, le partage est monté automatiquement et de façon persistante via `/etc/fstab`.

### Audit PowerShell sous Windows (`pc-win`)

```powershell
PS C:\Users\diouf\tp-synthese\windows> Get-SmbShare -Name Direction
Name      ScopeName Path         Description
----      --------- ----         -----------
Direction *         C:\Direction

PS C:\Users\diouf\tp-synthese\windows> Get-SmbServerConfiguration | Select EnableSMB1Protocol, RequireSecuritySignature
EnableSMB1Protocol RequireSecuritySignature
------------------ ------------------------
             False                     True

PS C:\Users\diouf\tp-synthese\windows> icacls C:\Direction
C:\Direction Aicha-DIOUF\Direction:(OI)(CI)(M)
             AUTORITE NT\Système:(OI)(CI)(F)
             BUILTIN\Administrateurs:(OI)(CI)(F)

PS C:\Users\diouf\tp-synthese\windows> Get-LocalGroupMember Direction
ObjectClass Name              PrincipalSource
----------- ----              ---------------
Utilisateur Aicha-DIOUF\dirsmb Local
```

### Montage persistant CIFS sur `cli-linux` (`/etc/fstab`) et interopérabilité

```bash
dioufaicha@cli-linux:~/tp-synthese$ grep direction /etc/fstab
//pc-win.glsi.lan/Direction /mnt/direction cifs credentials=/root/.smb-direction,vers=3.1,_netdev,nofail,x-systemd.automount 0 0
```

* **Validation sous Windows de la création du fichier `test-linux.txt` depuis `cli-linux` :**
```cmd
C:\Direction> dir C:\Direction
16/12/2026  13:29    <DIR>          .
16/12/2026  13:01                 0 test-linux.txt
```

---

## 7. Preuves de Chiffrement Réseau (`tcpdump`) et Accès Bureau Distant

### 7.1 Capture comparative `tcpdump` sur le port 445

Pour démontrer l'efficacité du chiffrement SMB3 exigé sur le partage `direction`, deux captures réseau ont été réalisées avec `tcpdump` sur l'interface `enp0s3` (port TCP 445) lors du transfert d'un fichier contenant une chaîne témoin (`CONTENU_CONFIDENTIEL`). L'analyse avec `strings` confirme que la chaîne est lisible en clair sur un partage non chiffré (`1` occurrence), mais totalement illisible (`0` occurrence) sur le partage `direction` chiffré.

```bash
# 1. Capture sur le partage non chiffré (projets)
$ sudo tcpdump -i enp0s3 -s0 -w ~/preuves/projets-clair.pcap 'port 445'

# 2. Capture sur le partage chiffré (direction)
$ sudo tcpdump -i enp0s3 -s0 -w ~/preuves/direction-chiffre.pcap 'port 445'

# 3. Extraction et comptage de la chaîne témoin
$ strings ~/preuves/projets-clair.pcap | grep -c CONTENU_CONFIDENTIEL
1
$ strings ~/preuves/direction-chiffre.pcap | grep -c CONTENU_CONFIDENTIEL
0
```

### 7.2 Accès au bureau graphique distant via `bureau.glsi.lan`

L'enregistrement CNAME `bureau.glsi.lan` permet d'accéder directement depuis un navigateur web au bureau graphique de la machine Ubuntu via **noVNC** sur le port `6080` :

* **URL d'accès :** `http://bureau.glsi.lan:6080/vnc.html`