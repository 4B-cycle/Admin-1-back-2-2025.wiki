# Troubleshooting DNS
* auteur : B. Eloin
* Date : 25 novembre 2025
* Usage des IAG : Pour améliorer la compréhension du texte et retravailler le français

# 1. Bug Report
* Retour du directeur qui se plaint de problème de connexion internet où différent accès aux service de l'entreprise.
* Il est possible de reproduire le bug en utilisant GNS3 :
* * Démarrer GNS3 ainsi que tous les appareilles
* * démarrer le serveur dhcp : se déplacer dans le répertoire etc/dhcp et lancer la commande dhcpd (-d pour avoir les infos en 1er plans)
* * démarrer le serveur dns : se déplacer dans le répertoire etc/bind et lancer la commande named (-g pour avoir les infos en 1er plans)
* * Utiliser le poste direction par exemple et effectuer un ping www.google.com pour simuler une recherche internet. Le ping échoue pourtant le pc possède bien une IP


<img width="813" height="355" alt="GNS3-Admin-I-2024-2025-11-25-20-37-20" src="https://github.com/user-attachments/assets/71b9b3e4-198c-473b-b4a4-ef7161e25b2a" />

# 2. Collecte des symptômes

Le plus simple est de commencer couche par couche : couche réseau, couche transport, couche applicative
**Connectivité réseau**
Effectuer un `ping` vers un hôte distant.


<img width="813" height="415" alt="GNS3-Admin-I-2024-2025-11-25-20-59-22" src="https://github.com/user-attachments/assets/5d112df9-98e6-4e91-bbe0-bcc03a7810ee" />

ici nous pouvons observer que notre machine direction arrive à joindre la machine distante 8.8.8.8

**Couche transport**
Ensuite dans une logique de troubleshooting couche/couche nous allons tester la couche transport en 1er lieu avec la commande `netstat -nltpu` sur le serveur `dhcp`
```
root@dhcp:/etc/dhcp# netstat -nltpu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
udp        0      0 0.0.0.0:67              0.0.0.0:*                           531/dhcpd
```          
Ici on remarque bien que le processus dhcpd avec le PID 531 fonctionne bien sur le port 67 ce qui est normal et il est à l'écoute sur toutes ses interfaces, et pour finir il acceptes les requêtes via toutes les adresses externes.


Pour confirmer cela on peut également vérifier les traces `Wireshark` entre le client direction et le switch. On voit bien que le client possède l'IP `192.168.0.12` et que le serveur DNS a l'IP `192.168.0.2`



<img width="975" height="706" alt="GNS3-Admin-I-2024-2025-11-27-10-59-45" src="https://github.com/user-attachments/assets/6f459b9c-5470-4ba8-8a20-ea9743143ed6" />


## Couche applicative (DNS)

Comme la connectivité IP est fonctionnelle, l’échec du `ping www.google.com` vient probablement de la résolution de noms.

Depuis le poste « direction », on teste directement le résolveur DNS avec `dig` :




Résultat attendu : un statut `NOERROR` et au moins une adresse IP dans la section ANSWER.

```
root@direction:/# dig @192.168.0.2 www.google.com

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @192.168.0.2 www.google.com
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 29528
;; flags: qr rd ra; QUERY: 1, ANSWER: 6, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 724652fed79cf00f0100000069282277cc661876fc8803bd (good)
;; QUESTION SECTION:
;www.google.com.			IN	A

;; ANSWER SECTION:
www.google.com.		300	IN	A	74.125.71.99
www.google.com.		300	IN	A	74.125.71.105
www.google.com.		300	IN	A	74.125.71.106
www.google.com.		300	IN	A	74.125.71.103
www.google.com.		300	IN	A	74.125.71.104
www.google.com.		300	IN	A	74.125.71.147

;; Query time: 35 msec
;; SERVER: 192.168.0.2#53(192.168.0.2) (UDP)
;; WHEN: Thu Nov 27 10:05:43 UTC 2025
;; MSG SIZE  rcvd: 167

root@direction:/# 
```

Résultat obtenu : le serveur répond avec le statut `REFUSED` et un avertissement « recursion requested but not available ».
Conclusion : le serveur DNS est joignable, mais il refuse les requêtes récursives du client. Le problème se situe donc au niveau de la configuration du DNS (ou de son intégration dans le bon réseau).

<img width="804" height="505" alt="GNS3-Admin-I-2024-2025-11-25-20-37-55" src="https://github.com/user-attachments/assets/e118ad95-b6d3-4135-8b65-eb86785fcd60" />

# 3. Identification et description du problème
Synthèse des indices
D'après les tests, la connectivité réseau est bonne (le ping 8.8.8.8 fonctionne) et le serveur DNS est bien joignable puisqu'il répond aux requêtes.
Cependant, la commande `dig` échoue avec un statut REFUSED et affiche l'avertissement : « recursion requested but not available ».

Hypothèse
Le problème vient d'une restriction dans la configuration du serveur DNS. Il est configuré pour refuser les requêtes récursives venant du réseau.
Le serveur reçois les requêtes, mais il a l'ordre de ne pas aller chercher les réponses sur Internet.

Lien entre les indices et l'hypothèse
C'est le message d'erreur de dig qui est la preuve principale. Si le serveur était éteint ou mal adressé,on aurait eu un « Timeout ». Ici, il y a un refus. Cela indique que l'option allow-recursion dans le fichier de configuration ne doit pas inclure le réseau (192.168.0.0/24). Il faut donc aller vérifier le fichier named.conf

# 4. Proposition de solution
Simplement aller dans le fichier de configuration '/etc/bind/named.conf` et modifier le allow-recursion pour le réseau 192.168.0.0 et pas 192.168.1.0
<img width="489" height="650" alt="GNS3-Admin-I-2024-2025-11-25-20-39-14" src="https://github.com/user-attachments/assets/c2f46b89-64b8-4fe4-b8ea-da7256aef04a" />

Ensuite ici on change le réseau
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

Quand on réaissaie un ping vers www.google.com depuis la machine direction il fonctionne

<img width="813" height="351" alt="GNS3-Admin-I-2024-2025-11-25-20-40-26" src="https://github.com/user-attachments/assets/4cf4875e-0188-430e-9349-0ff3758e6a43" />

Ensuite le test de `dig`
<img width="803" height="571" alt="GNS3-Admin-I-2024-2025-11-25-20-40-37" src="https://github.com/user-attachments/assets/f98627d9-f746-4a4d-9412-a59886d72d08" />
