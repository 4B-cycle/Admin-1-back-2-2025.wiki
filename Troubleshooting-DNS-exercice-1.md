# Troubleshooting DNS

* Auteur : B. Eloin
* Date : 26 novembre 2025
* Usage des IAG : Correction orthographique et reformulation

## 1. Bug Report

Retour du directeur qui se plaint de problèmes de connexion internet et de difficultés d'accès aux services de l'entreprise.

Il est possible de reproduire le bug en utilisant GNS3 :
* Démarrer GNS3 ainsi que tous les appareils
* Démarrer le serveur DHCP : se déplacer dans le répertoire `/etc/dhcp` et lancer la commande `dhcpd` (`-d` pour avoir les infos en premier plan)
* Démarrer le serveur DNS : se déplacer dans le répertoire `/etc/bind` et lancer la commande `named` (`-g` pour avoir les infos en premier plan)
* Utiliser le poste direction par exemple et effectuer un `ping www.google.com` pour simuler une recherche internet. Le ping échoue pourtant le PC possède bien une IP

![Capture ping échoué](https://github.com/user-attachments/assets/71b9b3e4-198c-473b-b4a4-ef7161e25b2a)

## 2. Collecte des symptômes

Le plus simple est de commencer couche par couche : couche réseau, couche transport, couche applicative.

### Connectivité réseau

Effectuer un `ping` vers un hôte distant.

![Capture ping 8.8.8.8](https://github.com/user-attachments/assets/5d112df9-98e6-4e91-bbe0-bcc03a7810ee)

Ici on peut observer que la machine direction arrive à joindre la machine distante 8.8.8.8.
La machine peut également effectuer un ping vers le serveur DNS (192.168.0.2)
### Couche transport

Ensuite, dans une logique de troubleshooting couche par couche, on teste la couche transport avec la commande `netstat -nltpu` sur le serveur DHCP :

```
root@dhcp:/etc/dhcp# netstat -nltpu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
udp        0      0 0.0.0.0:67              0.0.0.0:*                           531/dhcpd
```

Ici on remarque bien que le processus `dhcpd` avec le PID 531 fonctionne sur le port 67, ce qui est normal. Il est à l'écoute sur toutes ses interfaces et accepte les requêtes via toutes les adresses externes.

Pour confirmer cela, on peut également vérifier les traces Wireshark entre le client direction et le switch. On voit bien que le client possède l'IP `192.168.0.12` et que le serveur DNS a l'IP `192.168.0.2`.

![Capture Wireshark](https://github.com/user-attachments/assets/6f459b9c-5470-4ba8-8a20-ea9743143ed6)

### Couche applicative (DNS)

Comme la connectivité IP est fonctionnelle, l'échec du `ping www.google.com` vient probablement de la résolution de noms.

Depuis le poste « direction », on teste directement le résolveur DNS avec `dig` :

**Résultat attendu :** un statut `NOERROR` et au moins une adresse IP dans la section ANSWER.

**Résultat obtenu :** le serveur répond avec le statut `REFUSED` et un avertissement « recursion requested but not available ».

![Capture dig refusé](https://github.com/user-attachments/assets/e118ad95-b6d3-4135-8b65-eb86785fcd60)

**Conclusion :** le serveur DNS est joignable, mais il refuse les requêtes récursives du client. Le problème se situe donc au niveau de la configuration du DNS.

## 3. Identification et description du problème

### Synthèse des indices

D'après les tests, la connectivité réseau est bonne (le ping 8.8.8.8 fonctionne) et le serveur DNS est bien joignable puisqu'il répond aux requêtes.

Cependant, la commande `dig` échoue avec un statut `REFUSED` et affiche l'avertissement : « recursion requested but not available ».

### Hypothèse

Le problème vient d'une restriction dans la configuration du serveur DNS. Il est configuré pour refuser les requêtes récursives venant du réseau du client.

Le serveur reçoit les requêtes, mais il a l'ordre de ne pas aller chercher les réponses sur Internet.

### Lien entre les indices et l'hypothèse

C'est le message d'erreur de `dig` qui est la preuve principale. Si le serveur était éteint ou mal adressé, on aurait eu un « Timeout ». Ici, il y a un refus explicite. Cela indique que l'option `allow-recursion` dans le fichier de configuration ne doit pas inclure le réseau `192.168.0.0/24`.

Il faut donc aller vérifier le fichier `named.conf`.

![Fichier de configuration](https://github.com/user-attachments/assets/c2f46b89-64b8-4fe4-b8ea-da7256aef04a)

## 4. Proposition de solution

Il suffit d'aller dans le fichier de configuration `/etc/bind/named.conf` et de modifier le `allow-recursion` pour le réseau `192.168.0.0` au lieu de `192.168.1.0`.

```
options {
        directory "/var/cache/bind";
        allow-recursion {
                        192.168.0.0/24;
                        127.0.0.1/32;
        };
        // Configure the IPs to listen on here.
        listen-on { any; };
        listen-on-v6 { none; };
        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };
        dnssec-validation no;
};
```

Quand on réessaie un ping vers www.google.com depuis la machine direction, il fonctionne :

![Ping réussi](https://github.com/user-attachments/assets/4cf4875e-0188-430e-9349-0ff3758e6a43)

Ensuite le test de `dig` :

![Test dig réussi](https://github.com/user-attachments/assets/f98627d9-f746-4a4d-9412-a59886d72d08)
Donc maintenant le client peut à nouveau aller sur internet sans problème