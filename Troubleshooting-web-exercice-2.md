# Troubleshooting web exercice 2 

* Auteur(s) : Eloin Bastien
* Date : 14-01-2026
* Usage des IAGs :

Note : Si vous utilisez une IAG pour autre chose que la correction orthographique ou la formulation (ex : rédaction, aide à la résolution de problème, ...), vous devez insérer à la fin de votre rapport un compte-rendu de cet usage (ex : prompts + réponses).

## 1. Bug Report

**Description du système :**
* Serveur : Apache sur Debian (GNS3)

L'entreprise Woodytoys vous contacte car son serveur web (Apache) semble capricieux depuis la dernière maintenance. Le serveur gère toujours deux sites : le site www.woodytoys.lab et le site blog.woodytoys.lab. 

**Le bug observé :**

Le site http://www.woodytoys.lab refuse de s'afficher. Par contre, le blog, quant à lui, ne semble pas touché par la même bizarrerie. Et quand on indique directement l'url complète www.woodytoys.lab/index.html le site fonctionne 

<img width="594" height="145" alt="image" src="https://github.com/user-attachments/assets/93cf94b0-da5d-43e4-a05e-f0f0f56863d4" />

<img width="499" height="222" alt="image" src="https://github.com/user-attachments/assets/d54134e4-3538-47cf-a8cc-f7ae193c175f" /><img width="791" height="233" alt="image" src="https://github.com/user-attachments/assets/c1716974-18a0-4e5d-91f1-2f62a56380df" />

## 2. Collecte des symptômes

### Liste des outils :
* Wireshark,
* netstat,
* les logs du services concernés

**Wireshark**
En interceptant le contenu wireshark lors de la recherche "http://www.woodytoys.lab" on se rend bien compte que la requête arrive au serveur apache mais il n'arrive pas à trouver la bonne page.

<img width="798" height="551" alt="image" src="https://github.com/user-attachments/assets/9159f042-6ca3-45f1-a81c-623a1d320feb" />


**Netstat**
On peut voir que le serveur écoute bien sur le port n°80.

```
root@www:/etc/apache2# netstat -nltpu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp6       0      0 :::80                   :::*                    LISTEN      999/apache2         
```

**log apache**
Nous pouvons voir que dans le fichier ```access.log``` il y a une erreur 404 pour / et un status 200 (ok) lorsqu'on fait /index.html 
```
root@www:/var/log/apache2/www# cat access.log 
192.168.0.12 - - [14/Jan/2026:16:15:44 +0000] "GET / HTTP/1.1" 404 413 "-" "Links (2.20.2; Linux 6.8.0-87-generic x86_64; GNU C 9.2.1; text)"
192.168.0.12 - - [14/Jan/2026:16:29:37 +0000] "GET /index.html HTTP/1.1" 200 323 "-" "Links (2.20.2; Linux 6.8.0-87-generic x86_64; GNU C 9.2.1; text)"
```


## 3. Identification et description du problème

* Avec Wireshark, on voit que la requête `GET /` arrive bien au serveur, qui répond `HTTP/1.1 404 Not Found`.
* Avec les logs Apache, on voit que `GET /` renvoie 404 (erreur not found) alors que `GET /index.html` renvoie 200 (ok).
* Avec netstat, on voit qu’Apache écoute correctement sur le port 80.

Normalement, quand on tape juste http://www.woodytoys.lab (sans nom de fichier), Apache devrait automatiquement afficher le fichier index.html. Mais ici, ça ne fonctionne plus : Apache cherche quelque chose d'autre et ne trouve rien (erreur 404). Le fichier index.html existe bien et fonctionne (puisqu'on peut y accéder directement), mais Apache ne sait plus qu'il doit l'utiliser comme page par défaut quand on demande juste /.

/index.html fonctionne ce qui prouve que le fichier existe et est au bon endroit

/ ne fonctionne pas ce qui prouve qu'Apache ne fait plus le lien entre les deux

Le stagiaire a probablement modifié ou supprimé quelque chose dans la configuration du site qui indique à Apache quelle page afficher par défaut.

## 4. Proposition de solution

Une fois le problème identifié, il faut le corriger.

Expliquez les changements effectués pour rétablir l'état attendu du système.

Validez votre résolution :

* donnez les commandes à utiliser pour prouver que le bug est résolu.
* montrer une preuve (screenshot) que c'est bien le cas
