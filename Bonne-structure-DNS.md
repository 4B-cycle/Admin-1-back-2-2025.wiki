# Troubleshooting DNS

**Auteur :** B. Eloin  
**Date :** 25 novembre 2025  
**Usage des IAG :** Correction orthographique et amélioration de la formulation

---

## 1. Bug Report

### Description du système

Le système concerné est une infrastructure réseau simulée dans GNS3, composée des éléments suivants :
- Un serveur DHCP
- Un serveur DNS (BIND9)
- Un poste client nommé « direction »
- Un switch assurant la connectivité entre les différents équipements

### Circonstances du bug

Le directeur signale des problèmes de connexion à Internet ainsi que des difficultés d'accès aux services de l'entreprise.

Pour reproduire le bug dans GNS3 :
1. Démarrer GNS3 ainsi que tous les appareils du projet.
2. Lancer le serveur DHCP : se déplacer dans le répertoire `/etc/dhcp` et exécuter la commande `dhcpd` (option `-d` pour afficher les informations en premier plan).
3. Lancer le serveur DNS : se déplacer dans le répertoire `/etc/bind` et exécuter la commande `named` (option `-g` pour afficher les informations en premier plan).
4. Depuis le poste « direction », effectuer un `ping www.google.com` pour simuler un accès à Internet.

### Bug observé

Le ping vers `www.google.com` échoue, alors que le poste dispose bien d'une adresse IP attribuée par le serveur DHCP. Le résultat attendu serait une résolution DNS réussie suivie d'une réponse ICMP du serveur de Google.

![Capture d'écran du ping échoué](https://github.com/user-attachments/assets/71b9b3e4-198c-473b-b4a4-ef7161e25b2a)

---

## 2. Collecte des symptômes

L'approche adoptée consiste à analyser le problème couche par couche, en commençant par la couche réseau, puis la couche transport, et enfin la couche applicative.

### 2.1 Couche réseau — Test de connectivité

**Outil utilisé :** `ping`  
**Machine :** Poste « direction »  
**Paramètres :** `ping 8.8.8.8`  
**Résultat attendu :** Réponses ICMP du serveur DNS public de Google (8.8.8.8).

**Résultat obtenu :**

![Capture d'écran du ping 8.8.8.8](https://github.com/user-attachments/assets/5d112df9-98e6-4e91-bbe0-bcc03a7810ee)

**Analyse :** Le poste « direction » parvient à joindre l'hôte distant 8.8.8.8. La connectivité réseau au niveau IP est donc fonctionnelle.

---

### 2.2 Couche transport — Vérification des services

**Outil utilisé :** `netstat`  
**Machine :** Serveur DHCP  
**Paramètres :** `netstat -nltpu`  
**Résultat attendu :** Le processus `dhcpd` doit écouter sur le port UDP 67.

**Résultat obtenu :**

```
root@dhcp:/etc/dhcp# netstat -nltpu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
udp        0      0 0.0.0.0:67              0.0.0.0:*                           531/dhcpd
```

**Analyse :** Le processus `dhcpd` (PID 531) est actif et écoute sur le port 67 (UDP) sur toutes les interfaces (`0.0.0.0`). Le service DHCP fonctionne correctement.

---

### 2.3 Couche transport — Capture Wireshark

**Outil utilisé :** Wireshark  
**Lien capturé :** Entre le client « direction » et le switch  
**Résultat attendu :** Observer les échanges DHCP (Discover, Offer, Request, Acknowledge) et vérifier l'attribution d'adresse IP.

**Résultat obtenu :**

![Capture Wireshark DHCP](https://github.com/user-attachments/assets/6f459b9c-5470-4ba8-8a20-ea9743143ed6)

**Analyse :** La capture confirme que le client « direction » possède l'adresse IP `192.168.0.12` et que le serveur DNS est configuré avec l'adresse `192.168.0.2`. L'attribution DHCP s'est déroulée correctement.

---

### 2.4 Couche applicative — Résolution DNS

Étant donné que la connectivité IP est fonctionnelle, l'échec du `ping www.google.com` provient probablement d'un problème de résolution de noms.

**Outil utilisé :** `dig`  
**Machine :** Poste « direction »  
**Paramètres :** `dig @192.168.0.2 www.google.com`  
**Résultat attendu :** Un statut `NOERROR` accompagné d'au moins une adresse IP dans la section ANSWER.

**Résultat obtenu :**

![Capture d'écran dig refusé](https://github.com/user-attachments/assets/e118ad95-b6d3-4135-8b65-eb86785fcd60)

Le serveur répond avec le statut `REFUSED` et affiche l'avertissement suivant : *« recursion requested but not available »*.

**Analyse :** Le serveur DNS est joignable et répond aux requêtes. Cependant, il refuse d'effectuer la résolution récursive pour le client. Le problème se situe au niveau de la configuration du service DNS, plus précisément dans les autorisations de récursion.

---

## 3. Identification et description du problème

### Synthèse des indices

Les tests effectués permettent de tirer les conclusions suivantes :
- La connectivité réseau est opérationnelle : le ping vers `8.8.8.8` fonctionne.
- Le serveur DNS est joignable et répond aux requêtes.
- La commande `dig` retourne un statut `REFUSED` avec l'avertissement *« recursion requested but not available »*.

### Hypothèse

Le serveur DNS est configuré pour refuser les requêtes récursives provenant du réseau du client. Il reçoit les requêtes, mais n'est pas autorisé à effectuer la résolution récursive pour ce sous-réseau.

### Lien entre les indices et l'hypothèse

Le message d'erreur obtenu avec `dig` constitue la preuve principale. Si le serveur était éteint ou inaccessible, la commande aurait renvoyé un *« Timeout »*. Ici, le serveur répond explicitement par un refus (`REFUSED`), ce qui indique une restriction au niveau de la configuration.

L'option `allow-recursion` dans le fichier de configuration BIND définit les réseaux autorisés à effectuer des requêtes récursives. Le réseau `192.168.0.0/24` ne figure probablement pas dans cette liste.

### Vérification de l'hypothèse

L'examen du fichier `/etc/bind/named.conf` confirme l'hypothèse : l'option `allow-recursion` est configurée avec le réseau `192.168.1.0/24` au lieu de `192.168.0.0/24`.

![Fichier de configuration erroné](https://github.com/user-attachments/assets/c2f46b89-64b8-4fe4-b8ea-da7256aef04a)

---

## 4. Proposition de solution

### Correction apportée

Modifier le fichier de configuration `/etc/bind/named.conf` en remplaçant le réseau `192.168.1.0/24` par `192.168.0.0/24` dans la directive `allow-recursion` :

```
options {
        directory "/var/cache/bind";
        allow-recursion {
                        192.168.0.0/24;
                        127.0.0.1/32;
        };
        listen-on { any; };
        listen-on-v6 { none; };
        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };
        dnssec-validation no;
};
```

Après modification, redémarrer le service DNS pour appliquer les changements.

### Validation de la résolution

**Test 1 — Ping vers www.google.com**

![Ping réussi](https://github.com/user-attachments/assets/4cf4875e-0188-430e-9349-0ff3758e6a43)

Le ping vers `www.google.com` fonctionne désormais, confirmant que la résolution DNS est opérationnelle.

**Test 2 — Commande dig**

![Test dig réussi](https://github.com/user-attachments/assets/f98627d9-f746-4a4d-9412-a59886d72d08)

La commande `dig @192.168.0.2 www.google.com` retourne maintenant un statut `NOERROR` avec les adresses IP de Google dans la section ANSWER. Le bug est résolu.
