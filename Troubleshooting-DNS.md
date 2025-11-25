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
* * Utiliser le poste direction par exemple et effectuer un ping www.google.com pour simuler une recherche internet. Le ping échoue
<img width="1918" height="920" alt="GNS3-Admin-I-2024-2025-11-25-20-37-20" src="https://github.com/user-attachments/assets/91f7837e-8c3f-43d0-91e0-56e4896e2e30" />
# 2. Collecte des symptômes
Le plus simple est de commencer couche par couche : couche réseau, couche transport, couche applicative
**Connectivité réseau**
Effectuer un ping vers un hôte distant.
<img width="1918" height="920" alt="GNS3-Admin-I-2024-2025-11-25-20-59-22" src="https://github.com/user-attachments/assets/337ef0f3-bbad-488f-948e-f97132da4f02" />
ici nous pouvons observer que notre machine arrive à joindre la machine distante 8.8.8.8

**Couche transport**
Ensuite dans une logique de troubleshooting couche/couche nous allons tester la couche transport en 1er lieu avec la commande netstat -nltpu
``root@dhcp:/etc/dhcp# netstat -nltpu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
udp        0      0 0.0.0.0:67              0.0.0.0:*                           531/dhcpd ``          

